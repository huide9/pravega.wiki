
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


# 2) If you want to create a cluster, you just need to type:
```
pks create-cluster test-wenqi-e test-wenqi.shipyard.local -p <flavor> -n <instances>
```
Flavor can be `small`, `medium`, `large` or whatever the plans defined for this PKS environment in the Ops Manager. Now, you don't need to create a cluster, I will give you one.

But take notes for creating a new one in the future

# 3) But, before managing any cluster, you need to log in into `Shipyard`:
`pks login -a pks-api.shipyard.local -u lab-admin -p P@ssw0rd -k`

try that now, assuming you have the pks client installed

#4) Now, you can list the existing cluster. Please type `pks clusters`

#5) You will see a cluster called `test-raul3`, this will be yours from now on. To access this cluster, execute:
`pks get-credentials  <cluster-name>`

#6) For each cluster you want to contact, you need to add it in the `/etc/hosts` file. So, to get the IP address of the clusters, please execute `pks cluster test-raul3`

[2:25 PM]
do you see the IP?

#7) Now, just configure the kubernetes client: `kubectl config use-context <cluster-name>` 

[2:27 PM]

#8 ) Execute `kubectl get pods --all-namespaces` to see the default pods