
## Install cloud-sdk

**Via docker container**

I installed the cloud-sdk within a Docker container in order to avoid worrying about getting into PDH (Python Dependency Hell).

```
$ docker pull google/cloud-sdk
$ docker run -ti google/cloud-sdk /bin/bash
# gcloud auth login
Go to the following link in your browser:
... etc
```

**Standard method**

```
$ curl https://sdk.cloud.google.com | bash
```