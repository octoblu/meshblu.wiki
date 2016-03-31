The protocol adapters must follow the [request/response pattern](https://en.wikipedia.org/wiki/Request%E2%80%93response). Each request must include a unique `responseId`. The protocol adapter must wait for the response to be provided by [[Meshblu Core]] before sending a response to the `Client`.

### Protocol Adapter Implementations
 * [meshblu-core-protocol-adapter-coap](https://github.com/octoblu/meshblu-core-protocol-adapter-coap)
 * [meshblu-core-protocol-adapter-http](https://github.com/octoblu/meshblu-core-protocol-adapter-http)
 * [meshblu-core-protocol-adapter-http-streaming](https://github.com/octoblu/meshblu-core-protocol-adapter-http-streaming)
 * [meshblu-core-protocol-adapter-mqtt](https://github.com/octoblu/meshblu-core-protocol-adapter-mqtt)
 * [meshblu-core-protocol-adapter-socket.io](https://github.com/octoblu/meshblu-core-protocol-adapter-socket.io)
 * [meshblu-core-protocol-adapter-websocket](https://github.com/octoblu/meshblu-core-protocol-adapter-websocket)