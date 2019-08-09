Thanks @huide, indeed the `TODO` list looks good but it looks a bit extensive to me, and it encompasses different aspects of the work around Pravega that may be required to take into for preserving efforts. I will put here some random thoughts about what I have just read (apologize in advance if I say something that has been already said or done):<br>
0) _Cluster reservation_: I suggest to create a couple of clusters devoted for running longevity in a PKS cluster (e.g., `Shipyard`, `Frost`), instead of in `Nightshift`, as we are normally having problems of resource availability.<br>
1) _Hello world job_: In my experience, running longevity requires exactly the same environment/preparation as running system tests, for which we already have the Jenkins script working. The only difference is that the Jenkins server executes a python script instead of a gradlew task. So, I think that you can quickly have a very simple Jenkins job with the parameters required by the longevity test (e.g., `TEST`, `REPOSITORY`,...). I don't know if this is already done, but if not, having this simple job would be a great step forward to work on. This job can be initially triggered on demand (first step), and then we can think of triggers that would make sense to implement in this context (e.g., execute workload X on `master` from Friday to Monday every week).<br>
2) _Workloads_: In my view, if this is about running longevity, it looks reasonable to contribute to the `pravega-longevity` repository, not only in terms of code, but specially to extend and improve the `yaml` that defines the workloads that exercise aspects of Pravega that make sense for us to test. I think that it would be a nice way to concentrate efforts, rather than working on separate repositories (but again, maybe I'm missing something and longevity is just a subset of the objectives). The intensity, length and type of workloads can be set in a `yml` file, which is great for us. Still, this can be a parallel task and does not prevent us from having a "hello world autolongevity" with existing workloads.<br>
3) _Correctness check_: Another aspect in that TODO list is related to the success of a longevity experiment. The longevity tool already provides some interesting checks: check whether writers/reads are alive at the end of the experiment, check if events are in order, if readers/writers are progressing,... If you configure these checks in the workload, the longevity experiment will fail as soon as any of the checks fail. This was actually automated in Jarvis, which was great: http://lglop122.lss.emc.com:3424/longevity. Worker nodes send `Error` messages to the manager if any of the checks fail, so we can exploit this to decide whether a Jenkins job running longevity is successful or not.<br>
4) _Performance degradation_: Another interesting aspect you mentioned is regarding metrics. After having the hello world job running, it would be great to include the metrics that the Platform is using in our longevity tests (https://github.com/pravega/pravega-influxdb, https://github.com/pravega/pravega-grafana). With metrics in place, we could exercise the alerts defined for Pravega (https://asdwiki.isus.emc.com:8443/display/NAUT/Definition+of+Alerts+in+Pravega) in Grafana and send notifications to a `pravega-longevity` Slack channel in the case that some of the alerts are triggered, so we could react to that. This would also be useful to understand whether current alerts are well defined, or even to come up with new ones.

Sorry for the long post, just wanted to give my feedback so far :slightly_smiling_face: (edited) 

---------------------------------------<br>
08/08 logs:<br>
---------------------------------------<br>

1) Before starting executing experiments, first clean up any data from previous executions (have a look to the system tests jankins job to have an idea):
- Remove Pravega: kubectl delete -f pravega.yaml
- Remove Tier 2: kubectl delete -f pravega-tier2.yaml
- Remove Zookeeper: kubectl delete -f zk.yaml
(be sure to configure the last step in the Zookeeper Operator to ensure you delete also de PVCs, otherwise do it manually in your job)
2) Use the appropriate Zookeeper image (important bugfix in there): pravega/zookeeper:0.2.2
Raul Gracia 12:00 PM
py tools\longevity_tests.py --image-repository=raulgracia/pravega-longevity --image-tag=26.5e8ec4b-0.5.0-2308.c49f794-SNAPSHOT-jdk11-jaxb-4 --controller-uri=tcp://10.100.200.226:9090 --test=small-key deploy


Jenkins refernece:  (system test)
https://asdstash.isus.emc.com/projects/NAUT/repos/nautilus-pipelines