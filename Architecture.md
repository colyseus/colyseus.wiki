> THIS IS A DRAFT DOCUMENT

## Clustered Environment


```
                +----------------+                                                      
                | Master process |                                                      
                +--------|-------+                                                      
                         |                                                              
              +----------+-----------+                                                  
              | Match-making process |                                                  
              +----------------------+                                                  
                         |                                                              
         +----------------                                                              
         |                                                                              
+--------|-------+----------------+----------------+                                    
| Worker process | Worker process | Worker process |                                    
+----------------+----------------+----------------+                                    
  # FooRoom        # FooRoom        # QuxRoom                                           
  # BarRoom                
```

## Master process

The master process will handle redirecting the WebSocket connection to the suitable process. When not connected to a room, the Match-making process will be selected for that connection.

## Match-making process

The Match-making process is responsible for responding to requests for joining a room/session. After the request has been completed, the client will establish a new WebSocket connection which will be redirected the Worker process that room is living in.

## Worker process

Each Worker processes can handle multiple rooms/sessions.

# State sync / Binary patches

When connected to a Room, all the clients should have access to the full state available from the server. Here's how it works:

- Upon the first connection, the client receives the latest encoded room state.
- At the `patchRate` interval (default: 50ms), the server will encode the whole room state again. If it differs from the latest encoded state - the delta is encoded and sent to all connected clients.
- When the client receives the delta, it is applied against the latest encoded state (the result of the last applied patch), and then decoded.