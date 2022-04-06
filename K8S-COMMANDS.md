Switch to the appropriate context with kubectl:

`$ kubectl config use-context acgk8s`

Count the number of nodes ready to run a normal workload:

`$ kubectl get nodes`

Check that the worker nodes can run normal workloads:

`$ kubectl describe node  acgk8s-worker1`

Obtain logs messages from a pod:

`$ kubectl logs -n <namespace> <pod>`

Obtain error messages from a container's log:

`$ kubectl logs -n backend data-handler -c proc`

Return only the error messages:

`$ kubectl logs -n backend data-handler -c proc | grep ERROR`

Locate which Pod in the web namespace with the label app=auth is using the most CPU (In some cases, other pods may show as consuming more cpu):

`$ kubectl top pod -n web --sort-by cpu --selector app=auth`

Open an interactive shell to the netshoot container:

`$ kubectl exec --stdin --tty netshoot -- /bin/sh`

Attach a label to Node:

`$ kubectl label nodes <node-name> <label_key>=<label_value>`

Scale a Deployment:

`$ kubectl scale deployment.v1.apps/<my-deployment> --replicas=X`

List all Container images in all namespaces

`$ kubectl get pods --all-namespaces -o jsonpath="{.items[*].spec.containers[*].image}"`

Ref: https://kubernetes.io/docs/tasks/access-application-cluster/list-all-running-container-images/#list-all-container-images-in-all-namespaces

### Rollback a Deployment
Ref: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-back-a-deployment 

Verify it by checking the rollout status:

`$ kubectl rollout status deployment/<your-deployment>`

Se number of replicas and status:

`$ kubectl get rs`

check the revisions of this Deployment:

`$ kubectl rollout history deployment/<your-deployment>`

See the details of each revision, run:
`$ kubectl rollout history deployment/<your-deployment> --revision=2`

Rolling Back to a Previous Revision

`$ kubectl rollout undo deployment/<your-deployment>`

Rollback to a specific revision by specifying it with --to-revision:

`$ kubectl rollout undo deployment/nginx-deployment --to-revision=2`

