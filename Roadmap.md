
### Overview:

- ~~Support vertical scalability ([#43](https://github.com/gamestdio/colyseus/issues/43))~~ - ✔
- Support transport layers other than WebSocket. ([#48](https://github.com/gamestdio/colyseus/issues/48), suggested by [@darkyen](https://github.com/darkyen))
- Standardize how to authenticate users in a secure way. ([#49](https://github.com/gamestdio/colyseus/issues/49), suggested by [@darkyen](https://github.com/darkyen))
- Support serialization methods other than Fossil's Delta algorithm. ([48#issuecomment-307901467](https://github.com/gamestdio/colyseus/issues/48#issuecomment-307901467), suggested by [@derwish-pro](https://github.com/derwish-pro))
- PM2 support ([#56](https://github.com/gamestdio/colyseus/issues/56))
- Support horizontal scalability. ([#57](https://github.com/gamestdio/colyseus/issues/57))

In order to achieve these goals, it would be great to split Colyseus's internal parts as composable modules. Specially match-making, which is the most complex feature to deal with by having multiple servers/processes running.