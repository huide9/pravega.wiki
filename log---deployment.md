[deployment](#deployment)
  - [build pravega image](#build-pravega-image)
  - [zookeeper yaml file](#zookeeper-yaml-file)
  - [pravega deployment](#pravega-deployment) 
    - [pravega operator yaml file](#pravega-operator-yaml-file)
  - [step by step](#step-by-step)
    - [1. Installing tiller pod](#1-Installing-tiller-pod)
    - [2. Creating storage class](#2-Creating-storage-class)
    - [3. Creating tier2](#3-Creating-tier2)
    - [4. Create PVC](#4-Create-PVC)
    - [5. Deploy zookeeper-operator](#5-Deploy-zookeeper-operator)
    - [6. Deploy pravega-operator used 0.3.3-rc1](#6-Deploy-pravega-operator-used-0.3.3-rc1)
    - [7. Deploy pravega](#7-Deploy-pravega)
# deployment

## build pravega image
```
./gradlew buildPravegaImage
```

## zookeeper yaml file
```
apiVersion: "zookeeper.pravega.io/v1beta1"
kind: "ZookeeperCluster"
metadata:
  name: "pravega-zk"
spec:
  image:
    repository: "pravega/zookeeper"
    tag: "0.2.2"
    pullPolicy: Always
  size: 3
  pod:
    resources:
      requests:
        memory: "1Gi"
        cpu: "500m"
      limits:
        memory: "2Gi"
        cpu: "1000m"
  persistence:
    accessModes: [ "ReadWriteOnce" ]
    storageClassName: "standard"
    reclaimPolicy: Delete
    resources:
      requests:
        storage: 100Gi
```

## pravega deployment 

### pravega operator yaml file
```
apiVersion: "pravega.pravega.io/v1alpha1"
kind: "PravegaCluster"
metadata:
  name: "pravega"
spec:
  zookeeperUri: "pravega-zk-0.pravega-zk-headless.default.svc.cluster.local:2181,pravega-zk-1.pravega-zk-headless.default.svc.cluster.local:2181,pravega-zk-2.pravega-zk-headless.default.svc.cluster.local:2181"

  bookkeeper:
    image:
      repository: devops-repo.isus.emc.com:8116/nautilus/bookkeeper
      tag: 0.6.0-2321.0a97e37
      pullPolicy: Always

    replicas: 4
    resources:
      requests:
        memory: "2Gi"
        cpu: "1000m"
      limits:
        memory: "6Gi"
        cpu: "2000m"

    storage:
      ledgerVolumeClaimTemplate:
        accessModes: [ "ReadWriteOnce" ]
        storageClassName: "standard"
        resources:
          requests:
            storage: 200Gi

      journalVolumeClaimTemplate:
        accessModes: [ "ReadWriteOnce" ]
        storageClassName: "standard"
        resources:
          requests:
            storage: 200Gi

      indexVolumeClaimTemplate:
        accessModes: [ "ReadWriteOnce" ]
        storageClassName: "standard"
        resources:
          requests:
            storage: 30Gi

    autoRecovery: true
    options:
      useHostNameAsBookieID: "true"
      minorCompactionThreshold: "0.4"
      minorCompactionInterval: "1800"
      majorCompactionThreshold: "0.8"
      majorCompactionInterval: "43200"
      isForceGCAllowWhenNoSpace: "true"
      diskUsageThreshold: "0.90"
      diskUsageWarnThreshold: "0.85"
      diskUsageLwmThreshold: "0.85"

  pravega:
    controllerReplicas: 2
    controllerResources:
      requests:
        memory: "2Gi"
        cpu: "1000m"
      limits:
        memory: "3Gi"
        cpu: "2000m"

    segmentStoreReplicas: 3
    segmentStoreResources:
      requests:
        memory: "4Gi"
        cpu: "2000m"
      limits:
        memory: "8Gi"
        cpu: "4000m"

    cacheVolumeClaimTemplate:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: "standard"
      resources:
        requests:
          storage: 30Gi

    image:
      repository: devops-repo.isus.emc.com:8116/nautilus/pravega
      tag: 0.6.0-2321.0a97e37
      pullPolicy: Always

    options:
      bookkeeper.bkWriteQuorumSize: "3"
      bookkeeper.bkAckQuorumSize: "2"
      pravegaservice.cacheMaxSize: "3221225472"
      pravegaservice.cacheMaxTimeSeconds: "600"
      rocksdb.writeBufferSizeMB: "64"
      rocksdb.readCacheSizeMB: "8"
      writer.flushThresholdBytes: "67108864"
      writer.flushThresholdMillis: "2000"
      writer.maxFlushSizeBytes: "67108864"
      writer.minReadTimeoutMillis: "200"
      hdfs.blockSize: "67108864"
      pravegaservice.containerCount: "32"
      controller.containerCount: "32"
      pravegaservice.threadPoolSize: "30"
      controller.retention.bucketCount: "10"
      controller.service.asyncTaskPoolSize: "20"
      controller.retention.threadCount: "4"

    tier2:
      filesystem:
        persistentVolumeClaim:
          claimName: pravega-tier2
```

## step by step
### 1 Installing tiller pod
```
helm init
kubectl create serviceaccount --namespace kube-system tiller
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
kubectl patch deploy --namespace kube-system tiller-deploy -p '{"spec":{"template":{"spec":{"serviceAccount":"tiller"}}}}'

```
### 2. Creating storage class
```
kubectl create -f FILE.yaml

```
#### FILE.yaml 
```
kind: StorageClass
metadata:
  name: standard
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: kubernetes.io/vsphere-volume
parameters:
  datastore: vsanDatastore 
```
### 3. Creating tier2
```
helm install --name shaka-zulu --set nfs.server=10.249.249.131 --set nfs.path=/ifs/pravega-test/pks/ --set storageClass.name=nfs --set nfs.mountOptions="{nolock,sec=sys,vers=4.0}" .
```
### 4. Create PVC
```
kubectl create -f pvc.yaml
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
### 5. Deploy zookeeper-operator
### 6. Deploy pravega-operator used 0.3.3-rc1
### 7. Deploy pravega 


# mine:
0. tiller
1. storageClass
2. install nfs-client-provisioner & mount isilon cluster
```
huide@wkstn-hyin:/src/helm$ helm install --set nfs.server=10.249.249.133 --set nfs.path=/ifs/shipyard --set storageClass.name=nfs --set nfs.mountOptions='{nolock,sec=sys,vers=4.0}' charts/stable/nfs-client-provisioner
```
3. 
