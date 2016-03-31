A [[Protocol Adapter]] translates between a specific [[Protocol]] and [[Meshblu Core]].

[[Protocol Adapter]] must follow the [request/response pattern](https://en.wikipedia.org/wiki/Request%E2%80%93response). Each request must include a unique `responseId`. The protocol adapter must wait for the response to be provided by [[Meshblu Core]] before sending a response to the `Client`.

## Example Pseudo-code
```coffee
# curl -X GET https://meshblu-http.octoblu.com/status

app.get '/status', (req, res) =>
  jobRequest =
    metadata:
      jobType: 'GetStatus'

  @jobManager.do 'request', 'response', jobRequest, (error, jobResponse) =>
    res.status(jobResponse.metadata.code).send(JSON.parse jobResponse.rawData)

# jobRequest =
#   metadata:
#     code: 204
#   rawData: '{"online":true}'
```

### Protocol Adapter Implementations
 * [octoblu/meshblu-core-protocol-adapter-coap](https://github.com/octoblu/meshblu-core-protocol-adapter-coap)
 * [octoblu/meshblu-core-protocol-adapter-http](https://github.com/octoblu/meshblu-core-protocol-adapter-http)
 * [octoblu/meshblu-core-protocol-adapter-http-streaming](https://github.com/octoblu/meshblu-core-protocol-adapter-http-streaming)
 * [octoblu/meshblu-core-protocol-adapter-mqtt](https://github.com/octoblu/meshblu-core-protocol-adapter-mqtt)
 * [octoblu/meshblu-core-protocol-adapter-socket.io](https://github.com/octoblu/meshblu-core-protocol-adapter-socket.io)
 * [octoblu/meshblu-core-protocol-adapter-websocket](https://github.com/octoblu/meshblu-core-protocol-adapter-websocket)