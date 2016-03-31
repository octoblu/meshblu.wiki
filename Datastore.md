A [[Datastore]] is a preconfigured object set to access an individual collection. The `datastoreCollection` is declared in the [[Task]].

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

See [octoblu/meshblu-core-datastore](https://github.com/octoblu/meshblu-core-datastore) for more details.