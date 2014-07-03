**Extractor** components are the first part of the ETL process responsible of extracting data.

### line
Extract a file content line by line. Files can be text or compressed with tar.gz.

- Component name: **line**
- Output class: [**String**]

#### Syntax
| Parameter | Description | Type | Mandatory | Default value |
|-----------|-------------|------|-----------|-----------|
|path|File path|string|true|-|
|lock|Lock the file while the extraction phase|boolean|false|false|


#### Example
Extract from the file "/temp/actor.tar.gz":

```json
{ "line": { "path": "/temp/actor.tar.gz", "lock" : true } }
```