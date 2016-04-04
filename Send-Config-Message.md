Sending a message from device to device creates a series of jobs in [[Meshblu Core]].

Basic Rules:
 * Only publish to Redis in `*Received` jobs
 * `Subscription*` jobs can only create other `Subscription*` jobs
 * `*Receieved` jobs can only create `*Received` jobs

## Scenario: Device `A` emits a `config` message, Device `B` is subscribed to `A`

#### Meshblu Message
```cson
uuid: "A"
updatedAt: "2016-04-01 00:00:00"
```

#### Device A Configuration
```cson
meshblu:
  whitelists:
    configure:
      received: B: {}
```

#### Subscriptions
A Device must explicitly subscribe to any message type it wants to receive in the [[Firehose]].
```cson
emitterUuid: "A"
subscriberUuid: "B"
type: "configure.sent"

emitterUuid: "B"
subscriberUuid: "B"
type: "configure.received"
```

![](http://www.websequencediagrams.com/files/render?link=WvKSsDrSJlYNskn5XUpA)

## Scenario: Device `A` emits a `config` message, Device `B` is subscribed to `A`, Device `C` is subscribed to `B`

#### Meshblu Message
```cson
devices: ["*"]
payload: "HI"
```

#### Device A Configuration
```cson
meshblu:
  whitelists:
    configure:
      received: B: {}
```

#### Device B Configuration
```cson
meshblu:
  whitelists:
    configure:
      received: C: {}
```

#### Subscriptions
A Device must explicitly subscribe to any message type it wants to receive in the [[Firehose]].
```cson
emitterUuid: "A"
subscriberUuid: "B"
type: "configure.sent"

emitterUuid: "B"
subscriberUuid: "B"
type: "configure.received"

emitterUuid: "B"
subscriberUuid: "C"
type: "configure.received"
```

![](http://www.websequencediagrams.com/files/render?link=Kr5ScbtbwhPHzNd-w7gN)
