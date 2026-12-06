# kubevirt-manager Helm Chart

[![Version: 1.5.3](https://img.shields.io/badge/version-1.5.3-blue.svg)](https://github.com/kubevirt-manager/kubevirt-manager-charts/releases/tag/v1.5.3)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

A Helm chart for deploying [kubevirt-manager](https://kubevirt-manager.io/), a lightweight, user-friendly web interface for managing KubeVirt environments.

## Introduction

kubevirt-manager makes virtualization on Kubernetes accessible, transparent, and efficient—whether you are running a small home lab, an edge cluster, or a large-scale deployment.

This chart bootstraps a kubevirt-manager deployment on a [Kubernetes](http://kubernetes.io) cluster using the [Helm](https://helm.sh) package manager.

## Prerequisites

- Kubernetes 1.21+
- Helm 3.0+
- KubeVirt installed in the cluster
- CDI (Containerized Data Importer) installed
- StorageClass with `allowVolumeExpansion: true` and `volumeBindingMode: WaitForFirstConsumer`

### Required KubeVirt Feature Gates

For full functionality, enable these feature gates in your KubeVirt configuration:

```yaml
featureGates:
  - HotplugVolumes
  - HostDisk
  - VMExport
  - Snapshot
  - ExpandDisks
  - ExperimentalIgnitionSupport
  - LiveMigration
```

### Required CDI Feature Gates

```yaml
featureGates:
  - HonorWaitForFirstConsumer
```

## Installation

### Stable Release (Recommended for Production)

```bash
# Add the repository
helm repo add kubevirt-manager oci://ghcr.io/kubevirt-manager/kubevirt-manager-charts/kubevirt-manager 
helm repo update

# Install specific version
helm install kubevirt-manager kubevirt-manager/kubevirt-manager --version 1.5.3
```

### Nightly Build (Development/Testing)

```bash
# Add the repository
helm repo add kubevirt-manager-nightly oci://ghcr.io/kubevirt-manager/kubevirt-manager-charts/kubevirt-manager 
helm repo update

# Install latest nightly
helm install kubevirt-manager kubevirt-manager-nightly/kubevirt-manager --version 0.0.0-nightly
```

### Direct Installation (No Repository)

```bash
# From stable release
helm install kubevirt-manager oci://ghcr.io/kubevirt-manager/kubevirt-manager-charts/kubevirt-manager --version 1.5.3

# From nightly
helm install kubevirt-manager oci://ghcr.io/kubevirt-manager/kubevirt-manager-charts/kubevirt-manager --version 0.0.0-nightly 
```


## Uninstalling the Chart

To uninstall/delete the `kubevirt-manager` deployment:

```bash
helm uninstall kubevirt-manager
```

## Configuration

The following table lists the configurable parameters of the kubevirt-manager chart and their default values.

### General Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `nameOverride` | Name of the deployment | `""` |
| `fullnameOverride` | Full name override | `""` |
| `namespace` | Namespace to deploy into | `kubevirt-manager` |
| `replicaCount` | Number of replicas | `1` |

### Image Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `image.repository` | Docker image repository | `kubevirtmanager/kubevirt-manager` |
| `image.pullPolicy` | Docker image pull policy | `IfNotPresent` |
| `image.tag` | Docker image tag | `.Chart.AppVersion` |

### Service Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `service.type` | Kubernetes service type | `ClusterIP` |
| `service.port` | Service port | `8080` |
| `service.targetPort` | Container target port | `8080` |
| `serviceAnnotations` | Service annotations | `{}` |

### Ingress Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `ingress.enabled` | Enable ingress | `false` |
| `ingress.className` | Ingress class name | `my-ingress-class` |
| `ingress.host` | Ingress host | `my-host.com` |
| `ingress.tls.enabled` | Enable TLS | `false` |
| `ingress.tls.secretName` | TLS secret name | `""` |
| `ingress.annotations` | Ingress annotations | `{}` |

### Resource Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `resources.limits.cpu` | CPU limit | `500m` |
| `resources.limits.memory` | Memory limit | `512Mi` |
| `resources.requests.cpu` | CPU request | `100m` |
| `resources.requests.memory` | Memory request | `128Mi` |

### Security Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `securityContext.allowPrivilegeEscalation` | Allow privilege escalation | `false` |
| `securityContext.readOnlyRootFilesystem` | Read-only root filesystem | `true` |
| `securityContext.runAsUser` | Run as user ID | `10000` |
| `securityContext.runAsGroup` | Run as group ID | `30000` |

### Authentication Parameters

#### Basic Authentication

| Parameter | Description | Default |
|-----------|-------------|---------|
| `authentication.basicAuth.enabled` | Enable basic authentication | `false` |
| `authentication.basicAuth.htpasswd` | Base64-encoded htpasswd content | `""` |

#### OAuth2 Authentication

| Parameter | Description | Default |
|-----------|-------------|---------|
| `authentication.oauth2.enabled` | Enable OAuth2 authentication | `false` |
| `authentication.oauth2.provider` | oauth2-proxy provider name (`oidc` or `github`) | `oidc` |
| `authentication.oauth2.githubOrg` | Comma-separated GitHub orgs allowed to log in (`provider: github`) | `""` |
| `authentication.oauth2.githubTeam` | Comma-separated GitHub teams allowed to log in (`provider: github`) | `""` |
| `authentication.oauth2.clientId` | OAuth2 client ID | `""` |
| `authentication.oauth2.clientSecret` | OAuth2 client secret | `""` |
| `authentication.oauth2.redirectUrl` | OAuth2 redirect URL | `""` |
| `authentication.oauth2.issuerUrl` | OAuth2 issuer URL | `""` |
| `authentication.oauth2.emailDomains` | Allowed email domains | `""` |
| `authentication.oauth2.cookieDomains` | Cookie domains | `[]` |
| `authentication.oauth2.whitelistDomains` | Whitelist domains | `[]` |
| `authentication.oauth2.cookieSecret` | Cookie secret (base64) | `""` |

### Monitoring Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `prometheus.enabled` | Enable Prometheus ServiceMonitor | `false` |
| `prometheus.namespace` | Prometheus namespace | `monitoring` |
| `prometheus.labels` | ServiceMonitor labels | `{prometheus.kubevirt.io: "true"}` |

### Scheduling Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `nodeSelector` | Node selector for pod scheduling | `{}` |
| `tolerations` | Tolerations for pod scheduling | `[]` |
| `affinity` | Affinity rules for pod scheduling | `{}` |
| `priorityClassName` | Pod priority class name | `""` |

### Priority Classes

| Parameter | Description | Default |
|-----------|-------------|---------|
| `priorityClasses.create` | Create priority classes | `true` |
| `priorityClasses.standardName` | Standard priority class name | `vm-standard` |
| `priorityClasses.standardValue` | Standard priority class value | `999999999` |
| `priorityClasses.preemptibleName` | Preemptible priority class name | `vm-preemptible` |
| `priorityClasses.preemptibleValue` | Preemptible priority class value | `1000000` |

### RBAC Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `rbac.create` | Create RBAC resources | `true` |
| `serviceAccount.create` | Create ServiceAccount | `true` |
| `serviceAccount.name` | ServiceAccount name | `""` (auto-generated) |
| `serviceAccount.annotations` | ServiceAccount annotations | `{}` |

### CRD Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `crd.create` | Create CRD | `true` |

## Examples

### Basic Installation

```bash
helm install kubevirt-manager kubevirt-manager/kubevirt-manager --version 0.0.0-nightly
```

### Installation with Ingress

```bash
helm install kubevirt-manager kubevirt-manager/kubevirt-manager --version 0.0.0-nightly \
  --set ingress.enabled=true \
  --set ingress.host=kubevirt-manager.example.com \
  --set ingress.tls.enabled=true \
  --set ingress.tls.secretName=tls-secret
```

### Installation with Basic Authentication

```bash
# Generate htpasswd
htpasswd -nb admin password | base64 -w0

helm install kubevirt-manager kubevirt-manager/kubevirt-manager --version 0.0.0-nightly \
  --set authentication.basicAuth.enabled=true \
  --set authentication.basicAuth.htpasswd=<base64-encoded-htpasswd>
```

### Installation with OAuth2 (Keycloak)

```bash
helm install kubevirt-manager kubevirt-manager/kubevirt-manager --version 0.0.0-nightly \
  --set ingress.enabled=true \
  --set ingress.host=kubevirt-manager.example.com \
  --set authentication.oauth2.enabled=true \
  --set authentication.oauth2.clientId=kubevirt-manager \
  --set authentication.oauth2.clientSecret=your-client-secret \
  --set authentication.oauth2.redirectUrl=https://kubevirt-manager.example.com/oauth2/callback \
  --set authentication.oauth2.issuerUrl=https://keycloak.example.com/realms/master \
  --set authentication.oauth2.emailDomains=example.com \
  --set authentication.oauth2.cookieDomains=["example.com"] \
  --set authentication.oauth2.whitelistDomains=[".example.com"] \
  --set authentication.oauth2.cookieSecret=<generate-with-openssl>
```

### Installation with Prometheus Monitoring

```bash
helm install kubevirt-manager kubevirt-manager/kubevirt-manager --version 0.0.0-nightly \
  --set prometheus.enabled=true
```

### Installation with Custom Resource Limits

```bash
helm install kubevirt-manager kubevirt-manager/kubevirt-manager --version 0.0.0-nightly \
  --set resources.requests.cpu=200m \
  --set resources.requests.memory=256Mi \
  --set resources.limits.cpu=1000m \
  --set resources.limits.memory=1Gi
```

## Accessing the Application

After installation, you can access kubevirt-manager using one of these methods:

### Using Port Forward

```bash
kubectl port-forward svc/kubevirt-manager 8080:8080 -n kubevirt-manager
# Access at: http://localhost:8080
```

### Using Ingress

If you enabled ingress, access at: `https://<ingress-host>`

### Using LoadBalancer

```bash
kubectl get svc -n kubevirt-manager
# Use the external IP from the LoadBalancer
```

## Troubleshooting

### Check Deployment Status

```bash
kubectl get pods -n kubevirt-manager
kubectl describe deployment kubevirt-manager -n kubevirt-manager
```

### View Logs

```bash
kubectl logs -f deployment/kubevirt-manager -n kubevirt-manager
```

### Check Service

```bash
kubectl get svc -n kubevirt-manager
kubectl get endpoints -n kubevirt-manager
```

## Upgrading

To upgrade the chart:

```bash
helm upgrade kubevirt-manager ./kubevirt-manager --set image.tag=new-version
```

## Contributing

Contributions are welcome! Please read our contributing guidelines before submitting PRs.

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## Resources

- [Project Website](https://kubevirt-manager.io/)
- [Documentation](https://docs.kubevirt-manager.io/)
- [GitHub Repository](https://github.com/feitnomore/kubevirt-manager)
- [KubeVirt Documentation](https://kubevirt.io/user-guide/)
