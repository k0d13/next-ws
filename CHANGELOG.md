# next-ws

## 3.0.1

### Patch Changes

- 4d4a987: Stop warning about Next.js versions newer than the last one tested, every version in the supported range is now checked daily

## 3.0.0

### Major Changes

- e29605d: Require Next.js 15.0.0 or later, Node.js 20.9 or later and ws 8 or later, remove the deprecated `SOCKET` handler and `next-ws/client` entry, and ship an ESM build alongside CommonJS.
  
  Replace the adapter's automatic relaying with rooms. Clients join rooms with `join()`, and `broadcast()` sends to a room on every instance through the adapter, which now only carries what is broadcast. `getClients()` lists a room's local clients.
  
  `context.params` in `UPGRADE` is now a promise, like in route handlers, so Next.js's own `RouteContext` type fits it. Its values can still be read without awaiting.
  
  `headers()` and `cookies()` resolve to a promise inside `UPGRADE`, as they do everywhere else in Next.js.

### Minor Changes

- 9ef5f30: Install with no dependencies, as the CLI bundles what it needs in place of jscodeshift. Patching now fails with a clear error when Next.js has changed, rather than appearing to succeed, writes nothing unless every step applies, cleanly replaces patches made by next-ws 2, and supports every Next.js 15 and 16 release without a next-ws update
- 9ef5f30: Hold messages a client sends before `UPGRADE` listens for them, read the adapter and WebSocket server when they are first needed so `instrumentation.ts` can set them, wait for Next.js to finish starting before handling upgrades, leave unmatched upgrades to a custom server's own listeners, abort `request.signal` when the connection closes, match routes the way Next.js does (including parameter names such as `[post-id]`) and cache them in production

### Patch Changes

- e29605d: Fix `-y` and `-e` CLI flags, reject unmatched upgrades with an HTTP status, keep `headers()` and `cookies()` working inside socket event listeners, decode route params, match root routes, and stop malformed requests from crashing the server

## 2.2.19

### Patch Changes

- 8cfb186: Bump patch supported range to 16.4.2
- 3344756: Fix `WebSocketProvider` not exposing its socket until a re-render, and reconnecting on every render when given an inline `protocols` array

## 2.2.18

### Patch Changes

- 3462224: Bump patch supported range to 16.4.0
- 5d9db33: Bump patch supported range to 16.4.1

## 2.2.17

### Patch Changes

- 241c0f4: Fix WebSocket upgrades hanging on the first connection to a route after a fresh process start.
- f7dcda8: Bump patch supported range to 16.3.8
- 70c3a71: Bump patch supported range to 16.3.7

## 2.2.16

### Patch Changes

- 837c43b: Bump patch supported range to 16.3.6

## 2.2.15

### Patch Changes

- 52c6d9c: Bump patch supported range to 16.3.5

## 2.2.14

### Patch Changes

- 2971f47: Bump patch supported range to 16.3.4

## 2.2.13

### Patch Changes

- 0954422: Bump patch supported range to 16.3.3

## 2.2.12

### Patch Changes

- 1bdca16: Bump patch supported range to 16.3.2

## 2.2.11

### Patch Changes

- 4ed1554: Bump patch supported range to 16.3.0

## 2.2.10

### Patch Changes

- fb1c4ea: Bump patch supported range to 16.2.12

## 2.2.9

### Patch Changes

- f6440a8: Bump patch supported range to 16.2.10
- bfb64a5: Bump patch supported range to 16.2.11

## 2.2.8

### Patch Changes

- 15d0c44: Bump patch supported range to 16.2.9
- 9512353: Bump patch supported range to 16.2.7

## 2.2.7

### Patch Changes

- 207356d: Bump patch supported range to 16.2.6

## 2.2.6

### Patch Changes

- 9b670ed: Bump patch supported range to 16.2.5

## 2.2.5

### Patch Changes

- 674dc9d: Bump patch supported range to 16.2.4

## 2.2.4

### Patch Changes

- d8fb66b: Bump patch supported range to 16.2.3

## 2.2.3

### Patch Changes

- 53af0c9: Bump patch supported range to 16.2.2

## 2.2.2

### Patch Changes

- 18577d0: Bump patch supported range to 16.2.1

## 2.2.1

### Patch Changes

- 47e2263: Bump patch supported range to 16.2.0

## 2.2.0

### Minor Changes

- 4685b45: Add WebSocket adapter support for multi-instance deployments

### Patch Changes

- 871d661: Bump patch supported range to 16.1.7

## 2.1.17

### Patch Changes

- 7cd1d9d: Support ws CJS export and use Server when WebSocketServer is missing

## 2.1.16

### Patch Changes

