# GGenerator


## Whats is generator format?
**Generator format** is an required specification to define what is the file type you would like to build, CSV or Json. 
## Generator format CSV
List of values ​​separated by delimiter characters(by default `,`). Must be configured in the dataset specification.

**Generator format CSV** have two possibles options:
* Header
* sep 

Header can be true or false, if header be true in your CSV file, it will show the index and body. If header be false, he only show the body.

Sep is used to know how will you be separated the columns, with "/", ".", ";", will be separated according to your option.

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
1. `type`: **Required**, recognizing only text "csv" how valid value.
2. `options`: **Optional**, When being, know internal parameters below .
3. `header`: Show a presence/absence of head in your dataset.

   **Default value**: `false`
4. `sep`: indicates the character used for separation of values.

   **Default value**: `,`
 

**Example:**

```
fieldA,fieldB,fieldC,fieldD,fieldE
aaaa,bbbb,cccc,dddd,eeee 
```
## Generator format Json
**Generator format Json**: unordere list of objects containing tuples of dataset, in format [Json](https://en.wikipedia.org/wiki/JSON).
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
1. `type`: **Required**, recognizing only text "json-array" how valid value.
2. `options`: **Optional**, When being, know internal parameters below .
3. `pretty`: Indicate if outgoing JSON content must be formated in indentation mode.
   
   **Default value**: `false`
4. `minify`: Indicate if outgoing JSON content must be formated in compacted mode.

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
