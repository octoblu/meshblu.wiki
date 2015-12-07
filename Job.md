A [[Job]] is a chain of [[Filters|Filter]] and [[Tasks|Task]], using [HTTP status codes](https://httpstatuses.com/) to control the flow from task to task.

When the chain of tasks reaches the "end of the line" (no other tasks to call) the [[Job]] response is created and placed in the response queue.

```json
ExampleJob:
  start: 'check-cache'
  tasks:
    'check-cache':
      task: 'meshblu-core-task-check-cache'
      cacheNamespace: 'example'
      on:
        404: 'fetch-data'
    'fetch-data':
      task: 'meshblu-core-task-fetch-data'
      databaseCollection: 'datum'
```

In the above example, if the response from `check-cache` is a [204](https://httpstatuses.com/204), the response will be sent to the [[Protocol Adapter]] and then returned to the `Client`. If instead `check-cache` returns a [404](https://httpstatuses.com/404), `fetch-data` will be invoked and its response will be sent to the [[Protocol Adapter]].

### Using Filters

A [[Filter]] is a pre-defined chain of tasks. It is defined similar to a [[Task]], using the `filter` key.

```json
AuthenticatedExample:
  start: 'authenticate'
  tasks:
    'authenticate':
      filter: 'authenticate'
      on:
        404: 'fetch-data'
    'fetch-data':
      task: 'meshblu-core-task-fetch-data'
      databaseCollection: 'datum'
```

In this example, when the final [[Task]] of the `authenticate` [[Filter]] is complete, the normal control flow will resume. If the filter reaches the "end of the line" (no other tasks to call) the [[Job]] response is created and placed in the response queue.
