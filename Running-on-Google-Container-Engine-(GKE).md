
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

Now enable the alpha components:

```
$ gcloud components update alpha
```

And set the zone:

```
$ gcloud config set compute/zone us-central1-b
```

