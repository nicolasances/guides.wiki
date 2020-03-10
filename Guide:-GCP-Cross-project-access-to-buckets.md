This guide explains how to access GCP services of a project (A) with a Service Account created in another project (B), even belonging to different Google Accounts. 

This guide is based on the GCP documentation for cross-project access to resources: https://cloud.google.com/dataprep/docs/concepts/gcs-buckets

Let's consider that we have 2 Google Accounts: 
* Account 1 : pippo@gmail.com - Has a Storage bucket
* Account 2 : pluto@gmail.com - Has a VM that wants to access pippo's bucket

pippo@gmail.com:
* has a project *pippo-files*
* has activated Google Storage under that project
* has a bucket (in Google Storage) called **sticazzi**

pluto@gmail.com:
* has a project *pluto-vm*
* has a VM running under that project

We want pluto's VM to be able to access pippo's storage bucket.

The key steps are the following: <br/>
1. pluto@gmail.com: 
* create a Service Account for the VM: *plutodev@sbu-asd-255409.iam.gserviceaccount.com*
* download the Service Account's file: *sa.json*

2. pippo@gmail.com
* use `gsutil acl` command to authorize that Service Account on pippo's storage buckets
* use the IAM to authorize pluto's Service Account on Storage

## 1. Create the Service Account
In `pluto@gmail.com` Cloud Console, create a new Service Account and **store the json file**. 

The name of the Service Account is generated and let's assume it's **plutodev@sbu-asd-255409.iam.gserviceaccount.com**

## 2. Authorize the Service Account 
Open a terminal, login to *gcloud*, set the project to *pippo-files* and authorize pluto's Service Account to access: <br/>
Login 
```
gcloud auth login
```
This will open a browser window to login. <br/>
Login using `pippo@gmail.com`, since that's where the Storage buckets are. 

Now set the project
```
gcloud config set project pippo-files
```

Now give pluto's Service Account the permissions to access pippo's Storage Bucket
```
gsutil acl ch -u plutodev@sbu-asd-255409.iam.gserviceaccount.com:O gs://<bucket name>
``` 
Now you also need to authorize pluto's Service Account in pippo's IAM: 
> Add plutodev@sbu-asd-255409.iam.gserviceaccount.com as a Storage Admin on pippo's IAM

That's it, now pluto's Service Account *plutodev@sbu-asd-255409.iam.gserviceaccount.com* will have access to pippo's Storage Bucket! 

## Example of accessing the storage bucket (python)
This is a python example of how to access the storage bucket using the defined Service Account: 
```
from google.cloud import storage

client = storage.Client.from_service_account_json('/path-to-service-account-json/sa.json')

bucket = client.get_bucket('sticazzi')

blob = bucket.blob('asdasd/file-1')

blob.upload_from_filename('data.csv')
```