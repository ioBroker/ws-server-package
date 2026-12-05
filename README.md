# @iobroker/ws-server-library

Server-side library that exposes the ioBroker object/state API to browser clients over **pure WebSockets**.

This package is used by WEB applications and adapters to communicate with ioBroker using websockets.

It was extracted from the `ioBroker.ws` adapter so the same socket implementation can be shared by `ioBroker.web` and `ioBroker.ws` (and other WEB adapters).

It behaves almost like `ioBroker.socketio`, but does not use the `socket.io` library — since v4 the socket.io protocol is only *simulated* over native WebSockets.

> This is a **library**, not an adapter. End users do not install it directly; it is a dependency of the WEB adapters listed above.

You can find in the example [directory](https://github.com/ioBroker/ioBroker.ws/tree/master/example) a simple application that uses this interface to show some data.

## Usage

The library is consumed from inside an ioBroker adapter, after an HTTP(S) server and a session store already exist. The high-level entry point is `IOSocketClass`:

```ts
import { IOSocketClass } from '@iobroker/ws-server-library';
import type { SocketSettings, Store } from '@iobroker/socket-classes';

const io = new IOSocketClass(
    server,    // http.Server | https.Server the adapter already listens on
    settings,  // SocketSettings (from @iobroker/socket-classes)
    adapter,   // ioBroker.Adapter instance
    store,     // session Store (from @iobroker/socket-classes)
    checkUser, // optional (user, pass, cb) => void credential check
);

// broadcast to all connected clients
io.publishAll('stateChange', id, state);
io.publishFileAll(id, fileName, size);
io.sendLog(logMessage);

// on adapter unload
io.close();
```

The supported client-facing methods (the actual WebSocket protocol) are implemented in [`@iobroker/socket-classes`](https://github.com/ioBroker/ioBroker.socket-classes#web-methods). For the browser side use the [socket client](https://github.com/ioBroker/socket-client).

### Exports

| Export            | Description                                                                                                                        |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------|
| `IOSocketClass`   | High-level wrapper an adapter instantiates (see above).                                                                            |
| `SocketWS`        | The `SocketCommon` subclass that implements the WS-specific auth, sessions and broadcasting. Use directly only for advanced cases. |
| `WebSocketClient` | Type of a single client connection (re-exported from the `@iobroker/ws-server` transport).                                         |
| `WsConfig`        | Type of the adapter `native` configuration (port, auth, secure, TLS certs, …).                                                     |
| `./socket.io.js`  | The bundled `@iobroker/ws` browser client, so the consuming adapter can serve it to browsers.                                      |

## ioBroker concepts

By using this interface you should understand the [basics and concept](https://github.com/ioBroker/ioBroker) of the system, and the [structure of the objects](https://github.com/ioBroker/ioBroker/blob/master/doc/SCHEMA.md).

### Object
An object is the description of a data point or a group. A group that contains other data points is a *channel*; a group of channels is a *device*. Objects are meta-information (min/max, unit, name, default value, value type, communication info, …).

### State
A state is the actual value of a data point:
```js
const state = {
    "val": VALUE,
    "ack": ACKNOWLEDGED,
    "ts": TIMESTAMP,                 // new Date(state.ts)
    "lc": TIMESTAMP_of_last_change,
    "from": ADAPTER_NAME,
    "q": QUALITY
};
```
States change far more frequently than objects (objects are normally written once, at creation).

### Acknowledgment
Every state has an `ack` flag that shows the direction of the command:
- `ack=false` — some adapter *wants to control* (write) the value, so the command will be executed (e.g. light will be switched on).
- `ack=true` — the device *informs* about a new value (e.g. light was switched on manually, or motion was detected).

### Quality
Every data point has a `q` (quality) attribute.

<!--
	Placeholder for the next version (at the beginning of the line):
	### **WORK IN PROGRESS**
-->

## Changelog
### **WORK IN PROGRESS**
* (@GermanBluefox) Long requests no longer end with "timeout" after 30 seconds: the server (`@iobroker/ws-server` 4.6.0) reports every 5 seconds the requests that are still being worked on, and the delivered browser client (`@iobroker/ws` 3.2.0) keeps waiting for them, up to 10 minutes. This made the export of large vis-2 projects stop without a message (ioBroker/ioBroker.vis-2#760)

### 5.0.12 (2026-12-05)
* (@GermanBluefox) The delivered browser client `socket.io.js` (`@iobroker/ws` 3.1.4) works again in Safari before 16.4 (iOS/iPadOS 15 and older): it contained a class static block, so the file could not be parsed there and vis-2 stayed on its loading screen (ioBroker/ioBroker.web#750)

### 5.0.11 (2026-12-02)
* (@GermanBluefox) The socket answers `extendObject` (socket-classes 2.13.0, with the same right `object.write` as `setObject`); before, a client calling it waited for ever

### 5.0.10 (2026-11-30)
* (@GermanBluefox) Improved authentication

### 5.0.9 (2026-11-30)
* (@GermanBluefox) Fixed: `passport` was loaded by `SocketWS` but not declared as a dependency. Where npm installed it
  below the adapter instead of at the top level, the adapter (e.g. web 9.7.0) failed to start with
  `Cannot find module 'passport'`

### 5.0.8 (2026-10-14)
* (@GermanBluefox) Updated packages

### 5.0.7 (2026-10-05)
* (@GermanBluefox) Updated packages

### 5.0.6 (2026-10-02)
* (@GermanBluefox) Fixed: a websocket whose access token was not accepted stayed open without a single
  command handler, so the client could not announce the token it had just fetched and waited for an answer
  that could not come until its own timeout closed the connection. With authentication enabled, every page
  behind this server took seconds to come up after the access token had expired and sometimes did not come
  up at all. The fix is in `@iobroker/socket-classes`, whose lowest accepted version is raised to 2.6.2

### 5.0.5 (2026-09-24)
* (@GermanBluefox) Updated `@iobroker/ws-server` library
* (@GermanBluefox) Added tests

### 5.0.4 (2026-08-31)
* (@GermanBluefox) Updated `@iobroker/ws-server` library

### 5.0.2 (2026-06-20)
* (@GermanBluefox) Initial commit. Extracted the socket implementation from the `ioBroker.ws` adapter into a shared library

## License
The MIT License (MIT)

Copyright (c) 2014-2026 @GermanBluefox <dogafox@gmail.com>
