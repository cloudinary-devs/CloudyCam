# Creating and Styling a ClCamera Component

`ClCamera` puts the `useCamera` hook to use: it renders the live preview,
captures a photo, and uploads it to Cloudinary (or queues it locally while
offline).

Create the folder:

```text
    mkdir -p src/components/ClCamera
```

## Uploading to Cloudinary

Before the component itself, add `src/lib/cloudinary.ts`. The original
tutorial POSTed a base64-encoded JSON body with `axios`. This version sends
the captured `Blob` directly as multipart form data via `fetch`, which
avoids the ~33% size overhead of base64 and drops a dependency:

```text
    // src/lib/cloudinary.ts
    const cloudName = import.meta.env.VITE_CLOUDINARY_CLOUD_NAME as string | undefined
    const uploadPreset = import.meta.env.VITE_CLOUDINARY_UPLOAD_PRESET as string | undefined

    export interface CloudinaryUploadResult {
      public_id: string
      secure_url: string
      [key: string]: unknown
    }

    export async function uploadImage(file: Blob | string): Promise<CloudinaryUploadResult> {
      if (!cloudName || !uploadPreset) {
        throw new Error('Missing VITE_CLOUDINARY_CLOUD_NAME or VITE_CLOUDINARY_UPLOAD_PRESET.')
      }

      const formData = new FormData()
      formData.append('file', file)
      formData.append('upload_preset', uploadPreset)

      const response = await fetch(`https://api.cloudinary.com/v1_1/${cloudName}/image/upload`, {
        method: 'POST',
        body: formData,
      })

      if (!response.ok) {
        const body = await response.text().catch(() => '')
        throw new Error(`Cloudinary upload failed (${response.status}): ${body}`)
      }

      return response.json() as Promise<CloudinaryUploadResult>
    }

    export function blobToBase64(blob: Blob): Promise<string> {
      return new Promise((resolve, reject) => {
        const reader = new FileReader()
        reader.onloadend = () => resolve(reader.result as string)
        reader.onerror = reject
        reader.readAsDataURL(blob)
      })
    }

    export async function base64ToBlob(base64: string): Promise<Blob> {
      const response = await fetch(base64)
      return response.blob()
    }
```

`blobToBase64`/`base64ToBlob` are still needed for the offline queue, since
`localStorage` only stores strings — captured photos are kept as `Blob`s in
memory and only base64-encoded at the point they're written to
`localStorage`, not for every upload.

`VITE_CLOUDINARY_CLOUD_NAME` and `VITE_CLOUDINARY_UPLOAD_PRESET` are read
from the environment rather than hardcoded — copy `.env.example` to `.env`
and fill in the values from
[Setting Up a Cloudinary Account](setting-up-a-cloudinary-account.md`):

```text
    cp .env.example .env
```

## The component

Create `src/components/ClCamera/ClCamera.tsx`:

```text
    // src/components/ClCamera/ClCamera.tsx
    import { useEffect, useRef, useState } from 'react'
    import { CaptureFlash } from '../CaptureFlash/CaptureFlash'
    import { useCamera } from '../../hooks/useCamera'
    import { base64ToBlob, blobToBase64, uploadImage } from '../../lib/cloudinary'
    import './ClCamera.css'

    const STORAGE_PREFIX = 'cloudy_pwa_'

    interface ClCameraProps {
      offline: boolean
    }

    export function ClCamera({ offline }: ClCameraProps) {
      const camera = useCamera()
      const [capturedBlob, setCapturedBlob] = useState<Blob | null>(null)
      const [previewUrl, setPreviewUrl] = useState<string | null>(null)
      const [uploading, setUploading] = useState(false)
      const [flashTrigger, setFlashTrigger] = useState(0)
      const wasOffline = useRef(offline)

      useEffect(() => {
        return () => {
          if (previewUrl) URL.revokeObjectURL(previewUrl)
        }
      }, [previewUrl])

      useEffect(() => {
        if (wasOffline.current && !offline) {
          void batchUploads()
        }
        wasOffline.current = offline
      }, [offline])

      const captureImage = async () => {
        try {
          const { blob } = await camera.capture()
          setCapturedBlob(blob)
          setPreviewUrl((old) => {
            if (old) URL.revokeObjectURL(old)
            return URL.createObjectURL(blob)
          })
          setFlashTrigger((n) => n + 1)
        } catch (err) {
          console.error(err)
          alert('Unable to capture a photo from the camera.')
        }
      }

      const discardImage = () => {
        setPreviewUrl((old) => {
          if (old) URL.revokeObjectURL(old)
          return null
        })
        setCapturedBlob(null)
      }

      // ...findLocalItems, doUpload, handleUpload, batchUploads — see below
```

The `capturedBlob`/`previewUrl` pair replaces the original's single
`capturedImage` base64 string: the preview `<img>` now points at an
`URL.createObjectURL(blob)` object URL instead of a base64 data URI, which
is cheaper to create and render for a full-resolution JPEG. Because object
URLs hold a reference to the underlying blob until explicitly released, the
component revokes the previous one both when a new photo replaces it and on
unmount — otherwise every capture leaks memory for the rest of the session.

`flashTrigger` feeds the shutter-flash animation, covered in
[Resolving the Canvas Animation Conflict](resolving-the-canvas-animation-conflict.md).

Here are the remaining methods — local caching, upload, and batch upload of
anything queued while offline:

