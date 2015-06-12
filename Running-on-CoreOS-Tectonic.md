To make etcd work it was just a matter of appending the protocol to the "etcd-servers" list (e.g. http://<service address>:<port>

As far as the "tectonic" config, it's really just the kubernetes config.  That being said here are the definitions are attached and here is the workflow:

```
kubectl create -f etcd2.service.json
kubectl create -f couchbase.service.json
kubectl create -f sync-gateway.service.json

# Grab etcd address
kubectl get service etcd2

# replace etcd address in rc definitions (ADVERTISE URL in etcd and etcd-server in couchbase)

# deploy replication controllers
kubectl create -f etcd2.rc.json

#create the correct etcd key from one of the workers
etcdctl  -C 10.2.203.124:2379 set /couchbase.com/userpass "Administrator:password"

# deploy the couchbase service
kubectl create -f couchbase.rc.json

# deploy the sync gateway
kubectl create -f sync-gateway.rc.json
```

## Minimal sidekick

Finally, the Dockerfile was as follows for the "minimal" sidekick:
#after compiling the binary via go build

```
FROM: quay.io/brianredbeard/corebox
ADD couchbase-sync /bin/
CMD ["/bin/couchbase-sync"]
```