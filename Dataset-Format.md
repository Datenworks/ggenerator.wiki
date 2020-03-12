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
            "type": "json",
              "options":{
                    
            } 
          },
```

**Configuration parameters:**
1. `type`: **Required**, recognising only text "JSON" as valid value.
2. `options`: **The options feature will be further implemented**

**Output example:**

```
[{"code":10,"date":1123332248000,"description":"hpsmwTImSIDluie"},{"code":11,"date":1077800110000,"description":"CroglhTyNNOdvgR"},{"code":12,"date":1232687920000,"description":"uYFNKPeynqiQDiH"},{"code":13,"date":801390033000,"description":"PUIZqOXBeuYMwsq"},{"code":14,"date":896000777000,"description":"nYfxKLdjxkqSJxK"},{"code":15,"date":1249918411000,"description":"XCSBrUCGVuUyPCf"},{"code":16,"date":1257991221000,"description":"BUItzCHaxVuKRER"},{"code":17,"date":1277260501000,"description":"fzoxfWIbHhbXmYW"},{"code":18,"date":1006532853000,"description":"qZYITtWmXlrakUC"},{"code":19,"date":1136988816000,"description":"cOcdbNdtycEUaQX"}]

```
