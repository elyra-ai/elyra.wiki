### How to access the node's log file using `kubectl`

1. In the KFP UI open the experiment that embodies the pipeline run
1. Open the graph and select the desired node
1. Open the `ML Metadata` tab
1. Locate the `kfp_pod_name` under `Custom Properties`
1. Run this command, replacing `<...>` as appropriate
 
```
$ kubectl logs <KFP-POD-NAME> main --namespace <NAMESPACE>
```