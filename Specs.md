_**### What is the Spec?**_

The Spec is a file with the required parameters that the program will use to validate the output. 

----------------------------

_**### How specs works?**_

To have a valid output, the specs need to be like a python dictionary, as a .txt or .json file.
There are 5 parameters that you need to pass to create your file/output, and they will work as the dict keys and cannot be empty: id, size, fields, format, serializers.
Every single parameter has its own validators to work right, which are:

_**--id:**_
1. can be anything that you need inside the "";

_**--size:**_
1. cant be None;
2. its needs to be an int Type;
3. must be bigger than 0;

_**--fields:**_
1. cant be None;
2. its needs to be a list Type;
3. must be bigger than 0;

_**--format**_
1. cant be None;
2. must have a length bigger than 0;

_**--serializers**_
1. cant be None;
2. must have a length bigger than 0;

-----------------------------------------

You need to pass the "type" key inside the file to generate the correct output, as the next example for Amazon S3:

`def valid_s3_spec():`
    `return {`
        `"to": [{`
            `"type": "s3",`
            `"options": {`
                `"bucket": "bucket",`
                `"key": "key"`
            `}}`
        `]`
    `}`

or:

`def valid_s3_presigned_spec():`
    `return {"to": [{"type": "s3-url"}]}`

For .txt files, you can pass the full dict file(like .json), and select the output in the 'dict['format']', as next:

`def valid_spec():`
    `import json`

    `return json.dumps({`
        `"datasets": {`
            `"sample": {`
                `"size": 10,`
                `"fields": [`
                    `{`
                        `"name": "code",`
                        `"type": "integer:sequence",`
                        `"generator": {"start_at": 10}`
                    `},`
                    `{`
                        `"name": "date",`
                        `"type": "timestamp",`
                        `"generator": {`
                            `"start_at":`
                            `"1994-02-20T15:48:33-03:00",`
                            `"end_at": "2012-07-31T19:55:00-03:00"}`
                    `},`
                    `{`
                        `"name": "description",`
                        `"type": "string",`
                        `"generator": {"length": 15}`
                    `}`
                `],`
                `"format": {`
                    `"type": "csv",`
                    `"options": {`
                        `"header": False,`
                        `"sep": ","`
                    `}`
                `},`
                `"serializers": {`
                    `"to": [`
                        `{`
                            `"type": "file",`
                            `"uri": "/home/tadeu/dataset.csv"`
                        `},`
                        `{`
                            `"type": "file",`
                            `"uri": "/home/tadeu/Documents/anothe_dataset.csv"`
                        `}`
                    `]`
                `}`
            `}`
        `}`
    `})`

If you need to see more about the 'format' key, check the format section of this wiki.



