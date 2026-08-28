# Testing Your App

`ClCamera` is now ready for use. It's already wired into `src/App.tsx` from
[Using the Notifier Component](using-the-notifier-component.md):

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

Start the development server and confirm each of the following in the
browser (camera access requires either `localhost` or HTTPS — it won't work
over plain HTTP on a LAN IP):

```text
    npm run dev
```

* The camera preview appears and "Take Picture" is enabled once the stream
  is ready.
* "Switch Camera" toggles between front/rear camera on a device with both.
* Capturing a photo shows the preview, plays the shutter-flash animation,
  and offers "Delete Photo" / "Upload Photo".
* With the browser online, "Upload Photo" sends the image to your
  Cloudinary Media Library.
* With the browser set to offline (DevTools → Network → Offline, or your
  OS's airplane mode), "Upload Photo" queues the image in `localStorage`
  instead, and going back online triggers `batchUploads()` automatically.
