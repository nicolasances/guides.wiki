This guide will define how to create a complete new setup on a **new Google account** and a **new GCP VM**.

#### New Google Account & GCP activation
The first step is pretty easy: create a new Google account and activate GCP, then go to the [Google Developer Console](https://console.developers.google.com/) and activate the GCP account. Once that is done, log on the [Google Cloud Console](https://console.cloud.google.com/) and create a new Google Project. 

> Create a Google Account <br/>
> Activate GCP <br/>
> Create a new GCP Project <br/>

#### Configure GCP resources
Here you will create a new VM, get a static IP address, assign it to the VM, set the DNS record, create a Service Account for the microservices that are going to run on the VM, add it to a Service Accounts repo.

> Create a VM: CentOS 8 <br/>
> Create a static IP address and assign it to the VM <br/>
> Update the domain DNS record to point to that address <br/>
> Create a Service account and download the JSON file <br/>
> Save the JSON file to a Git repo (e.g. bitbucket) <br/>
> Start the VM and log in through SSH <br/>

Note that the **naming convention** for the JSON file of the Service Account is `toto-microservice-<env>.json`. For example `toto-microservice.dev.json`. 

Now you'll need to **authorize** the Service Account to use:
* PubSub
* Storage

Do do that:
> Make sure the PubSub API is activated on the newly created GCP account <br/>
> Go the the GCP project that holds the PubSub topics, go to IAM and add the newly created Service Account email and authorize it as a PubSub Admin
> 

##### Putting the service account on a Git repo
In case you don't have it: 
* Create a git repo named `toto-service-account-<env>` on your Git provider (e.g. [Bitbucket](https://bitbucket.org/))
* Upload the `toto-microservice-<env>.json` file to the created Git repo
You'll have to use that git repo when starting up Toto. 

## Setup toto on the VM
Here you will log in the VM and start the configuration of Toto. 

```
gcloud auth login
gcloud config set project [project-name] 
gcloud config set region europe-west1 
gcloud config set compute/zone europe-west1-b
gcloud compute ssh <vm name> 
```
Then start the configuration of Toto: 
```
sudo su 
yum install -y git 
git clone https://github.com/nicolasances/toto-environment-setup.git 
cd toto-environment-setup 
init.sh
```
When you're prompted for the **Service Account Git Repo** put the full URL of the Git Repo where the `toto-microservice-<env>.json` is stored.

Good! You're now free to run: 
```
curl -X POST  http://localhost:9999/setup -H 'Content-Type: application/json' -d '{"dataDumpCron": "0 */3 * * *"}'
```