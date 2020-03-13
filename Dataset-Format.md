# GGenerator


## Whats is format?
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
