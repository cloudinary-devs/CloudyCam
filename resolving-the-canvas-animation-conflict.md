# Resolving the Canvas Animation Conflict

A shutter-flash effect — a brief white flash when a photo is taken — is a
natural addition to `ClCamera`. It's also a good way to introduce a real
class of bug: two independent pieces of code drawing to the same `<canvas>`.

## The conflict

A naive implementation reuses the same canvas the capture pipeline already
has on hand — the one `_drawImage()`/`capture()` draws the video frame onto
before calling `toBlob()` — and layers a `requestAnimationFrame` loop on
top of it to fade a white rectangle in and out:

```text
    // Don't do this — shown for illustration only.
    function flash(canvas, ctx) {
      let opacity = 1
      function step() {
        ctx.clearRect(0, 0, canvas.width, canvas.height)
        ctx.fillStyle = `rgba(255,255,255,${opacity})`
        ctx.fillRect(0, 0, canvas.width, canvas.height)
        opacity -= 0.05
        if (opacity > 0) requestAnimationFrame(step)
      }
      requestAnimationFrame(step)
    }

    // elsewhere, on capture:
    ctx.drawImage(video, 0, 0, width, height)
    canvas.toBlob((blob) => { /* ... */ })
    flash(canvas, ctx)
```

`canvas.toBlob()` is asynchronous — its callback fires on a later tick, not
synchronously after `drawImage()`. If `flash()`'s `requestAnimationFrame`
loop is already running on the same canvas (from a previous capture, or
because it was started before `toBlob()`'s callback fires), it can clear
and repaint the canvas *before* `toBlob()` reads its pixels, corrupting the
captured photo with a partially white frame. Rapid repeated captures make
it worse: each call to `flash()` starts a new loop without cancelling the
previous one, so multiple `requestAnimationFrame` loops end up fighting
over the same canvas indefinitely.

## The fix: isolate the canvases

The fix is not to synchronize the two loops more carefully — it's to give
them nothing to contend over in the first place.

**1. The capture path never reuses a canvas.** In
`src/hooks/useCamera.ts`, `capture()` creates a throwaway `<canvas>`
local to that single call:

```text
    const canvas = document.createElement('canvas')
    // ... drawImage + toBlob, then the canvas is discarded
```

No animation, and nothing else in the component tree, ever holds a
reference to it. There is no shared mutable canvas for an animation loop to
race against.

**2. The flash animation gets its own canvas, and its own rAF lifecycle.**
Create `src/components/CaptureFlash/CaptureFlash.tsx`:

```text
    // src/components/CaptureFlash/CaptureFlash.tsx
    import { useEffect, useRef } from 'react'
    import './CaptureFlash.css'

    interface CaptureFlashProps {
      /** Increment this to trigger a new flash. */
      trigger: number
    }

    const FLASH_DURATION_MS = 260

    export function CaptureFlash({ trigger }: CaptureFlashProps) {
      const canvasRef = useRef<HTMLCanvasElement | null>(null)
      const rafRef = useRef<number | null>(null)

      useEffect(() => {
        if (trigger === 0) return

        const canvas = canvasRef.current
        const ctx = canvas?.getContext('2d')
        if (!canvas || !ctx) return

        if (rafRef.current !== null) {
          cancelAnimationFrame(rafRef.current)
          rafRef.current = null
        }

        const start = performance.now()

        const draw = (now: number) => {
          const elapsed = now - start
          const progress = Math.min(elapsed / FLASH_DURATION_MS, 1)
          const opacity = 1 - progress

          ctx.clearRect(0, 0, canvas.width, canvas.height)
          ctx.fillStyle = `rgba(255, 255, 255, ${opacity})`
          ctx.fillRect(0, 0, canvas.width, canvas.height)

          if (progress < 1) {
            rafRef.current = requestAnimationFrame(draw)
          } else {
            rafRef.current = null
          }
        }

        rafRef.current = requestAnimationFrame(draw)

        return () => {
          if (rafRef.current !== null) {
            cancelAnimationFrame(rafRef.current)
            rafRef.current = null
          }
        }
      }, [trigger])

      return <canvas ref={canvasRef} className="capture-flash" width={64} height={64} aria-hidden="true" />
    }
```

And its stylesheet, `src/components/CaptureFlash/CaptureFlash.css`, which
stretches the small backing canvas to cover the video via CSS rather than
allocating a full-resolution canvas just for a solid-color fade:

```text
    /* src/components/CaptureFlash/CaptureFlash.css */
    .capture-flash {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
    }
```

Two details make this safe against the original bug, specifically:

* **At most one `requestAnimationFrame` loop is ever alive.** Every run of
  the effect cancels whatever frame is currently scheduled before starting
  a new one, so triggering the flash again mid-animation (fast repeat taps
  on "Take Picture") restarts cleanly instead of stacking loops.
* **The effect's cleanup cancels on unmount**, which matters under
  `StrictMode`'s dev-only mount/unmount/remount cycle for the same reason
  it matters in `useCamera` — without it, the double-invoke would leave a
  stray animation frame scheduled against an unmounted canvas.

`ClCamera` wires the two together with a counter, `flashTrigger`, that it
increments on every successful capture — `CaptureFlash` re-runs its effect
each time the number changes, regardless of whether it changed to a new
value the component has seen before:

```text
    const [flashTrigger, setFlashTrigger] = useState(0)

    const captureImage = async () => {
      const { blob } = await camera.capture()
      // ...
      setFlashTrigger((n) => n + 1)
    }

    // in the render:
    <video ref={camera.videoRef} autoPlay playsInline muted />
    <CaptureFlash trigger={flashTrigger} />
```

The result: the capture canvas and the animation canvas never share state,
a context, or a DOM node, so there's nothing left for the two to race over.
