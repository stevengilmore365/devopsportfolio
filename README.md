# devops portfolio

Nine projects covering the operational stack a senior DevOps engineer owns day-to-day: infrastructure as code, CI/CD, GitOps, service mesh, observability, secrets, canary rollouts, and disaster recovery.

Each project lives in its own repo with full code, manifests, and CI.

## Intermediate

### [gitops-k8s-stack](https://github.com/stevengilmore365/gitops-k8s-stack)
ArgoCD + Helm chart deployment stack. ArgoCD pulls from Git, syncs to the cluster, self-heals drift.

### [terraform-cicd-pipeline](https://github.com/stevengilmore365/terraform-cicd-pipeline)
Terraform CI/CD pipeline on GitHub Actions. Plan on PR, apply on merge, tflint + tfsec + checkov gates.

### [external-secrets-operator](https://github.com/stevengilmore365/external-secrets-operator)
External Secrets Operator pulling from AWS Secrets Manager into Kubernetes. IRSA-bound, no static creds.

### [prometheus-monitoring-stack](https://github.com/stevengilmore365/prometheus-monitoring-stack)
kube-prometheus-stack with custom recording rules, alert routing through Alertmanager to Slack.

## Senior

### [otel-observability-stack](https://github.com/stevengilmore365/otel-observability-stack)
Three instrumented microservices emitting OTel traces, metrics, and logs to a Tempo + Loki + Grafana stack.

### [linkerd-service-mesh](https://github.com/stevengilmore365/linkerd-service-mesh)
Linkerd mesh with mTLS by default, traffic splits, Server policies. Lower footprint than Istio for the same prod guarantees.

### [canary-rollouts](https://github.com/stevengilmore365/canary-rollouts)
Argo Rollouts with Prometheus analysis. Canary stages gated on error rate, traffic shifts progressive then full promotion.

### [disaster-recovery-velero](https://github.com/stevengilmore365/disaster-recovery-velero)
Velero scheduled backups to S3, namespace-scoped restore, cross-region failover.

### [senior-platform](https://github.com/stevengilmore365/senior-platform)
Capstone. Terraform EKS + ArgoCD + Linkerd + Prometheus + Velero + Trivy-scanned CI. End-to-end production stack.
