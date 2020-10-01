# GGenerator


## Whats is a formatter?
**Dataset format** is a required specification to define what file type you would like to build. Right now we only have two types: CSV and Json. 

## CSV Format
List of values ​​separated by a delimiter character(by default `,`). Must be configured in the dataset specification.

**CSV** have two possibles options:
* header
* sep 

The header can be true or false, if the header is true in your CSV file, it will show the index and body. If the header is false, it only shows the body.

sep is used to know how you will separate the columns, examples: "/", ".", ";". It will be separated according to your option.

By default the format is:
```
"format": {
        "type": "csv",
        "options": {
          "header": false,
          "sep": ",",
          "index": true
}
```
**Configuration parameters:**
1. `type`: **Required**, recognising only text "csv" as valid value.
2. `options`: **Optional**, here you can set other parameters for the file.
     - `header`: Show the presence/absence of header in your CSV file.

       **Default value**: `true`
     - `sep`: indicates the character used for separation of values.

       **Default value**: `,`
     - `index`: indicates if you want index or not in dataset.

       **Default value**: `false`
 

**Example:**

```
fieldA,fieldB,fieldC,fieldD,fieldE
aaaa,bbbb,cccc,dddd,eeee 
```

## JSON Format
**JSON**: unordered list of objects containing tuples of dataset, in format [Json](https://en.wikipedia.org/wiki/JSON). In our case, the JSON format will bring a list with an ordered by key dict inside.
The configuration in the dataset specification must be the same as below.
```
"format": {
  "type": "json-array",
  "options":{
    "indent": "pretty | minify"
  }
}
```

**Configuration parameters:**
1. `type`: **Required**, recognizing only text "json-array" as valid value.
2. `options`: When present, recognizes the parameters below.
     - `indent`: Indicates whether the output JSON content should be formatted in indentation or compact mode.
       - `pretty`: Outgoing JSON content will be formatted in indentation mode.
       - `minify`: Outgoing JSON content will be formatted in compact mode.

        **Default Value**: `minify`

**Output example:**

```
#pretty print
[
  {
    "a": 1
  },
  {
    "a": 2
  },
  {
    "a": 3
  }
]

#minify (compressed)
[{"a":1},{"a":2},{"a":3}]

```

## SQL Format
SQL formatter is designed to produce SQL ANSI file-based scripts that you can exchange or apply to external SQL-compatible databases. Given a dataset, you can configure how GGenerator writes such script as a text file.

SQL formatter can be configured as follows:

```
"format": {
  "type": "sql",
  "options": {
    "table_name": "<TABLE_NAME>",
    "mode": "truncate | replace | append",
    "index": true | false,
    "index_label": "<INDEX_COLUMN_NAME>",
    "batch_size": num_of_rows,
    "schema": {
        "field_name1": {"sqltype": "INTEGER NOT NULL", "quoted": false},
        "field_name2": {"sqltype": "VARCHAR(50)", "quoted": false},
        "field_name3": {"sqltype": "double precision", "quoted": true}
      }
  }
}
```

**Configuration parameters:**
1. `type`: **Required**, recognizing only text "sql" as valid value.
2. `options`: When present, recognizes the parameters below.
     - `table_name`: SQL table name to receive data from the generated dataset
     - `mode`: SQL command generator supporting three distinct modes: 
       - `truncate`: a TRUNCATE TABLE operation is performed before the table is loaded
       - `replace`: DROP TABLE and CREATE TABLE operations are performed before the table is loaded
       - `append`: Simply appends new data (INSERT INTO) to the SQL table

        **Default Value**: `append`

     - `index`: Boolean variable to indicate whether the index of the generated dataset will be exported as a column of the target table
        
        **Optional**
        **Default value**: false

     - `index_label`: Column name in the destination table to receive the index from the dataset, if the index option is true

        **This property must be specified if `index` option is true**

     - `batch_size`: Number of lines per SQL INSERT command to be generated

        **Optional**
        **Default value**: 50

     - `schema`: Specifies properties for each field in the dataset schema to be generated in SQL. When present, recognizes the parameters below.
        - `sqltype`: Indicates the portion of the CREATE TABLE command that will be generated right after the column name, allowing the user to control how a table (column type) will be generated in the database.
       
          **Mandatory value if mode property is equal to “replace“**

        - `quoted`: Indicates whether the value of the respective column in the SQL INSERT command must be quoted, indicating value as literal (text)

          **Optional**
          **Default value**: false

If the mode property is EQUAL to `replace`, it is mandatory to inform` sqltype` for all fields contained in the dataset. If the mode property is DIFFERENT from `replace`, it is optional to inform schema and fields of the dataset to control the quoted option.