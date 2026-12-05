# Kubernetes troubleshooting guide

Fictional examples only — namespace `demo`, app `demo-web`, no real clusters or hosts.

## 1. CrashLoopBackOff

**Symptom:** Pod restarts repeatedly, status `CrashLoopBackOff`, restarts counter climbing.

**Diagnostic commands:**
```bash
kubectl get pods -n demo
kubectl describe pod demo-web-abc12 -n demo
kubectl logs demo-web-abc12 -n demo --previous
kubectl logs demo-web-abc12 -n demo
```

**Example output:**
```
NAME          READY   STATUS             RESTARTS   AGE
demo-web-abc12  0/1     CrashLoopBackOff   6          8m
```
`kubectl describe` shows: `Last State: Terminated, Reason: Error, Exit Code: 1`
`kubectl logs --previous` shows: `Error: cannot connect to database at db.example.local:3306`

**Interpretation:** The container starts, then exits with code 1. The logs point to a failed dependency (database unreachable), not a crash in the app itself.

**Fix:** Verify the database service and credentials: check the Service exists, the endpoint has addresses, and the Secret/ConfigMap values are correct. Fix the wrong connection string or restore the database.

**Verification:**
```bash
kubectl get pods -n demo
kubectl logs demo-web-abc12 -n demo
```
Pod should reach `Running` with `1/1` ready and the restarts counter should stop climbing.

## 2. ImagePullBackOff

**Symptom:** Pod stuck in `ImagePullBackOff` or `ErrImagePull`, never starts.

**Diagnostic commands:**
```bash
kubectl get pods -n demo
kubectl describe pod demo-web-abc12 -n demo
```

**Example output:**
```
Events:
  Failed to pull image "registry.example.local/demo-web:v2": rpc error: code = Unknown desc = unauthorized: authentication required
```

**Interpretation:** The kubelet cannot pull the image — either the tag doesn't exist, the registry is unreachable, or the imagePullSecret is missing/wrong.

**Fix:** Confirm the image name and tag exist in the registry; create or correct the `imagePullSecret` and reference it in the Pod/Deployment spec; check registry network access from the node.

**Verification:**
```bash
kubectl get pods -n demo
```
Pod should move to `ContainerCreating` then `Running`.

## 3. Pending pods

**Symptom:** Pod stays in `Pending` — never scheduled onto a node.

**Diagnostic commands:**
```bash
kubectl get pods -n demo
kubectl describe pod demo-web-abc12 -n demo
kubectl get nodes
kubectl top nodes
```

**Example output:**
```
Events:
  0/3 nodes are available: 3 Insufficient cpu, 2 Insufficient memory.
```

**Interpretation:** The scheduler cannot place the pod — nodes lack the requested CPU/memory, or a nodeSelector/taint/toleration mismatch is blocking it.

**Fix:** Lower the pod's resource requests to what it actually needs, add capacity (scale the node pool), or fix the nodeSelector/toleration so a matching node is eligible.

**Verification:**
```bash
kubectl get pods -n demo -w
```
Pod should transition to `Running` once scheduled.

## 4. Service / endpoint issues

**Symptom:** Service exists but requests time out or return connection refused; the app itself is healthy.

**Diagnostic commands:**
```bash
kubectl get svc -n demo
kubectl get endpoints demo-web -n demo
kubectl describe svc demo-web -n demo
kubectl get pods -n demo -l app=demo-web --show-labels
```

**Example output:**
```
NAME       TYPE        CLUSTER-IP      PORT(S)
demo-web   ClusterIP   10.0.0.50       80/TCP

NAME       ENDPOINTS
demo-web   <none>
```

**Interpretation:** The Service has no endpoints — its selector doesn't match any pod labels, or the matching pods are not Ready (readiness probe failing).

**Fix:** Align the Service selector with the pod labels (`kubectl get pods --show-labels`), or fix the failing readiness probe / app so pods become Ready and get added to the endpoints.

**Verification:**
```bash
kubectl get endpoints demo-web -n demo
kubectl run -it --rm curl-test --image=curlimages/curl -n demo -- curl -s http://demo-web/
```
Endpoints should list pod IPs and the curl should return a response.

## 5. Rollout checks

**Symptom:** A new deployment version is not coming up, or traffic is still on the old version.

**Diagnostic commands:**
```bash
kubectl rollout status deployment/demo-web -n demo
kubectl get deployments -n demo
kubectl get replicasets -n demo
kubectl describe deployment demo-web -n demo
kubectl rollout history deployment/demo-web -n demo
```

**Example output:**
```
Waiting for deployment "demo-web" rollout to finish: 1 of 3 updated replicas are available...
```

**Interpretation:** The rollout is stalled — usually new pods failing readiness, an image pull problem, or a bad config in the new revision.

**Fix:** Inspect the new ReplicaSet's pods (`kubectl get pods` + `describe`/`logs`) and fix the underlying issue; if the new version is bad, roll back:
```bash
kubectl rollout undo deployment/demo-web -n demo
```

**Verification:**
```bash
kubectl rollout status deployment/demo-web -n demo
kubectl get pods -n demo
```
Rollout should report `successfully rolled out` and all pods should be on the expected revision.
