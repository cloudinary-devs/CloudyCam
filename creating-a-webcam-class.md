# Creating a Cross-Browser Camera Hook

The original tutorial wrapped camera access in a `Webcam` class with a
hand-rolled `setup()` method. That version had several cross-browser
stability problems that only show up on specific devices:

* It assumed `navigator.mediaDevices.getUserMedia` always exists, which
  isn't true in every WebView or on insecure (non-HTTPS) origins.
* It requested `facingMode: 'user'` with no fallback — some desktop cameras
  reject unsatisfiable exact constraints.
* It never stopped previously acquired tracks, so switching cameras or
  remounting the component could leave the hardware locked ("camera already
  in use") on Firefox and Safari.
* It didn't guard `video.play()`. Safari/iOS reject that promise under
  strict autoplay policies; Chrome resolves it. Treating the call as
  fire-and-forget throws an unhandled rejection on Safari only.
* It computed video sizing from `videoWidth`/`videoHeight` at a point where
  Safari can still report `0`, before `loadedmetadata` fires.

This revision replaces the class with a `useCamera` hook,
`src/hooks/useCamera.ts`, that addresses each of those directly:

```text
    // src/hooks/useCamera.ts
    import { useCallback, useEffect, useRef, useState } from 'react'

    export type FacingMode = 'user' | 'environment'
    export type CameraStatus = 'idle' | 'requesting' | 'ready' | 'error' | 'unsupported'

    export interface CameraError {
      name: string
      message: string
    }

    function describeError(err: unknown): CameraError {
      if (err instanceof DOMException) {
        switch (err.name) {
          case 'NotAllowedError':
            return { name: err.name, message: 'Camera access was denied. Allow camera permission and try again.' }
          case 'NotFoundError':
            return { name: err.name, message: 'No camera was found on this device.' }
          case 'NotReadableError':
            return { name: err.name, message: 'The camera is already in use by another application or tab.' }
          case 'OverconstrainedError':
            return { name: err.name, message: 'No camera on this device satisfies the requested constraints.' }
          case 'AbortError':
            return { name: err.name, message: 'Camera start-up was interrupted.' }
          case 'SecurityError':
            return { name: err.name, message: 'Camera access requires a secure (HTTPS) context.' }
          default:
            return { name: err.name, message: err.message || 'Unable to access the camera.' }
        }
      }
      return { name: 'UnknownError', message: err instanceof Error ? err.message : 'Unable to access the camera.' }
    }

    export function useCamera() {
      const videoRef = useRef<HTMLVideoElement | null>(null)
      const streamRef = useRef<MediaStream | null>(null)
      const startTokenRef = useRef(0)

      const [status, setStatus] = useState<CameraStatus>('idle')
      const [error, setError] = useState<CameraError | null>(null)
      const [facingMode, setFacingMode] = useState<FacingMode>('user')
      const [videoSize, setVideoSize] = useState({ width: 0, height: 0 })

      const stop = useCallback(() => {
        streamRef.current?.getTracks().forEach((track) => track.stop())
        streamRef.current = null
        if (videoRef.current) videoRef.current.srcObject = null
      }, [])

      const start = useCallback(async (mode: FacingMode = facingMode) => {
        if (typeof navigator === 'undefined' || !navigator.mediaDevices?.getUserMedia) {
          setStatus('unsupported')
          setError({ name: 'Unsupported', message: 'This browser does not support camera access.' })
          return
        }

        const token = ++startTokenRef.current
        setStatus('requesting')
        setError(null)
        stop() // release any prior hardware lock first

        try {
          const stream = await navigator.mediaDevices.getUserMedia({
            audio: false,
            video: { facingMode: { ideal: mode }, width: { ideal: 1280 }, height: { ideal: 720 } },
          })

          if (token !== startTokenRef.current) {
            stream.getTracks().forEach((track) => track.stop())
            return
          }

          streamRef.current = stream
          const video = videoRef.current
          if (!video) {
            stream.getTracks().forEach((track) => track.stop())
            streamRef.current = null
            return
          }

          video.srcObject = stream
          await new Promise<void>((resolve) => { video.onloadedmetadata = () => resolve() })
          if (token !== startTokenRef.current) return

          try {
            await video.play()
          } catch (playErr) {
            console.warn('video.play() was rejected', playErr)
          }

          setVideoSize({ width: video.videoWidth, height: video.videoHeight })
          setStatus('ready')
        } catch (err) {
          if (token !== startTokenRef.current) return
          setStatus('error')
          setError(describeError(err))
        }
      }, [facingMode, stop])

      const switchCamera = useCallback(async () => {
        const next: FacingMode = facingMode === 'user' ? 'environment' : 'user'
        setFacingMode(next)
        await start(next)
      }, [facingMode, start])

      useEffect(() => {
        start()
        return () => {
          startTokenRef.current += 1 // invalidate any in-flight start()
          stop()
        }
      }, [])

      const capture = useCallback((): Promise<{ blob: Blob; width: number; height: number }> => {
        const video = videoRef.current
        if (!video || status !== 'ready') return Promise.reject(new Error('Camera is not ready.'))

        const width = video.videoWidth
        const height = video.videoHeight
        const canvas = document.createElement('canvas')
        canvas.width = width
        canvas.height = height
        const ctx = canvas.getContext('2d')
        if (!ctx) return Promise.reject(new Error('Canvas 2D context unavailable.'))
        ctx.drawImage(video, 0, 0, width, height)

        return new Promise((resolve, reject) => {
          canvas.toBlob((blob) => {
            if (!blob) { reject(new Error('Failed to encode captured frame.')); return }
            resolve({ blob, width, height })
          }, 'image/jpeg', 0.85)
        })
      }, [status])

      return { videoRef, status, error, facingMode, videoSize, start, stop, switchCamera, capture }
    }
```

A few points worth explaining beyond the inline comments in the source:

* **Every `start()` call is stamped with an incrementing token.** If a
  second `start()` (e.g. from `switchCamera`) fires before the first one's
  permission prompt resolves, the stale call's result is discarded instead
  of overwriting newer state or leaking a `MediaStream` nobody references
  anymore.
* **`useEffect`'s cleanup runs `stop()` unconditionally**, which is what
  makes the hook safe under React 18/19 `StrictMode` in development: React
  mounts, unmounts, and remounts effects once as a check, and without an
  idempotent stop/start pair that sequence would otherwise open two
  concurrent camera streams.
* **Sizing is reported, not enforced.** `adjustVideoSize()` in the original
  class mutated `videoElement.width`/`height` directly. Here, `videoSize` is
  exposed as state and the actual layout is CSS's job
  (`object-fit: cover` in `ClCamera.css`), which avoids the divide-by-zero
  window where `videoWidth`/`videoHeight` briefly report `0` on Safari.
* **`capture()` allocates a fresh, private `<canvas>` on every call.** It is
  never stored in a ref or shared with anything else in the component tree.
  That choice matters for the animation-loop conflict addressed later in
  [Resolving the Canvas Animation Conflict](resolving-the-canvas-animation-conflict.md).
