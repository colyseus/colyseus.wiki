_This page has a list of features and improvements for both Colyseus (Multiplayer Framework) and Colyseus Cloud (paid managed infrastructure/hosting)_

- Timeline is open. This list is not exhaustive.
- The order of items may not reflect their priority or importance
- Feel free to discuss any of these items either on [Discord](http://chat.colyseus.io/) or [GitHub Discussions](https://github.com/orgs/colyseus/discussions)

## Colyseus Framework

- `@colyseus/schema`: introduce a “data ownership” model; deprecate filters
- `@colyseus/schema`: improve encoding speed (try to use a similar approach as [msgpackr](https://github.com/kriszyp/msgpackr)(https://github.com/kriszyp/msgpackr))
- `@colyseus/schema`: improve/fix synching arrays ([see example](https://github.com/orgs/colyseus/discussions/589))
- deprecate schema-encoded **messages** (this feature [was added](https://github.com/colyseus/colyseus/issues/315)(https://github.com/colyseus/colyseus/issues/315) because Unity once lacked typed messages)
- add request/response methods to rooms ([[requested by dengzhaofun](https://github.com/colyseus/colyseus/issues/331)](https://github.com/colyseus/colyseus/issues/331))
- wild idea: support RPC calls via schema instances [? elaborate]
- matchmaking: introduce a new “queue” type
    - a queue would keep more clients than needed to start a match;
    - user to specifies logic that combines clients into a new room
    - reserve seat for selected clients and redirect them to the new created room
- database + user auth system.
- support [experimental WebTransport](https://github.com/fails-components/webtransport) transport option
- fork and support a Godot SDK https://github.com/gsioteam/godot-colyseus

## Colyseus Cloud

- Allow horizontal scalability + load balancer
    - Allow to increase/decrease the number of instances
- Allow seeing graphs by the hour: (kept for 7 days)
    - CPU Usage
    - Memory usage
    - CCU
    - Number of rooms spawned
- No downtime deployments (need 2+ instances per region)
- Improve progressbar of bandwidth usage (monthly)
- Support subscribing to add-ons on the application:
    - Database (small, medium, large)
    - Object Storage (aka S3)