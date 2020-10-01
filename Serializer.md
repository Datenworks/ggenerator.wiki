# GGenerator


## Whats is serializer?
**Serializer** is a required specification to designate you want to write fake data

## How to use it?
It's simple to use, basically you need to choose a type:

Types:

`s3-url | s3 | gcs | file | gcs-url | azure-bs | sql`

## Local file:
Local files datasets must be configured as below:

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
1. `type`: **Required**, recognising only "file" as a valid value.
2. `uri`: **Required**, The path where the file will be created.


## AWS S3:
Data storage object store type in the Amazon Web Services cloud. Supports two upload modes of dataset content.
   
`Credentials`: Get access by AWS IAM [credentials](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/configuration.html#configuring-credentials)
 previously 
installed in the execution environment.

`Signed URL`: Web address previously provided to upload dataset. Don't need previously AWS credentials(`access_key | secret_access_key`)

**Example s3**

```
"serializers": {
  "to": [
    {
      "type": "s3",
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
2. `options`: **Conditional**, Its required when type parameter is equal "s3". Recognising the parameters below:
    - `bucket`: Bucket S3 name to receive dataset file.
    - `key`: Complete path to file upload inside the bucket informed.

**Example s3-url**

```
"serializers": {
  "to": [
    {
      "type": "s3-url",
      "options": {
      	"path": "/path/to/aws-url.json"
      }
    }
  ]
}
```
 
**Configuration parameters:**
1. `type`: **Required**, recognising only text "s3" or "s3-url" as valid values.
    - `s3-url`: Upload mode based on URL previously provided.
2. `options`: **Conditional**, Its required when type parameter is equal "s3-url". Recognising the parameters below:
    - `path`: Pre-signed URL to upload a object in S3

**Example s3-url by prompt**

```
"serializers": {
  "to": [
    {
      "type": "s3-url"
    }
  ]
}
```
1.If `options` is not specified you need to write a S3 URL in prompt. 

**Output**

```
$ ggenerator generate --spec /home/user/example-ds.json
Type "example-ds" S3 upload URL:
```

## Google Cloud Storage (GCS): 
Object store service in the Google Cloud Platform. Supports two upload modes of dataset content.

`Service account`: Get access by [GCP IAM service account](https://cloud.google.com/iam/docs/service-accounts)
previously 
installed in the execution environment.

`Signed URL`:  Web address previously provided to upload dataset. Don't need previously GCP IAM service account.

**Example gcs**
```
"serializers": {
  "to": [
    {
      "type": gcs",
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
    - `gcs`: Upload mode based on GCP IAM credentials.
2. `options`: **Conditional**, Its required when type parameter is equal "gcs". Recognising the parameters below:
    - `bucket`: Bucket GCS name to receive dataset file.
    - `key`: Complete path to file upload inside the bucket informed.

**Example gcs-url**
```
"serializers": {
  "to": [
    {
      "type": "gcs-url",
      "uri": "Signed URL GCS"
    }
  ]
}
```

**Configuration parameters:**
1. `type`: **Required**, recognising only text "gcs" or "gcs-url" as valid values.
    - `gcs-url`: Upload mode based on URL previously provided.
2. `options`: **Conditional**, Its required when type parameter is equal "gcs-url". Recognising the parameters below:
    - `uri`: Signed URL to upload a object in GCS bucket.

**Example gcs-url by prompt**

```
"serializers": {
  "to": [
    {
      "type": "gcs-url"
    }
  ]
}
```

1. If `uri` is not specified you need to write in prompt.

**Output**
```
$ ggenerator generate --spec /home/user/example-ds.json
Type "example-ds" GCS upload URL:
```

## Microsoft Azure Blob Storage: 
Object store service in the Microsoft Azure. Supports two upload modes of dataset content.

**Example azure-bs**
```
"serializers": {
    "to": [
        {
            "type": "azure-bs",
            "options": {
                "container": "ggenerator-samples",
                "blob": "path/to/file"
            }
        }
    ]
}
```

**Configuration parameters:**
1. `type`: **Required**, recognising only text "azure-bs" as valid value.
2. `options`: **Required**, recognising the parameters below:
    - `container`: Valid Blog Storage container name for storing objects
    - `blob`: Full name of the file / object for the dataset to be loaded

**ATTENTION**: To interact with Azure Blob Storage, please refer to [Azure SDK for Python - Blobs management](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-python#copy-your-credentials-from-the-azure-portal). You must export a valid connection string to authorize GGenerator to write on a blob container.