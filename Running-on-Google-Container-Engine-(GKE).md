
## Install cloud-sdk

The `cloud-sdk` toolkit is required to interact with GKE.

**Install via standard method**

```
$ curl https://sdk.cloud.google.com | bash
```

**Via docker container**

You can also run this under a Docker container if that works better for you:

```
$ docker pull google/cloud-sdk
$ docker run -ti google/cloud-sdk /bin/bash
# gcloud auth login
Go to the following link in your browser:
... etc
```

## Setup cloud-sdk

Now enable the beta components:

```
$ gcloud components update beta
```

And set the zone:

```
$ gcloud config set compute/zone us-central1-b
```

## Install Kubectl

```
$ gcloud components update kubectl
```

## Create a new GCE project

Go to the [New Project](https://console.developers.google.com/project) page on Google Compute Engine and create a new project called `couchbase-container`.

```
$ gcloud config set project couchbase-container
```

Verify this worked by trying to list the instances (should be empty)

```
$ gcloud compute instances list
NAME ZONE MACHINE_TYPE INTERNAL_IP EXTERNAL_IP STATUS
```

## Create a container cluster

```
$ gcloud alpha container clusters create couchbase-server \
    --num-nodes 2 \
    --machine-type g1-small
```
*Don't use* `--machine-type f1-micro` *as it isn't powerful enough to complete the bootstrap process*

Set it as your default cluster:

```
$ gcloud config set container/cluster couchbase-server
```

## Pass credentials to kubectl (optional)

If your cluster was not created with the gcloud alpha container command (i.e. you created it through the Developers Console), or you created it with gcloud from a different machine, you'll need to run an additional command to make your credentials available to kubectl. Your default zone and cluster must be already set or should be passed as flags to the command.

```
$ gcloud alpha container get-credentials
    [--zone ZONE] [--cluster CLUSTER_NAME]
```

You only need to run this once per cluster per machine (e.g. if you created your cluster from your laptop, you'll need to run get-credentials on your desktop before you're able to access the cluster from that machine.)
  
## Follow steps in README

The README contains the generic steps common to all Kubernetes installations.  Please follow those and come back here.

## Connect to Couchbase Server Admin UI

At this point, you should find the public IP of your the couchbase admin service from the `kubectl describe service couchbase-admin-service` command and looking for the `LoadBalancer Ingress` value.

Now visit `public-ip:8091` in your browser, and you should see:

![Couchbase Login Screen](http://tleyden-misc.s3.amazonaws.com/blog_images/couchbase_cluster_login.png)

Login with the credentials used above in place of `user:passw0rd`



