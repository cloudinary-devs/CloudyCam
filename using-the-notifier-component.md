# Using the Notifier Component

Rather than tracking `online`/`offline` events by hand in every component
that needs them, pull that logic into its own hook,
`src/hooks/useOnlineStatus.ts`:

```text
    // src/hooks/useOnlineStatus.ts
    import { useEffect, useState } from 'react'

    export function useOnlineStatus(): boolean {
      const [offline, setOffline] = useState(() => typeof navigator !== 'undefined' && !navigator.onLine)

      useEffect(() => {
        const handleOnline = () => setOffline(false)
        const handleOffline = () => setOffline(true)

        window.addEventListener('online', handleOnline)
        window.addEventListener('offline', handleOffline)

        return () => {
          window.removeEventListener('online', handleOnline)
          window.removeEventListener('offline', handleOffline)
        }
      }, [])

      return offline
    }
```

This replaces the original `App`'s pattern of listening for `online`/
`offline` events in `componentDidMount` *and* re-checking `navigator.onLine`
in `componentDidUpdate` on every render — the browser events are sufficient
on their own, and the effect cleans up its listeners on unmount.

Edit `src/App.tsx` to use it:

```text
    // src/App.tsx
    import { ClCamera } from './components/ClCamera/ClCamera'
    import { Notifier } from './components/Notifier/Notifier'
    import { useOnlineStatus } from './hooks/useOnlineStatus'
    import './App.css'

    function App() {
      const offline = useOnlineStatus()

      return (
        <div className="App">
          <Notifier offline={offline} />
          <header className="App-header">
            <h1 className="App-title">CloudyCam</h1>
          </header>
          <ClCamera offline={offline} />
        </div>
      )
    }

    export default App
```

Start the dev server and toggle your Internet connection (or throttle to
"Offline" in your browser's DevTools) to see the `Notifier` switch between
its two states:

```text
    npm run dev
```
