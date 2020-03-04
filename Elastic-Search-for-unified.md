New Instance:
> es-unified7.cern.ch

Old Instance:
> es-unified.cern.ch

Mapping:
```
"mappings": {
    "_doc": {
      "properties": {
        "date": {
          "type": "keyword"
        },
        "@timestamp": {
          "type": "date"
        },
        "author": {
          "type": "text"
        },
        "meta": {
          "type": "keyword"
        },
        "subject": {
          "type": "text"
        },
        "text": {
          "type": "keyword"
        },
        "timestamp": {
          "type": "double"
        }
      }
    }
```

To get access, join the egroup: cms-comp-ops-workflow-team-admin