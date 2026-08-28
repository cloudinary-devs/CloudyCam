# Creating and Testing a React App

## Create a React app

`create-react-app` is no longer maintained, so this tutorial scaffolds with
[Vite](https://vite.dev/) instead, using its React + TypeScript template:

```text
    npm create vite@latest cloudy-cam-pwa -- --template react-ts
    cd cloudy-cam-pwa
    npm install
```

Add the two dependencies the rest of this tutorial relies on: the current
Cloudinary URL/layers SDK, and `classnames` for the `Notifier` component:

```text
    npm install @cloudinary/url-gen classnames
    npm install -D vite-plugin-pwa
```

## Test the sample app

Start the development server:

```text
    npm run dev
```

Vite prints a local URL (typically `http://localhost:5173`) — open it in
your browser to confirm the starter app renders before you start editing.

## Verify the toolchain

While you're here, run the checks from
[Dependency Review and Target Environment](dependency-review-and-environment.md)
so you're building on a clean baseline:

```text
    npm run build
    npm run lint
    npm audit
```

All three should complete without errors before you continue.
