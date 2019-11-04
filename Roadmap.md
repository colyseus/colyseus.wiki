- Support complex matchmaking queries ([#259](https://github.com/colyseus/colyseus/issues/259), [#263](https://github.com/colyseus/colyseus/issues/263))
- Allow limiting the number of rooms each process can handle ([#155](https://github.com/colyseus/colyseus/issues/155))
  - Spawn new rooms on processes with the fewer number of rooms created (more CPU available)
- Support for splitting and filtering views ([#59](https://github.com/colyseus/colyseus/issues/59))
- Support transport layers other than WebSocket ([#48](https://github.com/colyseus/colyseus/issues/48))
- Push Notifications for [`@colyseus/social`](https://github.com/colyseus/colyseus-social)
- Improve [`@colyseus/monitor`](https://github.com/colyseus/colyseus-monitor) to display [`@colyseus/social`](https://github.com/colyseus/colyseus-social) data
- ~Extract matchmaking to its own repo/service ([#176](https://github.com/colyseus/colyseus/issues/176#issuecomment-449371515))~
- ~Allow using immutable state management libs, such as [mobx](https://github.com/mobxjs/mobx) and [vuex](https://github.com/vuejs/vuex) ([#213](https://github.com/colyseus/colyseus/issues/213))~
- ~Allow customizing the serialization method, rather than always using Fossil's Delta by default. ([#58](https://github.com/colyseus/colyseus/issues/58))~

## Aimed new client integration:

- [GameMaker (GML)](http://github.com/colyseus/colyseus-gml)
- MonoGame (C#)
- Godot (C++) ([#195](https://github.com/colyseus/colyseus/issues/195))
- Unreal Engine (C++) ([#16](https://github.com/colyseus/colyseus/issues/16))
- ~Cocos2d-X (C++) ([Forum](https://discuss.colyseus.io/topic/40/cocos2d-x-colyseus-client-issue))~