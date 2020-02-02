Setting up MLFlow, backed by Google Storage and SQL services.

##### Table of Contents  
1. [Setting up a MySQL on Google SQL](#sql)
2. [MLFlow on a Google Compute instance](#vm)
3. [MLFlow on Docker](#docker)

An MLflow tracking server has two components for storage: a **backend store** and an **artifact store**.<br/>
As an **artifact store** we're going to use a Google Storage bucket. <br/>
As a **backend store** we're going to use a Google SQL MySQL

<a name="sql"></a>
## Setting up a MySQL on Google SQL
First, create a **new MySQL instance** on GCP. This is just the service instance, you'll create the database in a sec. 

Once the instance is created (it takes some minutes), you'll have to **create a user**, **enable ingress connections** by enabling IP addresses. 

In the tab `Connections`, make sure the *Public IP* setting is **activated**.<br/>
You need to **authorize a specific IP address to connect to the DB**. That is done by clicking the `Add network` button: just give it a name and write the IP address of the client that is going to connect: 
* If your connecting from a Google compute instance, put the **public** IP address of that VM
* In case of Docker??? 

Next, go to the `Users` tab and create a new user & password for MLFlow to connect to the DB. 

Finally in the `Databases` tab, create the database for MLFlow. 

<a name="vm"></a>
## MLFlow on a Google Compute instance
Installing MLFlow on a Google-hosted VM with CentOS 8. 

First install wget, download and install Anaconda: 
```
yum install -y wget
wget https://repo.anaconda.com/archive/Anaconda3-2019.10-Linux-x86_64.sh
sh Anaconda3-2019.10-Linux-x86_64.sh
```

To make sure that Anaconda is added to `PATH`, make sure to run this command: 
```
source ~/.bashrc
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
Then set the **env variable** that points to the credentials json file: 
```
export GOOGLE_APPLICATION_CREDENTIALS=/path-to-json-file
``` 

Then create a script to start MLFlow:
```
mlflow server --backend-store-uri mysql://<user>:<pswd>@<ip>:3306/<db name> --default-artifact-root gs://<bucket name>/<folder (optional)> --host 0.0.0.0
```
You can then start MLFlow server: 
```
sh start.sh
```

<a name="docker"></a>
## MLFlow on Docker
I'm using the `continuumio/miniconda3` distribution of miniconda. 

I created a Dockerfile like this: 
```
FROM continuumio/miniconda3

RUN mkdir /keys

RUN conda update -n base -c defaults conda

RUN conda install -y -c conda-forge mlflow
RUN conda install -y -c conda-forge google-cloud-storage
RUN conda install -y -c conda-forge mysqlclient

CMD mlflow server --backend-store-uri mysql://<user>:<pswd>@<ip>:3306/mlflowdb --default-artifact-root gs://<bucket>/<optional folder> --host 0.0.0.0
```
The `/keys` folder will contain the `GOOGLE_APPLICATION_CREDENTIAL` key (json file) downloaded from Google Storage and containing the credentials to access the storage account. 

There's no real need to setup a conda environment here, since I'm inside of a container. 

To run the container, I have to: 
* Mount the volume containing my google key file (json)
* Set the `GOOGLE_APPLICATION_CREDENTIAL` environment variable

```
docker run -d -p 5000:5000 -v /keys:/keys -e GOOGLE_APPLICATION_CREDENTIALS=/keys/toto-files-dev-b4a8f84bc2d6.json --name mlflow <image-name that I built>
```
Done!