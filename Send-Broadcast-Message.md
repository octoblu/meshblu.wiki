Sending a message from device to device creates a series of jobs in [[Meshblu Core]].

Basic Rules:
 * Only publish to Redis in `*Received` jobs
 * `Subscription*` jobs can only create other `Subscription*` jobs
 * `*Receieved` jobs can only create `*Received` jobs

## Scenario: Device `A` broadcasts a message, Device `B` is subscribed to `A`

#### Meshblu Message
```cson
devices: ["*"]
payload: "HI"
```

#### Device A Configuration
```cson
meshblu:
  whitelists:
    broadcast:
      received: B: {}
```

#### Subscriptions
A Device must explicitly subscribe to any message type it wants to receive in the [[Firehose]].
```cson
emitterUuid: "A"
subscriberUuid: "B"
type: "broadcast.sent"

emitterUuid: "B"
subscriberUuid: "B"
type: "broadcast.received"
```

![](http://www.websequencediagrams.com/files/render?link=5WKHQa3KZa2j1T69aieJ)

## Scenario: Device `A` broadcasts a message, Device `B` is subscribed to `A`, Device `C` is subscribed to `B`

#### Meshblu Message
```cson
devices: ["*"]
payload: "HI"
```

#### Device A Configuration
```cson
meshblu:
  whitelists:
    broadcast:
      received: B: {}
```

#### Device B Configuration
```cson
meshblu:
  whitelists:
    broadcast:
      received: C: {}
```

#### Subscriptions
A Device must explicitly subscribe to any message type it wants to receive in the [[Firehose]].
```cson
emitterUuid: "A"
subscriberUuid: "B"
type: "broadcast.sent"

emitterUuid: "B"
subscriberUuid: "B"
type: "broadcast.received"

emitterUuid: "B"
subscriberUuid: "C"
type: "broadcast.received"
```

![](http://www.websequencediagrams.com/files/render?link=N8lEkXUJYDIQjgfrMh2F)
