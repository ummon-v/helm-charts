# evcc

![Version: 1.0.0](https://img.shields.io/badge/Version-1.0.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.303.0](https://img.shields.io/badge/AppVersion-0.303.0-informational?style=flat-square)

EVCC - Sonnen tanken! Electric vehicle charge controller with PV integration (evcc.io)

**Homepage:** <https://evcc.io/>

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| ummon |  | <https://codeberg.org/ummon> |

## Source Code

* <https://github.com/evcc-io/evcc>
* <https://codeberg.org/ummon/helm-charts>

## Requirements

Kubernetes: `>=1.25.0-0`

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` | Affinity to use for the deployment |
| config | string | `"sss\nEVCC config file\n"` | EVCC configuration content (evcc.yaml) |
| containerPort | int | `7070` | The port that the container will listen on |
| deploymentStrategy | object | `{"maxSurge":1,"maxUnavailable":0,"type":"RollingUpdate"}` | Specifies the deployment strategy used to replace old Pods by new ones, default: `RollingUpdate` |
| deploymentStrategy.maxSurge | int | `1` | The maximum number of Pods that can be created over the desired number of Pods |
| deploymentStrategy.maxUnavailable | int | `0` | The maximum number of Pods that can be unavailable during the update |
| externalSecrets.annotations | object | `{}` | Annotations to add to the external secret |
| externalSecrets.data | list | `[]` | Secrets to be loaded from the external secret store |
| externalSecrets.enabled | bool | `false` | Whether to enable external secrets for the configmap |
| externalSecrets.refreshInterval | string | `"30m"` | Refresh interval for the external secrets |
| externalSecrets.secretStoreRef | object | `{"kind":"ClusterSecretStore","name":""}` | Secret store reference |
| extraVolumeMounts | list | `[]` | Additional volume mounts for the Deployment |
| extraVolumes | list | `[]` | Additional volumes for the Deployment |
| fullnameOverride | string | `""` | Override the chart full name |
| httproute | object | `{"annotations":{},"enabled":false,"hostnames":["evcc.local"],"parentRef":{},"rules":[{"matches":[{"path":{"type":"PathPrefix","value":"/"}}]}]}` | HTTPRoute for the deployment |
| httproute.annotations | object | `{}` | Annotations for the HTTPRoute |
| httproute.enabled | bool | `false` | Whether to enable HTTPRoute for the deployment |
| httproute.hostnames | list | `["evcc.local"]` | The hostnames to use for the HTTPRoute |
| httproute.parentRef | object | `{}` | The parent reference for the HTTPRoute |
| httproute.rules | list | `[{"matches":[{"path":{"type":"PathPrefix","value":"/"}}]}]` | The rules to use for the HTTPRoute |
| image.pullPolicy | string | `"IfNotPresent"` | Pull policy for the image |
| image.registry | string | `"docker.io"` | The image registry to pull the image from |
| image.repository | string | `"evcc/evcc"` | The image repository to pull the image from |
| image.tag | string | `""` | Overrides the image tag whose default is the chart appVersion |
| imagePullSecrets | list | `[]` | The image pull secrets to use for pulling the image |
| ingress | object | `{"annotations":{},"className":"","enabled":false,"hosts":[{"host":"evcc.local","paths":[{"path":"/","pathType":"ImplementationSpecific"}]}],"tls":[]}` | Ingress for the deployment |
| ingress.annotations | object | `{}` | Annotations for the ingress |
| ingress.className | string | `""` | The ingress class to use |
| ingress.enabled | bool | `false` | Whether to enable ingress for the deployment |
| ingress.hosts | list | `[{"host":"evcc.local","paths":[{"path":"/","pathType":"ImplementationSpecific"}]}]` | The ingress rules to use |
| ingress.tls | list | `[]` | TLS configuration for the ingress |
| lifecycle | object | `{"postStart":{"exec":{"command":["/bin/sh","-c","cp /etc/evcc/evcc.yaml /etc/evcc.yaml"]}}}` | Lifecycle hooks for the deployment (copy configmap data to correct location) |
| livenessProbe | object | `{"httpGet":{"path":"/","port":"http"},"initialDelaySeconds":10,"timeoutSeconds":5}` | Liveness probe for the deployment |
| nameOverride | string | `""` | Override the chart name |
| nodeSelector | object | `{}` | NodeSelector to use for the deployment |
| persistence | object | `{"accessMode":"ReadWriteOnce","databasePath":"/root/.evcc/evcc.db","enabled":false,"existingClaim":"","size":"5Gi","storageClass":"-"}` | Persistence configuration |
| persistence.accessMode | string | `"ReadWriteOnce"` | The access mode to use for the persistent volume claim |
| persistence.databasePath | string | `"/root/.evcc/evcc.db"` | Path to the evcc database file inside the container |
| persistence.enabled | bool | `false` | Whether to enable persistence for the deployment |
| persistence.existingClaim | string | `""` | Use an existing PVC to persist data |
| persistence.size | string | `"5Gi"` | The size of the persistent volume claim |
| persistence.storageClass | string | `"-"` | The storage class to use for the persistent volume claim |
| podAnnotations | object | `{}` | Annotations to add to the Pod |
| podLabels | object | `{}` | Labels to add to the Pod |
| podNetwork | object | `{"hostNetwork":false}` | Pod network configuration |
| podNetwork.hostNetwork | bool | `false` | Use host network mode (useful for mDNS and local network device discovery) When enabled, pods will use the host's network namespace |
| podSecurityContext | object | `{}` | PodSecurityContext to be set on the pod level |
| readinessProbe | object | `{"httpGet":{"path":"/","port":"http"},"initialDelaySeconds":10,"timeoutSeconds":5}` | Readiness probe for the deployment |
| replicaCount | int | `1` | Replica count for the deployment |
| resources | object | `{"limits":{"cpu":"100m","memory":"256Mi"},"requests":{"cpu":"10m","memory":"128Mi"}}` | Resources for the deployment |
| restartPolicy | string | `"Always"` | The restart policy for the deployment |
| revisionHistoryLimit | int | `0` | Revision history limit for the deployment |
| securityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]}}` | SecurityContext to be set on the container level |
| securityContext.allowPrivilegeEscalation | bool | `false` | Whether the container should run as a non-root user runAsNonRoot: true # -- The UID to run the container as runAsUser: 30000 # -- Configures whether the container can request additional privileges |
| securityContext.capabilities | object | `{"drop":["ALL"]}` | Capabilities to add or drop from the container |
| service | object | `{"annotations":{},"loadBalancerIP":"","port":80,"ports":{"eebus":{"enabled":true},"keba":{"enabled":true},"mdns":{"enabled":true},"modbusUdp":{"enabled":true},"ocpp":{"enabled":true},"sma":{"enabled":true}},"type":"ClusterIP"}` | Service for the deployment |
| service.annotations | object | `{}` | Annotations for the service |
| service.loadBalancerIP | string | `""` | Desired LoadBalancer IP address (only used when service.type is LoadBalancer) |
| service.port | int | `80` | Kubernetes port where service is exposed |
| service.ports | object | `{"eebus":{"enabled":true},"keba":{"enabled":true},"mdns":{"enabled":true},"modbusUdp":{"enabled":true},"ocpp":{"enabled":true},"sma":{"enabled":true}}` | Enable/disable specific ports in the service |
| service.ports.eebus | object | `{"enabled":true}` | Enable EEBus port (4712/tcp) |
| service.ports.keba | object | `{"enabled":true}` | Enable KEBA charger port (7090/udp) |
| service.ports.mdns | object | `{"enabled":true}` | Enable mDNS port (5353/udp) |
| service.ports.modbusUdp | object | `{"enabled":true}` | Enable Modbus UDP port (8899/udp) |
| service.ports.ocpp | object | `{"enabled":true}` | Enable OCPP charger port (8887/tcp) |
| service.ports.sma | object | `{"enabled":true}` | Enable SMA Energy Manager port (9522/udp) |
| service.type | string | `"ClusterIP"` | Kubernetes service type |
| serviceAccount | object | `{"annotations":{},"automount":true,"create":false,"name":""}` | Service account |
| serviceAccount.annotations | object | `{}` | Annotations to add to the service account |
| serviceAccount.automount | bool | `true` | Automatically mount a ServiceAccount's API credentials? |
| serviceAccount.create | bool | `false` | Specifies whether a service account should be created |
| serviceAccount.name | string | `""` | The name of the service account to use If not set and create is true, a name is generated using the fullname template |
| tolerations | list | `[]` | Tolerations to use for the deployment |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
