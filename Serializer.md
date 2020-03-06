_**# How the Serializer works**_

Serializers allow complex data to be converted to native Python datatypes that can be easily rendered into JSON, or other content types.
The rendered data can be sent to a cloud environment like Google Cloud, Amazon AWS, through GCS or S3, or write the file to your home/Desktop.
In the dict['type'] you need to pass where you want to render the output, as the next 4 examples:

`def test_valid_to_gcs(self):`
        `format_sample = {`
            `"to": [{`
                `"type": "gcs",`
                `"options": {`
                    `"bucket": "abcde",`
                    `"key": "path/to/file"`
                    `}`
                `}`
            `]`
        `}`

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

`def valid_s3_presigned_spec():`
    `return {"to": [{"type": "s3-url"}]}`

`def test_valid_to_s3_url(self):`
        `format_sample = {`
            `"to": [{`
                `"type": "s3-url",`
                `"uri": "https://path/to/file.csv"`
            `}`
            `]`
        `}`

