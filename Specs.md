## _**What is the Spec?**_

_**The Specification**_ is a file with the required parameters that the program will use to validate the output. 

## _**How specs works?**_

To have a valid output, the specs need to be a `.json` file.
By default, there are _**6 parameters**_ that you need to pass to create your specification file, and they will work as the dict keys and cannot be empty: _**id, size, fields, format, serializers**_.

## _**Parameters**_
Every single parameter has its own validators to work right, which are:

_**id:**_ 
1. required
2. The id of the dataset

_**size:**_
1. required;
2. its needs to be an `int`;
3. must be bigger than `0`;

_**fields:**_
1. required;
2. needs to be a `list`;
3. at least one field is necessary;

_**format:**_
1. required;

_**serializers:**_
1. required;
2. at least one serializer is necessary;

_**locale:**_
1. required;
2. at least one locale is necessary;
3. must be a _**String**_ type. Ex.: "pt_BR"

## _**Outputs**_

You need to pass the `"type"` key inside the file to generate the correct output, as the next examples.

### _**For Amazon S3**_

For S3, you need to pass the options with 2 parameters: "bucket"(your bucket name) and "key"(your path/.filetype). With pre-signed Url, you can also pass the options, but if you don't, the terminal will ask for it.

_**Ex.1 with options in S3:**_
```
JSON
{
    "to": [{
        "type": "s3",
        "options": {
            "bucket": "bucket",
            "key": "key"
        }}
    ]
}
```
_**Ex.2 s3-url type without options:**_
```json
{
    "to": [
        {
            "type": "s3-url"
        }
    ]
}
```

## _**Example**_

Here there is an example of a full specification file, that you can use as a model.

```
{
    "datasets": {
        "sample": {
            "size": 10,
            "locale": "pt_BR",
            "fields": [
                {
                    "name": "code",
                    "type": "integer:sequence",
                    "generator": {
                        "start_at": 10
                    }
                },
                {
                    "name": "date",
                    "type": "timestamp",
                    "generator": {
                        "start_at": "1994-02-20T15:48:33-03:00",
                        "end_at": "2012-07-31T19:55:00-03:00"
                    }
                },
                {
                    "name": "description",
                    "type": "string",
                    "generator": {
                        "length": 15
                    }
                }
            ],
            "format": {
                "type": "json",
                  "options":{
                    
                    
                  }
                
            },
            "serializers": {
              "to": [
                 {
                    "type": "file",
                    "uri": "/home/user/dataset.json"
                  }
                ]
            }
        }
    }
}
```

#### Obs.: If you need more information about **fields**, **formats** and **serializers**, check the correspondent section on the wiki.