- b6f2d43: Bump patch supported range to 16.1.6
- 569d1cd: Bump patch supported range to 16.1.5

## 2.1.15

### Patch Changes

- 170d191: Bump patch supported range to 16.1.4

## 2.1.14

### Patch Changes

- 50210ec: Bump patch supported range to 16.1.3
- e893fb2: Bump patch supported range to 16.1.2

## 2.1.13

### Patch Changes

- 2f33fe6: Fix incorrect priority on route matching

## 2.1.12

### Patch Changes

- 9bffbf4: Bump patch supported range to 16.1.1

## 2.1.11

### Patch Changes

- f8b8d70: Bump patch supported range to 16.1.0

## 2.1.10

### Patch Changes

- 02f578a: Bump patch supported range to 16.0.10

## 2.1.9

### Patch Changes

- cbffdcf: Bump patch supported range to 16.0.8

## 2.1.8

### Patch Changes

- 87152c2: Bump patch supported range to 16.0.5
- 1435fb2: Bump patch supported range to 16.0.6
- 9d049a0: Bump patch supported range to 16.0.7

## 2.1.7

### Patch Changes

- 36e429f: Bump patch supported range to 16.0.2
- 9c636dc: Bump patch supported range to 16.0.4
- 4c8be19: Bump patch supported range to 16.0.3

## 2.1.6

### Patch Changes

- 782a2d6: Bump patch supported range to 16.0.0
- ecddf0b: Bump patch supported range to 16.0.1

## 2.1.5

### Patch Changes

- 751dcc6: Bump patch supported range to 15.5.5
- 8e4e1bc: Bump patch supported range to 15.5.6

## 2.1.4

### Patch Changes

- 928b966: Bump patch supported range to 15.5.4

## 2.1.3

### Patch Changes

- f3ac6fc: Bump patch supported range to 15.5.3

## 2.1.2

### Patch Changes

- 5624dda: Add patch step to allow UPGRADE exports from route modules

## 2.1.1

### Patch Changes

- fde9dc7: Bump patch supported range to 15.5.1
- e318e37: Bump patch supported range to 15.5.2

## 2.1.0

### Minor Changes

- 2d2926b: Migrate patches to use ast parser instead of find/replace
- 30be438: Remove environment checks for getting persistent variables
- 1e29ec2: Drop esm build, ship cjs only
- 806c873: Introduce `UPGRADE` handler, mark `SOCKET` as deprecated
- b981361: Add request async storage for upgrade handlers
- 064cfd4: Catch and handle errors inside socket handlers

### Patch Changes

- 064cfd4: Fix not emitting connection event on websocket server
- 064cfd4: Prevent double-attaching upgrade listener
- 064cfd4: Support optional catch-all routes in matcher

## 2.0.14

### Patch Changes

- 9611355: Bump patch supported range to 15.4.7
- eff3087: Bump patch supported range to 15.5.0

## 2.0.13

### Patch Changes

- 86e459f: Bump patch supported range to 15.4.6

## 2.0.12

### Patch Changes

- 8b2a27e: Bump patch supported range to 15.4.2
- ff6aa44: Bump patch supported range to 15.4.3

## 2.0.11

### Patch Changes

- f4defd1: Bump patch supported range to 15.4.1

## 2.0.10

### Patch Changes

- 16a1e06: Bump patch supported range to 15.3.5
- b68bfdd: Escape dist path for safe require() usage

## 2.0.9

### Patch Changes

- 0c769e0: Bump patch supported range to 15.3.4

## 2.0.8

### Patch Changes

- 676a3f4: Bump patch supported range to 15.3.3
- 97fc08c: Bump patch supported range to 15.3.2

## 2.0.7

### Patch Changes

- ed876c4: Bump patch supported range to 15.3.1
- 01df147: Await default property of route module

## 2.0.6

### Patch Changes

- 8b30765: Add support for next config `basePath`
- 1051ec2: Bump patch supported range to 15.2.4

## 2.0.5

### Patch Changes

- 2af0987: Bump patch supported range to 15.2.3

## 2.0.4

### Patch Changes

- c37c965: Bump patch supported range to 15.2.2

## 2.0.3

### Patch Changes

- 0fe2960: Bump patch supported range to 15.2.1

## 2.0.2

### Patch Changes

- eee09c9: Bump patch supported range to 15.2.0
- b3a28f0: Mark client context as deprecated

## 2.0.1

### Patch Changes

- f0dbc9e: Fix not correctly getting socket handler on custom servers
- 442c788: Reduce package bundle size

## 2.0.0

### Major Changes

- 339915b: Merged the core and CLI packages into a single package. This change does not introduce any breaking changes to the public API of the core package.
