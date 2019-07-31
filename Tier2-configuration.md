## Tier2 to use Isilon cluster
install 
`helm install --set nfs.server=10.249.248.253 --set nfs.path=/ifs --set storageClass.name=nfs --set nfs.mountOptions='{nolock,sec=sys,vers=4.0}' stable/nfs-client-provisioner`

choose your nfs server
First need to delete that particular pv and sc


you cluster is using server-provisioner
it should use client provisioner (e


## From Raul
to deploy Tier 2 in one of our PKS clusters you need to follow these steps:
### 1) As @anisha already described, install Tiller:
```
kubectl create serviceaccount --namespace kube-system tiller
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
helm init --service-account tiller
```
### 2) Then, install the NFS client Provisioner pointing to the IP of the right Isilon related to the cluster you are using:
```
helm install --set nfs.server=<ISILON_IP> --set nfs.path=/ifs --set storageClass.name=nfs --set nfs.mountOptions="{nolock,sec=sys,vers=4.0}" stable/nfs-client-provisioner
```
There is information about the clusters and the available Isilon endpoints in the internal Wiki. If you don't find it, please ask in #clusters-support to create volumes against the right Isilon, so we avoid performance problems in longevity runs.

### 3) The previous step creates a new storage class called nfs. Then, you only need to create a PVC with that storage class:

```
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: pravega-tier2
spec:
  storageClassName: "nfs"
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 500Gi
```

### 4) Pravega is instructed by default to use a volume called pravega-tier2 in the manifest.

## From Sachin
### Step 1 :
```
helm install --set nfs.server=10.249.248.253 --set nfs.path=/ifs --set storageClass.name=nfs --set nfs.mountOptions='{nolock,sec=sys,vers=4.0}' stable/nfs-client-provisioner
```
### Step 2 : Create PV
```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pravega-volume
spec:
  capacity:
    storage: 1T
  accessModes:
  - ReadWriteMany
  storageClassName: "nfs"
  nfs:
    path: /ifs
    server: 10.249.248.253
```
Then create pv
`kubectl create -f isilon_nfs_pv.yaml`

### Step 3: Create PVC
```
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: pravega-tier2
spec:
  storageClassName: "nfs"
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 50Gi
```
`kubectl create -f isilon_pvc.yaml`