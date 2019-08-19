[Part 1](*Part-1)
  - [step by step](#step-by-step)
    - [step 0:retrieve repo](#step-0-retrieve-repo)
    - [~~step 1:build images~~](#step-1-build-images)
    - [~~step 2:push images to registry~~](#step-2-push-images-to-registry)
    - [step 3:connect to target pks cluster and setup](#step-3-connect-to-target-pks-cluster-and-setup)
    - [step 4:longevity execution](#step-4-longevity-execution)
    - [step 5: log capturing](#step-5-log-capturing)
    - [step 6: log analyzing and reporting](#step-6-log-analyzing-and-reporting)
[Jenkins grammar](#Jenkins-grammar)
  - [Git op](#Git-op)
    - [gitcommit.groovy](#gitcommit-groovy)
    - [pushGitRepo](#pushGitRepo)


# Part 1

## step by step 
### step 0: retrieve repo
git clone git@github.com:pravega/pravega.git
git clone git@github.com:pravega/zookeeper-operator.git
git clone git@github.com:pravega/pravega-operator.git
git clone git@github.com:pravega/pravega-longevity.git



trigger : time (*) / build  


### ~~step 1: build images~~

cd $PRAVEGA_SRC
./gradlew buildBookkeeperImage
./gradlew buildPravegaImage

?longevity ?
cd $PRAVEGA-LONGEVITY_SRC
build?

### ~~step 2: push images to registry~~
docker tag pravega/bookkeeper:latest devops-repo.isus.emc.com:8116/yinh4/bookkeeper:$(date)
docker push devops-repo.isus.emc.com:8116/yinh4/bookkeeper:$(date)
docker tag pravega/pravega:latest    devops-repo.isus.emc.com:8116/yinh4/pravega:$(date)
docker push devops-repo.isus.emc.com:8116/yinh4/pravega:$(date)

### step 1,2: merged - using the "official" registry instead

memo: Flavio asked to talk with him to decide which repo to be used.  any suggestions?

question:  ?longevity image?  pravega-longevity will also be upload to "official" registry? where?
          why:
           . everyone using same test code(pravega-longevity image) and target test images (pravega image); no confusion


### step 3: connect to target pks cluster and setup

$CLUSTER="test-huide-longevity"
pks login -a pks-api.frost.local -u lab-admin -p P@ssw0rd
pks get-credentials $CLUSTER  'password?' using shell script? can jenkins interfact with


#### step 3.1 cleanup
  kb delete zk/pravega-zk
  kb delete pravegacluster/pravega


  kb delete deploy/pravega-operator
  kb delete pod/zookeeper-operator-7b96d9d548-nm997

  kb delete deployment.apps/zookeeper-operator

  kb delete crd/pravegaclusters.pravega.pravega.io
  kb delete crd/zookeeperclusters.zookeeper.pravega.io

  helm delete shaka-zulu
  kb delete pvc/pravega-tier2

#### step 3.2 deploy
##### storageClass and tier2 (nfs-isilon)	
##### zookeeper-op / zk	
###### CRD	
###### RBAC	
###### zk	
##### pravega-op / pravega	
###### CRD	
###### RBAC for webhook fix?	
###### pravega-op	
###### pravega	

### step 4: longevity execution	
```
$ python tools\longevity_tests.py --image-repository=devops-repo.isus.emc.com:8116/yinh4/pravega-longevity --image-tag=jdk11 --controller-uri=tcp://10.100.xxx.xx:9090 --test=small-key deploy
```

### step 5: log capturing 

### step 6: log analyzing and reporting

# Jenkins grammar
## Git op
### gitcommit groovy
```
// These should all be performed at the point where you've
// checked out your sources on the agent. A 'git' executable
// must be available.
// Most typical, if you're not cloning into a sub directory
shortCommit = sh(returnStdout: true, script: "git log -n 1 --pretty=format:'%h'").trim()
```

### pushGitRepo  
```
// This is currently the best way to push a tag (or a branch, etc) from a
// Pipeline job. It's not ideal - https://issues.jenkins-ci.org/browse/JENKINS-28335
// is an open JIRA for getting the GitPublisher Jenkins functionality working
// with Pipeline.

// credentialsId here is the credentials you have set up in Jenkins for pushing
// to that repository using username and password.
withCredentials([usernamePassword(credentialsId: 'git-pass-credentials-ID', passwordVariable: 'GIT_PASSWORD', usernameVariable: 'GIT_USERNAME')]) {
    sh("git tag -a some_tag -m 'Jenkins'")
    sh('git push https://${GIT_USERNAME}:${GIT_PASSWORD}@<REPO> --tags')
}

// For SSH private key authentication, try the sshagent step from the SSH Agent plugin.
sshagent (credentials: ['git-ssh-credentials-ID']) {
    sh("git tag -a some_tag -m 'Jenkins'")
    sh('git push <REPO> --tags')
}
```

