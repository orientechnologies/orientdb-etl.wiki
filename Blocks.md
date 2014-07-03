**Blocks** components execute operations.

### LET
Assigns variable in the ETL process context.

- Component name: **let**

#### Syntax
| Parameter | Description | Mandatory | Default value |
|-----------|-------------|-----------|-----------|
|name|Variable name. Doesn't matter if has the $ as prefix, it will be stored without it|true|-|
|value|Value to assign|true|-|

#### Example
Concats the $fileName variable to $fileDirectory to create the new variable $filePath:

```json
{ let: { name: "$filePath",  value: "$fileDirectory.append( $fileName )"} },
```
