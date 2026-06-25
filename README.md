# EKS Application Helm Charts

This repo contains application Helm charts under `helmchart/`:

```text
helmchart/
  my-api/
    Chart.yaml
    values.yaml
    values.region.yaml
    values.region.env.yaml
    templates/
  another-api/
    Chart.yaml
    values.yaml
    values.region.yaml
    values.region.env.yaml
    templates/
```

Each chart includes templates for common platform resources:

- Deployment
- HorizontalPodAutoscaler
- ServiceAccount with EKS IRSA annotation support
- Service
- Istio VirtualService
- Istio DestinationRule
- PodDisruptionBudget
- Optional ConfigMap and Secret

## Quick Start

```powershell
helm template my-api ./helmchart/my-api `
  -f ./helmchart/my-api/values.yaml `
  -f ./helmchart/my-api/values.region.yaml `
  -f ./helmchart/my-api/values.region.env.yaml

helm upgrade --install my-api ./helmchart/my-api `
  --namespace my-namespace `
  --create-namespace `
  -f ./helmchart/my-api/values.yaml `
  -f ./helmchart/my-api/values.region.yaml `
  -f ./helmchart/my-api/values.region.env.yaml
```

## Common Overrides

```yaml
image:
  repository: 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app
  tag: "2026.06.25"

serviceAccount:
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/my-app-role

containerPorts:
  - name: http
    containerPort: 8080

service:
  ports:
    - name: http
      port: 80
      targetPort: http

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70

istio:
  virtualService:
    enabled: true
    gateways:
      - istio-system/public-gateway
    hosts:
      - my-app.example.com
    defaultRoute:
      enabled: true
      prefix: /
      port: 80
  destinationRule:
    enabled: true
    trafficPolicy:
      tls:
        mode: ISTIO_MUTUAL
```

## Validate

```powershell
helm lint ./helmchart/my-api
helm lint ./helmchart/another-api
```
