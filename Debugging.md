The server provides some debug messages that you can enable individually per category, by setting the `DEBUG` environment variable.

To enable all logs, you can run your server using:

```
DEBUG=colyseus:* node server.js
```

### `colyseus:patch`

Logs the number of bytes and interval between patches broadcasted to all clients.

### `colyseus:patch:data`

Displays a human-readable version of the data broadcasted to all clients.

### `colyseus:cluster`

Logs when worker processes are spawned and re-spawned.

### `colyseus:matchmaking`

Logs the messages sent back and forth from master node to worker processes. You'll see them only if using `ClusterServer`.

