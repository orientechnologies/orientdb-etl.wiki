**Blocks** components execute operations.

### LET
Assigns variable in the ETL process context.

- Component name: **let**

#### Syntax
| Parameter | Description | Type | Mandatory | Default value |
|-----------|-------------|------|-----------|-----------|
|name|Variable name. Doesn't matter if has the $ as prefix, it will be stored without it|string|true|-|
|value|Value to assign|any|true|-|

#### Example
Concats the $fileName variable to $fileDirectory to create the new variable $filePath:

```json
{ "let": { "name": "$filePath",  "value": "$fileDirectory.append( $fileName )"} }
```

### CODE
Execute a snippet of code in any of the JVM supported languages. Default is Javascript.

- Component name: **code**

#### Syntax
| Parameter | Description | Mandatory | Default value |
|-----------|-------------|-----------|-----------|
|language|Programming language used|string|false|Javascript|
|code|Code to execute|string|true|-|

#### Example

```json
{ "code": { "language": "Javascript",
            "code": "print('Hello World!');"} 
}
```
