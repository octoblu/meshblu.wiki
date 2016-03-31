A [[Cache]] is a preconfigured object set to access an individual namespace in the Redis cache. The `cacheNamespace` is declared in the [[Task]].

### Example Job with Task (CSON)
```cson
SearchDevices:
  start: 'authenticate'
  tasks:
    'search-devices':
      task: 'meshblu-core-task-search-device'
      datastoreCollection: 'devices'
      cacheNamespace: 'cache:device'
```

See [octoblu/meshblu-core-cache](https://github.com/octoblu/meshblu-core-cache) for more details.