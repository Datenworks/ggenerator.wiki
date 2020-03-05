_**Welcome to the ggenerator wiki!**_

# How specs works
To have a valid output, the specs needs to be like a python dictionary, as a .txt or .json file.
There are 5 parameters that you need to pass to create your file/output, and they cannot be empty: id, size, fields, format, serializers.
Every single parameter has their own validators to work right, which are:
--id:
1. can be anything that you need inside the "";

You need to pass the "type" key inside the file to generate the correct output, like the next example for Amazon S3:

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

For .txt files, you can pass the full dict file(like .json), as next:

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



