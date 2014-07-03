Welcome to the OrientDB-ETL module. By using this module you can easily move data from and to OrientDB.

Available Components
- [[Blocks]]
- [[Extractors]]
- [[Transformers]]
- [[Loaders]]

Examples:
- [Import DBPedia](Import-from-DBPedia)

## Configuration Syntax
```
{
  "config": {
    <name>: <value>
  },
  "begin": [
    { <block-name>: { <configuration> } }
  ],
  "extractor" : {
    { <extractor-name>: { <configuration> } }
  },
  "transformers" : [
    { <transformer-name>: { <configuration> } }
  ],
  "loader" : { <loader-name>: { <configuration> } },
  "end": [
   { <block-name>: { <configuration> } }
  ]
}
```