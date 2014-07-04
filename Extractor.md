**Extractor** components are the first part of the ETL process responsible of extracting data.

## Available Extractors

|  |  |  |  |
|-----|-----|-----|-----|
|[LINE(File)](Extractor#line)|[JDBC](Extractor#jdbc)| | |

### LINE
Extracts a file content line by line. Files can be text or compressed with tar.gz.

- Component name: **line**
- Output class: [**String**]

#### Syntax
| Parameter | Description | Type | Mandatory | Default value |
|-----------|-------------|------|-----------|-----------|
|path|File path|string|true|-|
|lock|Lock the file while the extraction phase|boolean|false|false|


#### Example
Extracts from the file "/temp/actor.tar.gz":

```json
{ "line": { "path": "/temp/actor.tar.gz", "lock" : true } }
```


### JDBC
Extracts data from any **DBMS** that support [JDBC](http://en.wikipedia.org/wiki/JDBC_driver) driver. In order to get the ETL component to connect to the source database, put the DBMS's JDBC driver in the **classpath** or **$ORIENTDB_HOME/lib** directory.

- Component name: **jdbc**
- Output class: [**ODocument**]

#### Syntax
| Parameter | Description | Type | Mandatory | Default value |
|-----------|-------------|------|-----------|-----------|
|driver|JDBC Driver class|string|true|-|
|url|JDBC URL to connect|string|true|-|
|userName|DBMS User name|string|true|-|
|userPassword|DBMS User password|string|true|-|
|query|Query that extract the record to import|string|true|-|
|queryCount|Query that return the count of the fetched records. This is used to provide a correct progress indicator|string|false|-|

#### Example
Extracts all the Client from the MySQL database "test" hosted on localhost:

```json
jdbc: { driver: "com.mysql.jdbc.Driver", url: "jdbc:mysql://localhost/test", userName: "root", userPassword: "", query: "select * from Client" }
```