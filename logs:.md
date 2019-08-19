# 0819
* 12 hours for every test executuion (flavio suggested on 08/14 team meeting)
  - won't build from source code
  - don't use personal artifactory
  - no need push to registry, using "official" artifactory instead  
    - **need to be confirmed: which is the "official" artifactory**
* using githup instead on-page test code
  - so far: huide9/pravega-longevity: draft-0.1 and v0.10 is using (good for init dev phase)
  - **offical github repo to be merged into?  pravega/pravega-longevity ?** 
* artifactory:
  - pravega/zookeeper/operators/pravega-longevity all in my personal artifactory
    - works in dev phase for easily code change till the first PR
  - **TBD the "official" registry path ?  (flavio / ashish? )**
* log analyzing 
  - 0820 8:am meeting with Sumit
  - Flavio suggested to talk to Raul for further topics(08/16)

 
# before 0819
## Jenkins related:

* dependent job? run dependent job first and then continue the current job or die.  -- how
  - if could, the operator deployment, image (helm) deployment can be done first before execution
 
different stages()


* script format? 
* helm execution?
* need cleanup the git clone every time?
  
### Others
    Jenkins Credentials Provider    Jenkins    (global)    8647e03d-8c51-4fc9-9f13-52718095e5f1    pravegasearch/****** (github-pravega)