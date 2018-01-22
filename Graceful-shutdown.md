Colyseus provides graceful shutting down mechanism by default. These actions will be performed before the process kill itself:

- Disconnect all connected clients asynchronously (`Room#onLeave`)
- Dispose all spawned rooms asynchronously (`Room#onDispose`)
- Perform optional asynchronous callback before shutting down the process (`Server#onShutdown` / `ClusterServer#onShutdown`)

If you're performing async tasks on `onLeave` / `onDispose`, you should return a `Promise`, and resolve it when the task is ready. The same applies to `onShutdown(callback)`.