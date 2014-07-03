


## OrientDB loader
### Syntax
```json
"orientdb": {
```
| Parameter | Description | Mandatory | Default value |
+-----------+-----------+-----------+-----------
|dbURL|Database URL|true|-|
|dbUser|User Name|false|admin|
|dbPassword|User Password|false|admin|
|dbAutoCreate|If the database not exists, create it automatically|false|true|
|tx||false|false|
|batchCommit||false|0|
|dbType||false|document|
|indexes|Contains the indexes used on ETL process. Before starting any declared index not present in database will be created automatically. |false|-|
```
    }
```

### Example
```json
"orientdb": {
      "dbURL": "plocal:/temp/databases/dbpedia",
      "dbUser": "admin",
      "dbPassword": "admin",
      "dbAutoCreate": true,
      "tx": false,
      "batchCommit": 1000,
      "dbType": "graph",
      "indexes": [{"class":"V", "fields":["URI:string"], "type":"UNIQUE" }]
    }
```