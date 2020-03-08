This guide will define how to create a complete new setup on a **new Google account** and a **new GCP VM**.

## New Google Account & GCP activation
The first step is pretty easy: create a new Google account and activate GCP. 

Go to the [Google Developer Console](https://console.developers.google.com/) and activate the GCP account. <br/>
Once that is done, log on the [Google Cloud Console](https://console.cloud.google.com/).

Create a new Google Project. 

## Configure GCP resources
Create a new CentOS 8 VM and login through SSH. <br/>
Once done, create a new **static IP address** and assign it to the newly created VM. <br/>
Go on your **DNS** and **update** the totodev record to point to this newly created IP address