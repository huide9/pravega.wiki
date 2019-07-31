## Tier2 to use Isilon cluster
install 
`helm install --set nfs.server=10.249.248.253 --set nfs.path=/ifs --set storageClass.name=nfs --set nfs.mountOptions='{nolock,sec=sys,vers=4.0}' stable/nfs-client-provisioner`

choose your nfs server
First need to delete that particular pv and sc


you cluster is using server-provisioner
it should use client provisioner (e
