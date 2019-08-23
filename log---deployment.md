[deployment](#deployment)
  - [build pravega image](#build-pravega-image)
  - [step by step](#step-by-step)
    - [1. Installing tiller pod](#1-Installing-tiller-pod)
    - [2. Creating storage class](#2-Creating-storage-class)
    - [3. Creating tier2](#3-Creating-tier2)
    - [4. Create PVC](#4-Create-PVC)
    - [5. Deploy zookeeper-operator](#5-Deploy-zookeeper-operator)
    - [6. Deploy pravega-operator used 0.3.3-rc1](#6-Deploy-pravega-operator-used-0.3.3-rc1)
    - [7. Deploy pravega](#7-Deploy-pravega)

[mine](#mine)
  - [deployment](#deployment)
    - [0. tiller](#0-tiller)
    - [1. storageClass & PVC](#1-storageClass-and-PVC)
    - [2. nfs-client-provisioner & isilon cluster](#2-nfs-client-provisioner-and-isilon-cluster)
    - [3. zookeeper](#zookeeper)
    - [4. pravega](#4-pravega)
      - [operator](#operator)
  - [longevity execution](#longevity)
    - [execution](#execution)
    - [monitoring](#monitoring)

# deployment

## build pravega image
```
./gradlew buildPravegaImage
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
### 6. Deploy pravega-operator used 0.3.3-rc1
### 7. Deploy pravega 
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


# mine

## deployment:

### 0. tiller
```
kubectl create serviceaccount --namespace kube-system tiller
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
kubectl patch deploy --namespace kube-system tiller-deploy -p '{"spec":{"template":{"spec":{"serviceAccount":"tiller"}}}}'
helm init --service-account tiller
```
### 1. storageClass and PVC
#### SC
```
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: standard
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: kubernetes.io/vsphere-volume
parameters:
  datastore: vsanDatastore 
```
#### pvc:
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
      storage: 900Gi

```
### 2. nfs-client-provisioner and isilon cluster 
#### shipyard:
```
$ helm install --name simba --set nfs.server=10.249.249.133 --set nfs.path=/ifs/shipyard/test-huide --set storageClass.name=nfs --set nfs.mountOptions='{nolock,sec=sys,vers=4.0}' charts/stable/nfs-client-provisioner
```
#### frost:
```
$ helm install --name zazu --set nfs.server=10.249.249.138 --set nfs.path=/ifs/frost --set storageClass.name=nfs --set nfs.mountOptions='{nolock,sec=sys,vers=4.0}' charts/stable/nfs-client-provisioner
```
### 3. zookeeper
#### crd:
```
apiVersion: apiextensions.k8s.io/v1beta1
kind: CustomResourceDefinition
metadata:
  name: zookeeperclusters.zookeeper.pravega.io
spec:
  group: zookeeper.pravega.io
  names:
    kind: ZookeeperCluster
    listKind: ZookeeperClusterList
    plural: zookeeperclusters
    singular: zookeepercluster
    shortNames:
      - zk
  additionalPrinterColumns:
  - name: Replicas
    type: integer
    description: The number of ZooKeeper servers in the ensemble
    JSONPath: .status.replicas
  - name: Ready Replicas
    type: integer
    description: The number of ZooKeeper servers in the ensemble that are in a Ready state
    JSONPath: .status.readyReplicas
  - name: Internal Endpoint
    type: string
    description: Client endpoint internal to cluster network
    JSONPath: .status.internalClientEndpoint
  - name: External Endpoint
    type: string
    description: Client endpoint external to cluster network via LoadBalancer
    JSONPath: .status.externalClientEndpoint
  - name: Age
    type: date
    JSONPath: .metadata.creationTimestamp
  scope: Namespaced
  version: v1beta1
  subresources:
    status: {}

```
#### rbac:
```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: zookeeper-operator

---

kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1beta1
metadata:
  name: zookeeper-operator
rules:
- apiGroups:
  - zookeeper.pravega.io
  resources:
  - "*"
  verbs:
  - "*"
- apiGroups:
  - ""
  resources:
  - pods
  - services
  - endpoints
  - persistentvolumeclaims
  - events
  - configmaps
  - secrets
  verbs:
  - "*"
- apiGroups:
  - apps
  resources:
  - deployments
  - daemonsets
  - replicasets
  - statefulsets
  verbs:
  - "*"
- apiGroups:
  - policy
  resources:
  - poddisruptionbudgets
  verbs:
  - "*"

---

kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1beta1
metadata:
  name: zookeeper-operator-cluster-role-binding
subjects:
- kind: ServiceAccount
  name: zookeeper-operator
  namespace: default
roleRef:
  kind: ClusterRole
  name: zookeeper-operator
  apiGroup: rbac.authorization.k8s.io

```
#### operator:
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: zookeeper-operator
spec:
  replicas: 1
  selector:
    matchLabels:
      name: zookeeper-operator
  template:
    metadata:
      labels:
        name: zookeeper-operator
    spec:
      serviceAccountName: zookeeper-operator
      containers:
        - name: zookeeper-operator
          # Replace this with the built image name
          image: pravega/zookeeper-operator:latest
          ports:
          - containerPort: 60000
            name: metrics
          command:
          - zookeeper-operator
          imagePullPolicy: Always
          readinessProbe:
            exec:
              command:
                - stat
                - /tmp/operator-sdk-ready
            initialDelaySeconds: 4
            periodSeconds: 10
            failureThreshold: 1
          env:
          - name: WATCH_NAMESPACE
            value: ""
          - name: POD_NAME
            valueFrom:
              fieldRef:
                fieldPath: metadata.name
          - name: OPERATOR_NAME
            value: "zookeeper-operator"
```
#### zookeeper:
##### yaml
```
apiVersion: "zookeeper.pravega.io/v1beta1"
kind: "ZookeeperCluster"
metadata:
  name: "zknala"
spec:
  size: 3
  persistence:
    reclaimPolicy: Delete
```
##### cmd
```
kb create -f zk.yaml
```
### 4. pravega
#### operator
##### yaml
##### cmd
```
heml install charts/pravega-operator --name mufasa
```
#### pravegacluster
##### yaml
##### cmd
```
helm install charts/pravega --name <preferred-name> --set zookeeperUri=example-clineg:2181 --set pravega.tier2=pravega-tier2
```
## longevity
### execution
```
$ python tools\longevity_tests.py --image-repository=raulgracia/pravega-longevity --image-tag=26.5e8ec4b-0.5.0-2308.c49f794-SNAPSHOT-jdk11-jaxb-4 --controller-uri=tcp://10.100.200.21:9090 --test=small-key deploy
```
### monitoring

to see if pravega-longevity run:
```
$ kb get pods --all-namespaces
```
to see details of the manger pod
```
$ kubectl -n pravega-longevity describe pod small-key-manager-7c6b84c46f-rqft8
```
checking log
```
$ kb -n pravega-longevity logs -f small-key-manager-7c6b84c46f-rqft8
```

