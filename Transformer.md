Transformer components are executed in pipeline and transform an received input returning an output. 

Available Transformers

|  |  |  |  |
|-----|-----|-----|-----|
|[CSV](Transformer#csv)|[MERGE](Transformer#merge)|[VERTEX](Transformer#vertex)| |


### CSV
Assigns variable in the ETL process context.

- Component name: **let**
- Supported inputs types: [**String**]
- Output: **ODocument**

#### Syntax
| Parameter | Description | Type | Mandatory | Default value |
|-----------|-------------|------|-----------|-----------|
|separator|Column separator|char|false|,|
|columnsOnFirstLine|Columns are described in the first line|boolean|false|true|
|columns|Columns array containing names, and optionally types by postfixing names with :<type>. Specifying type guarantee better performance|string[]|false|-|
|nullValue|value to consider as NULL. Default is not declared|string|false|-|
|stringCharacter|String character delimiter|char|false|"|
|skipFrom|Line number where start to skip|integer|true|-|
|skipTo|Line number where skip ends|integer|true|-|

#### Example
Transforms a row in CSV (as ODocument), using comma as separator, considering "NULL" as null value and skipping the rows 2-4:
```json
{ "csv": { "separator": ",", "nullValue": "NULL", "skipFrom": 1, "skipTo": 3 } }
```

### MERGE
Merges input ODocument with another one, loaded by a lookup. Lookup can be a lookup against an index or a SELECT query.

- Component name: **merge**
- Supported inputs types: [**ODocument**, **OrientVertex**]
- Output: **ODocument**

#### Syntax
| Parameter | Description | Type | Mandatory | Default value |
|-----------|-------------|------|-----------|-----------|
|joinFieldName|Field name where the join value is saved|string|true|-|
|lookup|Can be the index name where to execute the lookup, or a SELECT query|string|true|-|
|unresolvedLinkAction|Action to execute in case the JOIN hasn't been resolved. Actions can be: 'NOTHING' (do nothing), WARNING (increment warnings), ERROR (increment errors), HALT (interrupt the process), SKIP (skip current row).|string|false|NOTHING|

#### Example
Merges current record against the record returned by the lookup on index "V.URI" with the value contained in the  field "URI" of the input's document:
```json
{ "merge": { "joinFieldName":"URI", "lookup":"V.URI" } }
```

### VERTEX
Transforms a ODocument in a OrientVertex.

- Component name: **vertex**
- Supported inputs types: [**ODocument**, **OrientVertex**]
- Output: **OrientVertex**

#### Syntax
| Parameter | Description | Type | Mandatory | Default value |
|-----------|-------------|------|-----------|-----------|
|class|Vertex class name to assign|string|false|V|

#### Example
Transform the ODocument in a Vertex setting as class the value of "$className" variable:
```json
{ "vertex": { "class": "$className"} }
```
