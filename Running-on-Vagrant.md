## Install Kubernetes

See [instructions](http://kubernetes.io/v1.0/docs/getting-started-guides/vagrant.html)

## Run Couchbase

### Etcd

Start etcd

```
$ kubectl create -f services/app-etcd.yaml
$ kubectl create -f pods/app-etcd.yaml
```

Get etcd pod ip

```
$ kubectl describe pod app-etcd
```

and get the **IP** field.

Now, ssh into the minion via:

```
$ vagrant ssh minion-1
```

and then add the admin username/password you want to use for your Couchbase Server via curl:

```
[vagrant@kubernetes-minion-1 ~]$ curl -L http://<IP>:2379/v2/keys/couchbase.com/userpass -X PUT -d value="user:passw0rd"
```

using the IP found above.

### Couchbase

In progress .......

