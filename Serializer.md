# GGenerator


## Whats is serializer?
**Serializer** is an required specification to designate the path where you want to write AWS S3, GCS or a Local file.

## How to use it?
It's simple to use, basically you need to choose a type:

Types:

`| s3-url | s3 | gcs | file | gcs-url`

**Local file**: Datasets must be save in local file system. Must be configured in the dataset specification, as below:

**Example**

```
"serializers": {
  "to": [
    {
      "type": "file",
      "uri": "/home/user/dataset.csv"
    }
  ]
}
```

**Configuration parameters:**
1. `type`: **Required**, recognising only text "csv" as valid value.
2. `uri`: **Required**, Show the path where the file will be created.

**AWS S3**: Data storage object store type in the Amazon Web Services cloud. Supports two upload modes of dataset content.
   
`Credentials`: Get access by AWS IAM [credentials](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/configuration.html#configuring-credentials)
 previously 
installed in the execution environment.

`Signed URL`: Web address previously provided to upload dataset. Don't need previously AWS credentials(`access_key | secret_access_key`)

**Example**

```
"serializers": {
  "to": [
    {
      "type": "s3 | s3-url",
      "options": {
      	"bucket": "bucket_name",
      	"key": "/path/to/file.json"
      }
    }
  ]
}
```
 
**Configuration parameters:**
1. `type`: **Required**, recognising only text "s3" or "s3-url" as valid values.
    - `s3`: Upload mode based on AWS IAM credentials.
    - `s3-url`: Upload mode based on URL previously provided.
2. `options`: **Conditional**, Its required when type parameter is equal "s3". Recognizing the parameters below:
    - `bucket`: Bucket S3 name to receive dataset file.
    - `key`: Complete path to file upload inside the bucket informed.

**Google Cloud Storage (GCS)**: Data storage object store type in the Google Cloud Platform. Supports two upload modes of dataset content.

`Service account`: Get access by [GCP IAM service account](https://cloud.google.com/iam/docs/service-accounts)
previously 
installed in the execution environment.

`Signed URL`:  Web address previously provided to upload dataset. Don't need previously GCP IAM service account.

**Example**
```
"serializers": {
  "to": [
    {
      "type": "gcs | gcs-url",
      "options": {
      	"bucket": "bucket_name",
      	"key": "/path/to/file.json"
      }
    }
  ]
}
```

**Configuration parameters:**
1. `type`: **Required**, recognising only text "gcs" or "gcs-url" as valid values.
    - `s3`: Upload mode based on GCP IAM credentials.
    - `s3-url`: Upload mode based on URL previously provided.
2. `options`: **Conditional**, Its required when type parameter is equal "gcs". Recognizing the parameters below:
    - `bucket`: Bucket GCS name to receive dataset file.
    - `key`: Complete path to file upload inside the bucket informed.