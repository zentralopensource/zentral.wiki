# Zentral - Google Cloud Services

The Google Cloud based setup is quick way to start Zentral.

## Intro

This document will help you to start [Zentral](https://github.com/zentralopensource) on **Google Cloud**. 

For the setup, we use the `gcloud` command line tool. This tool is installed as part of the the Google Cloud SDK. The Google Cloud SDK is available [here](https://cloud.google.com/sdk/).

*Note: We also provide a guide for Amazon AWS, please look [here](AWS-deployment).*

## Overview

This is a guide to run a fully functional [Zentral](https://github.com/zentralopensource/zentral) on Google Cloud. 
We will show you how to create a instance of Zentral based on our publicly available **Zentral all in one** pre-build image. 

1. It's useful to have the Google Cloud documentation at hand, please start to look into the [Quickstarts](https://cloud.google.com/sdk/docs/quickstarts) and learn about the `gcloud` CLI [Reference](https://cloud.google.com/sdk/gcloud/reference/).

2. Read the requirements - you need to setup a Project, enable the Google Compute Engine API in the Google Cloud Web Console, use the `gcloud` CLI tool installed with the Google Cloud SDK. 

4. The `gcloud` commands may vary a little, depending your Google Cloud account setup.

*Note: Please keep in mind this tutorial is only a starting point. A full documentation of all the possible deployment options in Google Cloud is out of scope.*

## Requirements

This is what you need to be able to use this guide:

- an active Google Cloud account (start here: <https://cloud.google.com>). Google Cloud provides a 60 days demo, with some credits included.
- the Google Cloud SDK, with the `gcloud` tool available in the terminal (start here: <https://cloud.google.com/sdk/>) 
- an active Google Cloud project (will be called 'zentral-demo' in this guide), created in the Google Cloud console (start here: <https://console.developers.google.com/project>)
- the **Google Compute Engine API** must be enabled for your project (<https://console.developers.google.com/apis/api/compute_component/>)
- You need to be able to update your DNS records, to automatically get a valid TLS certificate via Let's Encrypt. If that is not the case, there is the possibility to get a self signed certificate.

## Google Cloud / gcloud setup

In this guide, we use the `gcloud` command. This is only really mandatory for the image import (or use) in your project. The rest could be also done with the Google Cloud console.

### gcloud - command line tool in Terminal


**Project Init**
1. Start your setup with `gcloud init` 
2. You need to log into your Google user account:


```bash
# On very first run you'll see this
To continue, you must log in. Would you like to log in (Y/n)? Y

# On sequential run, you may see other options here
Welcome! This command will take you through the configuration of gcloud.
Settings from your current configuration [zentral-demo] are:
...
Pick configuration to use:
 [1] Re-initialize this configuration [zentral-demo] with new settings 
 [2] Create a new configuration
Please enter your numeric choice:
```

**Copy the image to your Project**

1. Start to copy the public image to your Account/Project, use the following command

```
gcloud compute images create zentral-all-in-one \
       --source-image zentral-all-in-one \
       --source-image-project zentral-open-source
```

2. The copy process may take a few minutes (average 3-5min)

**Setup Firewall rules**

1. Open HTTP/HTTPS ports in Firewall, use the following command

    ```
gcloud compute firewall-rules create default-http-https \
       --description "Incoming http and https allowed." \
       --allow tcp:80,tcp:443
```

2. Verify open ports in Firewall, use the following command

    ```
gcloud compute firewall-rules list`

**Start your Instance**

1. Start the instance, make sure you provide names matching your project

    ```
gcloud compute instances create zentral-demo \
       --image-project=YOUR_PROJECT_NAME \
       --image=zentral-all-in-one
```

2. You will likely have to pick a zone. For ease of use, pick your google cloud project default one.

3. The creation and boot process may take a few minutes (average 2-3min).

4. Note the external IP address for your instance, you'll need this for DNS/FQDN setup.

**Connect to your instance**

SSH login to your instance, use the following command

```
gcloud compute ssh zentral-demo
```   

**Setup Let's Encrypt TLS certs for your instance**

1. Make sure you've set IP address in your public DNS, create an *A record* to create a FQDN like *zentral.example.com* 

2. Run the  `setup.py` script, provide FQDN for the server, username and email for the login.
 
    ```
sudo /home/zentral/app/utils/setup.py \
     zentral.example.com \
     username \
     email@example.com
```

3. The `setup.py` script will get a TLS certificate from Let's Encrypt, and provide a link at the end to set the password for the superuser.

4. Tips to troubleshoot, just in case things have gone wrong somewhere: 
  - Check ports 80/443 opened inbound in your AWS Security Group 
  - You can resolve the FQDN / external IP
  - Check you provide the right FQDN as parameter for `setup.py`, crated a superuser and have used `sudo` privileges
  - In case you ran the command multiple times with different parameters for FQDN, check for conflicting Nginx conf files in `/etc/nginx/conf.d/`


**Open Zentral in your Browser**

1. Open the password reset link that is displayed at the end of the `setup.py` run.

2. Pick a password. Confirm it.

3. Log in, with the username used as argument of the `setup.py` command, and the newly picked password.

4. Congratulations! You should see the Zentral web interface now

### gcloud session examples

As a additional reference, here's a sequence of commands in Terminal with feedback 


```bash
# list one or more accounts (we show two in the example below)
gcloud auth list                                                               
Credentialed Accounts:
 - your_name@gmail.com ACTIVE
 - name@example.org 
To set the active account, run:
    $ gcloud config set account `ACCOUNT`

# list all projects
gcloud projects list                                                           
PROJECT_ID           NAME          PROJECT_NUMBER
zentral-demo-170801  zentral-demo  82716293816  

# list all configurations
gcloud config configurations list                                                                         
NAME                 IS_ACTIVE  ACCOUNT                 PROJECT  
zentral-demo  		 True       your_name@gmail.com

# example with multiple configurations 
gcloud config configurations list                                                                         
NAME                 IS_ACTIVE  ACCOUNT                 PROJECT              
zentral-demo         True       your_name@gmail.com  zentral-demo-170801
zentral-old-demo     False      your_name@gmail.com


# create a new configuration
gcloud init                                                                    
Welcome! This command will take you through the configuration of gcloud.

Settings from your current configuration [zentral-old-demo] are:
Your active configuration is: [zentral-old-demo]

[core]
account = your_name@gmail.com
disable_usage_reporting = True

Pick configuration to use:
 [1] Re-initialize this configuration [zentral-gcloud-demo] with new settings 
 [2] Create a new configuration
Please enter your numeric choice: 2
Enter configuration name. Names start with a lower case letter and 
contain only lower case letters a-z, digits 0-9, and hyphens '-':  zentral-demo

# link the active configuration with account
Your current configuration has been set to: [zentral-demo]

You can skip diagnostics next time by using the following flag:
  gcloud init --skip-diagnostics

Network diagnostic detects and fixes local network connection issues.
Checking network connection...done.                                                                                     
Reachability Check passed.
Network diagnostic (1/1 checks) passed.

Choose the account you would like use to perform operations for this 
configuration:
 [1] your_name@gmail.com
 [2] name@example.org
 [3] Log in with a new account
Please enter your numeric choice:  1

You are logged in as: [your_name@gmail.com].
Your current project has been set to: [zentral-demo-170801].

# create and copy public zentral-all-in-one image to your project
gcloud compute images create zentral-all-in-one  --source-uri gs://zentralopensource/zentral-all-in-one.tar.gz

Created [https://www.googleapis.com/compute/v1/projects/zentral-demo-170801/global/images/zentral-all-in-one].
NAME                PROJECT              FAMILY  DEPRECATED  STATUS
zentral-all-in-one  zentral-demo-170801                      READY
>>> elapsed time 3m35s                                                                                     
# check the firewalls list - you MUST add additional ports to the defaults
gcloud compute firewall-rules list                                                                        
NAME                    NETWORK  SRC_RANGES    RULES                         SRC_TAGS  TARGET_TAGS
default-allow-icmp      default  0.0.0.0/0     icmp
default-allow-internal  default  10.128.0.0/9  tcp:0-65535,udp:0-65535,icmp
default-allow-rdp       default  0.0.0.0/0     tcp:3389
default-allow-ssh       default  0.0.0.0/0     tcp:22             

# add ports 80, 443 to the firewall rules
gcloud compute firewall-rules create default-http-https  --description "Incoming http and https allowed." --allow tcp:80,tcp:443

Created [https://www.googleapis.com/compute/v1/projects/zentral-demo-170801/global/firewalls/default-http-https].
NAME                NETWORK  SRC_RANGES  RULES           SRC_TAGS  TARGET_TAGS
default-http-https  default  0.0.0.0/0   tcp:80,tcp:443
>>> elapsed time 13s    

# list instances (to avoid billing for leftover services)
gcloud compute instances list                                                  
Listed 0 items.

# create a running instance of zentral with zentral-all-in-one image
gcloud compute instances create zentral-demo --image-project=zentral-demo --image=zentral-all-in-one
For the following instance:
 - [zentral-demo]
choose a zone:
 [1] asia-east1-a
 [2] asia-east1-b
 [3] asia-east1-c
 [4] asia-northeast1-a
 [5] asia-northeast1-b
 [6] asia-northeast1-c
 [7] europe-west1-b
 [8] europe-west1-c
 [9] europe-west1-d
 [10] us-central1-a
 [11] us-central1-b
 [12] us-central1-c
 [13] us-central1-f
 [14] us-east1-b
 [15] us-east1-c
 [16] us-east1-d
 [17] us-west1-a
 [18] us-west1-b
Please enter your numeric choice:  8

Created [https://www.googleapis.com/compute/v1/projects/zentral-demo/zones/europe-west1-c/instances/zentral-demo].
NAME          ZONE            MACHINE_TYPE   PREEMPTIBLE  INTERNAL_IP  EXTERNAL_IP     STATUS
zentral-demo  europe-west1-c  n1-standard-2               10.132.0.2   104.199.xx.xxx  RUNNING

# connect via ssh to the image
gcloud compute ssh ubuntu@zentral-demo                                         
For the following instance:
 - [zentral-demo]
choose a zone:
 [1] asia-east1-a
 [2] asia-east1-b
 [3] asia-east1-c
 [4] asia-northeast1-a
 [5] asia-northeast1-b
 [6] asia-northeast1-c
 [7] europe-west1-b
 [8] europe-west1-c
 [9] europe-west1-d
 [10] us-central1-a
 [11] us-central1-b
 [12] us-central1-c
 [13] us-central1-f
 [14] us-east1-b
 [15] us-east1-c
 [16] us-east1-d
 [17] us-west1-a
 [18] us-west1-b
Please enter your numeric choice:  8

Updating project ssh metadata...|Updated [https://www.googleapis.com/compute/v1/projects/zentral-demo-170801].          
Updating project ssh metadata...done.                                                                                   
Warning: Permanently added 'compute.235295947160261467' (ECDSA) to the list of known hosts.
```

Once logged in, you can use a [command line tool to setup your instance](ZAIO-setup). Because this last step is the same for a AWS deployment, we have kept it on a separate wiki page.
