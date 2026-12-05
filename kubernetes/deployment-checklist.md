# Pre-deploy checklist

Run through this before every `kubectl apply` or CI/CD deploy.

## Manifests
- [ ] Image tag is explicit (no `:latest` in production)
- [ ] Resource requests and limits are set for every container
- [ ] Readiness probe and liveness probe are configured
- [ ] ConfigMap/Secret names referenced in the manifest exist in the namespace
- [ ] Labels match the Service selector exactly
- [ ] Namespace is correct (`-n demo` or the target namespace)

## Configuration
- [ ] Environment variables reviewed (no secrets in plain ConfigMaps)
- [ ] Secrets are mounted from the Secret store, not hard-coded
- [ ] Ingress host and TLS settings are correct
- [ ] Replicas count matches the expected capacity

## Safety
- [ ] `kubectl diff -f <manifest>` reviewed — no unexpected changes
- [ ] Rollback plan ready (`kubectl rollout undo` / previous revision noted)
- [ ] Monitoring/alerts in place for the service (Prometheus scrape + alerts)
- [ ] Change window communicated to the team

## After deploy
- [ ] `kubectl rollout status deployment/<name>` shows success
- [ ] Pods are `Running` and `Ready`
- [ ] Smoke test passes (health endpoint responds)
- [ ] Dashboards show normal traffic and error rates
