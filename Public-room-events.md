> This feature has been introduced in version 0.5.10

You can listen to room events per registered room handler, outside the room scope, by listening to these events:

- `"create"` - when room has been created
- `"dispose"` - when room has been disposed
- `"join"` - when a client join the room
- `"leave"` - when a client leave the room

**Example:**

```typescript
gameServer.register("chat", ChatRoom).
  on("create", (room) => {
    console.log("room created:", room.roomId)
  }).
  on("dispose", (room) => {
    console.log("room disposed:", room.roomId)
  }).
  on("join", (room, client) => {
    console.log(client.id, "joined", room.roomId)
  }).
  on("leave", (room, client) => {
    console.log(client.id, "left", room.roomId)
  });
```

**Note:** It's completely discouraged to use these methods to manipulate room state. Implement the [abstract methods](Room-API#abstract-methods) in your room class instead.