```text
    // src/components/ClCamera/ClCamera.tsx
    // (continued)

      const findLocalItems = (prefix: string) => {
        const results: { key: string; val: string }[] = []
        for (let i = 0; i < localStorage.length; i++) {
          const key = localStorage.key(i)
          if (key?.startsWith(prefix)) {
            results.push({ key, val: localStorage.getItem(key) as string })
          }
        }
        return results
      }

      const doUpload = async (blob: Blob) => {
        setUploading(true)
        try {
          await uploadImage(blob)
          alert('Image uploaded to your Cloudinary Media Library.')
          discardImage()
        } catch (err) {
          console.error(err)
          alert('Sorry, we encountered an error uploading your image.')
        } finally {
          setUploading(false)
        }
      }

      const handleUpload = async () => {
        if (!capturedBlob) return

        if (offline) {
          const base64 = await blobToBase64(capturedBlob)
          const key = `${STORAGE_PREFIX}${Math.random().toString(36).slice(2, 7)}`
          localStorage.setItem(key, base64)
          alert('Image saved locally. It will upload once your Internet connection is back.')
          discardImage()
          return
        }

        await doUpload(capturedBlob)
      }

      const batchUploads = async () => {
        const items = findLocalItems(STORAGE_PREFIX)
        if (items.length === 0) return

        setUploading(true)
        let failed = 0
        for (const item of items) {
          try {
            const blob = await base64ToBlob(item.val)
            await uploadImage(blob)
            localStorage.removeItem(item.key)
          } catch (err) {
            console.error(err)
            failed += 1
          }
        }
        setUploading(false)

        if (failed === 0) {
          alert('All saved images have been uploaded to your Cloudinary Media Library.')
        } else {
          alert(`${failed} saved image(s) failed to upload and remain queued for the next attempt.`)
        }
      }
```

One behavior change from the original worth calling out: `batchUploads` now
removes each `localStorage` entry as soon as it uploads successfully
(`localStorage.removeItem(item.key)`), and only entries that actually fail
stay queued. The original tutorial's version fired all uploads and cleared
its `uploading` flag without ever removing the items from `localStorage`,
so a successful batch upload would silently re-upload duplicates the next
time the app came back online.

Finally, the render:

```text
    // src/components/ClCamera/ClCamera.tsx
    // (continued)

      return (
        <div className="cl-camera">
          {uploading && <p>Uploading image, please wait…</p>}

          {camera.status === 'error' && <p className="cl-camera__status">{camera.error?.message}</p>}
          {camera.status === 'unsupported' && (
            <p className="cl-camera__status">This browser does not support camera access.</p>
          )}

          <video ref={camera.videoRef} autoPlay playsInline muted />
          <CaptureFlash trigger={flashTrigger} />

          {previewUrl && (
            <div className="imageCanvas">
              <img src={previewUrl} alt="Captured" />
            </div>
          )}

          <div className="buttonRow">
            {capturedBlob ? (
              <>
                <button type="button" className="deleteButton" onClick={discardImage}>
                  Delete Photo
                </button>
                <button type="button" className="captureButton" onClick={handleUpload}>
                  Upload Photo
                </button>
              </>
            ) : (
              <>
                <button
                  type="button"
                  className="captureButton"
                  onClick={captureImage}
                  disabled={camera.status !== 'ready'}
                >
                  Take Picture
                </button>
                <button type="button" className="switchButton" onClick={camera.switchCamera}>
                  Switch Camera
                </button>
              </>
            )}
          </div>
        </div>
      )
    }
```

The "Take Picture" button is disabled until `camera.status === 'ready'`,
which prevents a common source of cross-browser flakiness: capturing before
the stream's first frame has actually painted (most visible on slower
mobile devices, where `getUserMedia` can resolve before video data starts
flowing).

The "Switch Camera" button is new — it calls `camera.switchCamera()` from
the hook, toggling between the front (`user`) and rear (`environment`)
camera where the device has both, exercising the stop/restart path
described in
[Creating a Cross-Browser Camera Hook](creating-a-webcam-class.md).

## Styling

Create `src/components/ClCamera/ClCamera.css`:

```text
    /* src/components/ClCamera/ClCamera.css */
    .cl-camera {
      position: relative;
      max-width: 480px;
      margin: 0 auto;
    }

    .cl-camera video {
      width: 100%;
      aspect-ratio: 4 / 3;
      object-fit: cover;
      background: #000;
      border-radius: 8px;
    }

    .cl-camera__status {
      padding: 12px;
      text-align: center;
      color: #7a1f1f;
    }

    .captureButton,
    .deleteButton,
    .switchButton {
      margin-top: 20px;
      padding: 10px 20px;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    .captureButton { background-color: #0066b2; }
    .deleteButton { background-color: #d77623; }
    .switchButton { background-color: #555; }

    .imageCanvas {
      margin-top: 20px;
      width: 100%;
      display: flex;
      justify-content: center;
    }

    .imageCanvas img {
      max-width: 100%;
      border-radius: 8px;
    }

    .buttonRow {
      display: flex;
      gap: 12px;
      justify-content: center;
    }
```

`video { aspect-ratio: 4/3; object-fit: cover }` replaces the original's
`adjustVideoSize()` DOM-mutation approach — the browser handles the
cropping/scaling itself, consistently across engines, instead of JavaScript
recomputing pixel dimensions on every `loadeddata` event.
