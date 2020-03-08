This guide will define how to create a complete new setup on a **new Google account** and a **new GCP VM**.

## New Google Account & GCP activation
The first step is pretty easy: create a new Google account and activate GCP. 

Go to the [Google Developer Console](https://console.developers.google.com/) and activate the GCP account. <br/>
Once that is done, log on the [Google Cloud Console](https://console.cloud.google.com/).

Create a new Google Project. 

## Configure GCP resources
#### Create a VM
Create a new CentOS 8 VM and login through SSH. <br/>
#### Create a static IP address
Once done, create a new **static IP address** and assign it to the newly created VM. <br/>
#### Update the DNS record
Go on your **DNS** and **update** the totodev record to point to this newly created IP address
#### Create a Service Account
Go on **IAM > Create a service account**<br/>
Call it `toto-ms-dev` (the name doesn't really matter)<br/>
Create a **JSON key** and download it. <br/>

**VERY IMPORTANT!**<br/>
**Rename** the JSON file to `toto-microservice-dev.json` . 

Upload the `toto-microservice-dev.json` to [Bitbucket](https://bitbucket.org/)<br/>
In case you don't have it, you'll have to create an account, create a repository called `toto-service-account-dev` and upload there the file.

## Setup toto on the VM
Open the console and connect to the VM: 

> gcloud auth login

This will trigger the login process. <br/>
After that you'll have to configure the project settings.

> gcloud config set project [project-name]

Then set the compute region: 

> gcloud config set region europe-west1
> gcloud config set compute/zone europe-west1-b

Then login the VM to start the toto setup

> gcloud compute ssh <vm name>

Then start the configuration of Toto: 

> sudo su
> yum install -y git
> git clone https://github.com/nicolasances/toto-environment-setup.git
> cd toto-environment-setup
> init.sh