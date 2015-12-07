Meshblu is split into two major functions, `Commands` and `Message Streaming`. Let's take a look at the `Command` side.

### Anatomy of a Job

The protocol adapters must follow a [request/response pattern](https://en.wikipedia.org/wiki/Request%E2%80%93response). Every request must include a unique `responseId`. The protocol adapter must wait for the response to be provided by `Meshblu Core` before sending a response to the `Client`. 

In order to maximize performance every `Command` is placed into a queue as a `Job`.

A `Job` is a chain of `Tasks`, using [HTTP status codes](https://httpstatuses.com/) to control the flow from task to task. 
Tasks have a few simple rules:

1. The return value of a task will not be provided to the subsequent task
1. Tasks should focus on performing a single activity
1. Tasks may only access a single `Cache Namepsace` and/or `Database Collection`

When the chain of tasks reaches the "end of the line" (no other tasks to call) the Job response is created and placed in the response queue.

```
ExampleTask:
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

In the above example, if the response from `check-cache` is a [204](https://httpstatuses.com/204), the response will be sent to the `Protocol Adapter` and then returned to the `Client`. If instead `check-cache` returns a [404](https://httpstatuses.com/404), `fetch-data` will be invoked and its response will be sent to the `Protocol Adapter`.