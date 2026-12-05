# Kubernetes notes

Practical Kubernetes troubleshooting and deployment material based on
hands-on cluster work: deployments, services, probes, rollouts and pod
lifecycle debugging.

## What's here

- `troubleshooting-guide.md` — CrashLoopBackOff, ImagePullBackOff, Pending pods, Service/endpoint issues, and rollout checks. Each case has the symptom, diagnostic `kubectl` commands, example output, interpretation, fix and verification.
- `deployment-checklist.md` — pre-deploy checklist covering manifests, configuration, safety and post-deploy verification.

All examples are fictional (`demo` namespace, `demo-web` app, `example.local` hosts). Adapt commands to the real cluster before use.
