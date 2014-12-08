# Import from CSV to a Graph

This example is about importing a CSV file into OrientDB building a Graph. For the sake of simplicity consider only these 2 entities:
- POST
- COMMENT

Where the relationship is between Post and Comment as One-2-Many. One Post can have multiple Comments. We're representing them like they could appear in a RDBMS, but the source could be anything else.

With a RDBMS Post and Comment would be stored in 2 separate tables:

```
TABLE POST:
+----+----------------+
| id | title          |
+----+----------------+
| 10 | NoSQL movement |
| 20 | New OrientDB   |
+----+----------------+

TABLE COMMENT:
+----+--------+--------------+
| id | postId | text         |
+----+--------+--------------+
|  0 |   10   | First        |
|  1 |   10   | Second       |
| 21 |   10   | Another      |
| 41 |   20   | First again  |
| 82 |   20   | Second Again |
+----+--------+--------------+
```

In the RDBMS references One-2-Many are inverted from the target table (Comment) to the source one (Post). This is due to the inability of RDBMS to handle collection of values.

In OrientDB, instead, by using the Graph model the relationships are modeled as you think when you design an application: POSTs have edges to COMMENTs.

So, in a RDBMS you have:
```
Table POST    <- (foreign key) Table COMMENT
```
In OrientDB, the Graph model uses [Edges](Tutorial-Working-with-graphs.md) to manage relationships:
```
Class POST ->* (collection of edges) Class COMMENT
```
## (1) Export to CSV
If you're using a RDBMS or any other source, export your data in [CSV](Transformer.md#csv) format. ETL is able to parse also [JSON](Extractor.md#json) and directly RDBMS through [JDBC](Extractor.md#jdbc) drivers. However for the sake of simplicity in this example we're going to use [CSV](Transformer.md#csv) as source format.

Consider having 2 CSV files:
#### File posts.csv
**posts.csv** file, containing all the posts

```
id,title
10,NoSQL movement
20,New OrientDB
```

#### File comments.csv
**comments.csv** file, containing all the comments, with the relationship to the commented post
```
id,postId,text
0,10,First
1,10,Second
21,10,Another
41,20,First again
82,20,Second Again
```

## (2) ETL Configuration
OrientDB ETL tool requires only a JSON file to describe the ETL process as [Extractor](Extractor.md), a list of [Transformer](Transformer.md) to be executed in pipeline, and a [Loader](Loader.md), to load graph elements in OrientDB database.

Below 2 files containing the ETL to import Posts and Comments separately.

### post.json ETL file
```json
{
  "source": { "file": { "path": "/temp/datasets/posts.csv" } },
  "extractor": { "row": {} },
  "transformers": [
    { "csv": {} },
    { "vertex": { "class": "Post" } }
  ],
  "loader": {
    "orientdb": {
       "dbURL": "plocal:/temp/databases/blog",
       "dbType": "graph",
       "classes": [
         {"name": "Post", "extends": "V"},
         {"name": "Comment", "extends": "V"},
         {"name": "HasComments", "extends": "E"}
       ], "indexes": [
         {"class":"Post", "fields":["id:integer"], "type":"UNIQUE" }
       ]
    }
  }
}
```

### comments.json ETL file
```json
{
  "source": { "file": { "path": "/temp/datasets/comments.csv" } },
  "extractor": { "row": {} },
  "transformers": [
    { "csv": {} },
    { "vertex": { "class": "Comment" } },
    { "edge": { "class": "HasComments",
                "joinFieldName": "postId",
                "lookup": "Post.id",
                "direction": "in"
            }
        }
  ],
  "loader": {
    "orientdb": {
       "dbURL": "plocal:/temp/databases/blog",
       "dbType": "graph",
       "classes": [
         {"name": "Post", "extends": "V"},
         {"name": "Comment", "extends": "V"},
         {"name": "HasComments", "extends": "E"}
       ], "indexes": [
         {"class":"Post", "fields":["id:integer"], "type":"UNIQUE" }
       ]
    }
  }
}
```

## (3) Run the ETL processing
Now let the ETL to run by executing both in sequence. Open a shell under the OrientDB home directory, and execute the following steps:

```
$ cd bin
$ ./oetl.sh post.json
$ ./oetl.sh comment.json
```

Once both script finished the execution you'll have your Blog imported in OrientDB as a Graph!
