# Creating a Notifier Component

To enable offline use and access, you need a `Notifier` component that
identifies the mode the app is interacting in.

Create a `Notifier` folder in `src/components`:

```text
    mkdir -p src/components/Notifier
```

`classnames` was already installed in
[Creating and Testing a React App](getting-started.md) — it dynamically
renders the offline/online class.

Create `src/components/Notifier/Notifier.tsx`:

```text
    // src/components/Notifier/Notifier.tsx
    import classnames from 'classnames'
    import './Notifier.css'

    interface NotifierProps {
      offline: boolean
    }

    export function Notifier({ offline }: NotifierProps) {
      const notifyClass = classnames('notify', { danger: offline })
      const message = offline
        ? 'CloudyCam is offline! Your images will be saved now and uploaded to your Cloudinary Media Library once your Internet connection is back.'
        : 'Take a picture and it will be uploaded to your Cloudinary Media Library.'

      return (
        <div className={notifyClass}>
          <p>
            <em>{message}</em>
          </p>
        </div>
      )
    }
```

This is a plain function component — no local state is needed, so there's
no reason to reach for a class here. It just reflects the `offline` prop it
receives from `App`.

Create `src/components/Notifier/Notifier.css`:

```text
    /* src/components/Notifier/Notifier.css */
    .notify {
      background-color: #0066b2;
      padding: 20px;
      text-align: center;
      color: white;
      margin-bottom: 20px;
    }

    .notify.danger {
      background-color: #d77623;
    }
```
