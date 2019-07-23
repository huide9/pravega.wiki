
# 1) First, add in your `/ect/hosts` file the endpoints for `Shipyard`:
```########## Shipyard ##########
######
## Shipyard VMs and Services
######
10.249.254.24 vcenter.shipyard.local
10.249.254.25 nsx-manager.shipyard.local
10.249.254.26 nsx-controller-1.shipyard.local
10.249.254.27 nsx-controller-2.shipyard.local
10.249.254.28 nsx-controller-3.shipyard.local
10.249.254.29 nsx-edge-1.shipyard.local
10.249.254.30 nsx-edge-2.shipyard.local
10.240.119.2 opsman.shipyard.local
10.240.119.3 boshd.shipyard.local
10.240.119.4 pks-api.shipyard.local
```


# 2) to create a cluster
```
pks create-cluster test-wenqi-e test-wenqi.shipyard.local -p <flavor> -n <instances>
```
Flavor can be `small`, `medium`, `large` or whatever the plans defined for this PKS environment in the Ops Manager. 

But take notes for creating a new one in the future

# 3) before managing any cluster, you need to log in into `Shipyard`:
`pks login -a pks-api.shipyard.local -u lab-admin -p P@ssw0rd -k`

assuming you have the pks client installed

# 4) list the existing cluster. 
`pks clusters`
You will see a cluster called `test-raul3`, 

# 5) To access this cluster, execute:
```
pks get-credentials  <cluster-name>
```

# 6) add cluster into `/etc/hosts`
For each cluster you want to contact, you need to add it in the `/etc/hosts` file. So, to get the IP address of the clusters, please execute `pks cluster test-raul3`

do you see the IP?

# 7) configure the kubernetes client: 
`kubectl config use-context <cluster-name>` 

# 8) to see the default pods
`kubectl get pods --all-namespaces` 
