# Setting up MLFlow

Setting up MLFlow, backed by Google Storage and SQL services.

## MLFlow on a Google Compute instance
Installing MLFlow on a Google-hosted VM with CentOS 8. 

First install wget, download and install Anaconda: 
```
yum install -y wget
wget https://repo.anaconda.com/archive/Anaconda3-2019.10-Linux-x86_64.sh
sh Anaconda3-2019.10-Linux-x86_64.sh
```
Once Anaconda is setup, start creating a conda environment and then installing the key packages:
* MLFlow
* Google Cloud Storage - used to be able to connect to Google Storage buckets
* MySQL client - used to connect to a Google-hosted MySQL

```
conda create --name mlflowenv
conda activate mlflowenv
conda install -c conda-forge mlflow
conda install -c conda-forge google-cloud-storage
conda install -c conda-forge mysqlclient
```
Once that is done, get the json key from the Google Storage buckets and put it in a folder on the VM. That key will be used to connect to the buckets where MLFlow is going to store the artifacts.

Then create a script to start MLFlow:
```
mlflow server --backend-store-uri mysql://<user>:<pswd>@<ip>:<port>/<db name> --default-artifact-root gs://<bucket name>/<folder (optional)> --host 0.0.0.0
```
You can then start MLFlow server: 
```
sh start.sh
```
