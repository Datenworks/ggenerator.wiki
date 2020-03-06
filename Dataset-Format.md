# GGenerator


## Whats is format?
**Dataset format** is a required specification to define what file type you would like to build. Right now we onlyhave two types: CSV and Json. 

## CSV Format
List of values ​​separated by a delimiter character(by default `,`). Must be configured in the dataset specification.

**CSV** have two possibles options:
* header
* sep 

Header can be true or false, if header be true in your CSV file, it will show the index and body. If header be false, it only shows the body.

sep is used to know how you will separate the columns, examples: "/", ".", ";". It will be separated according to your option.

By default the format is:
```
"format": {
        "type": "csv",
        "options": {
          "header": false,
          "sep": ","
}
```
**Configuration parameters:**
1. `type`: **Required**, recognising only text "csv" as valid value.
2. `options`: **Optional**, here you can set other parameters for the file.
     - `header`: Show the presence/absence of header in your csv file.

       **Default value**: `false`
     - `sep`: indicates the character used for separation of values.

       **Default value**: `,`
 

**Example:**

```
fieldA,fieldB,fieldC,fieldD,fieldE
aaaa,bbbb,cccc,dddd,eeee 
```

## JSON Format
**JSON**: unordered list of objects containing tuples of dataset, in format [Json](https://en.wikipedia.org/wiki/JSON).
Must be configured in the dataset specification same as below.
```
"format": {
  "type": "json-array",
  "options":{
    "pretty": true,
    "minify": false
  }
}
```

**Configuration parameters:**
1. `type`: **Required**, recognising only text "json-array" as valid value.
2. `options`: **Optional**, here you can set other parameters for the file.
     - `pretty`: Indicate if outgoing JSON content must be formatted in indentation mode.
   
       **Default value**: `false`
     - `minify`: Indicate if outgoing JSON content must be formatted in compacted mode.

       **Default value**: `true`

**Example:**

```#pretty print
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
