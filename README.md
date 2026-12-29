# istio-stack

A Crossplane Configuration package that installs Istio (base, istiod, and gateways) via Helm with a minimal, stable interface.

## Overview

`istio-stack` renders three categories of Helm releases:

- **istio-base** — CRDs and cluster-wide resources
- **istiod** — Istio control plane with observability defaults (Prometheus, Tempo)
- **gateways** — Ingress and egress gateway instances (both included by default)

Optionally, `egress.allowedHosts` restricts outbound traffic to an explicit allowlist — no Istio knowledge required.

Deletion protection (Usages) ensures correct teardown order: gateways before istiod, istiod before base.

## Prerequisites

- Crossplane installed in the cluster
- Crossplane providers:
  - `provider-helm` (^v1)
  - `provider-kubernetes` (^v1) — only needed when using `egress.allowedHosts`
- Crossplane function:
  - `function-auto-ready` (^v0)

## Quick Start

```yaml
apiVersion: pkg.crossplane.io/v1
kind: Configuration
metadata:
  name: istio-stack
spec:
  package: ghcr.io/hops-ops/istio-stack:latest
```

```yaml
apiVersion: hops.ops.com.ai/v1alpha1
kind: IstioStack
metadata:
  name: istio
  namespace: example-env
spec:
  clusterName: example-cluster
```

This minimal spec installs istio-base, istiod, and default ingress + egress gateways in `istio-system`.

## Egress Allowlist

To restrict outbound traffic to specific hosts, list them under `egress.allowedHosts`. This automatically:

1. Sets `outboundTrafficPolicy.mode: REGISTRY_ONLY` on istiod (blocks all unlisted egress)
2. Creates a `ServiceEntry` per host allowing HTTPS on port 443

```yaml
spec:
  clusterName: example-cluster
  egress:
    allowedHosts:
    - "*.googleapis.com"
    - "api.github.com"
    - "registry.npmjs.org"
```

Wildcard hosts (e.g. `*.googleapis.com`) use `resolution: NONE`. Specific hosts use `resolution: DNS`.

> **Note:** Requires a `provider-kubernetes` ProviderConfig with the same name as your Helm ProviderConfig.

## Full Example

```yaml
apiVersion: hops.ops.com.ai/v1alpha1
kind: IstioStack
metadata:
  name: istio
  namespace: example-env
spec:
  clusterName: example-cluster
  labels:
    team: platform
  namespace: istio-system
  istiod:
    values:
      pilot:
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
  gateways:
  - name: istio-ingressgateway
    type: LoadBalancer
  - name: istio-egressgateway
    type: ClusterIP
  egress:
    allowedHosts:
    - "*.googleapis.com"
    - "api.github.com"
```

## Staged ambient upgrades

`spec.chartVersion` is the common version of the four Helm releases. Set an
optional `chartVersion` under `base`, `istiod`, `cni` or `ztunnel` to advance or
hold that release independently while the others continue to use the common
version. Component-level version fields are separate from Helm `values` and
`overrideAllValues`.

For example, after advancing the base chart, the control plane can move to the
next minor while CNI and ztunnel remain on the previous minor:

```yaml
spec:
  clusterName: example-cluster
  chartVersion: "1.30.10"
  base:
    chartVersion: "1.31.6"
  istiod:
    chartVersion: "1.31.6"
```

Before updating the IstioStack Configuration or render function package,
inventory the actual deployed chart version of each Helm release. If all four
are running a common version, explicitly pin `spec.chartVersion` to that
running version while the existing package is still installed. Verify the
four releases remain deployed at that version, then update the package.
This avoids an implicit package-default version advance across all four
releases. If their actual versions differ, stop and reconcile the upgrade
plan before changing the package or common pin.

For each single-minor upgrade, change the base version first, wait for the
Helm release and CRDs, then change istiod and verify its readiness and the
existing gateways. Advance CNI and verify the DaemonSet before advancing
ztunnel, then verify the data plane and application traffic. At every step
confirm the target chart version is actually deployed in Helm (e.g. `helm
list`/`helm status`), the managed Release's reconciliation is current, and
the corresponding CRDs or deployment/DaemonSet have completed their rollout
with the expected version. A previous release can still report Ready while
reconciliation is pending. The CNI and ztunnel must stay within the supported
control-plane version skew. Each of these is a separately reconciled desired
state; the composition renders the versions requested and the operator
controls the order and readiness gates. After all four releases reach the
target, set the common version to that value and remove the identical
component overrides in one change.

Before each step follow the upstream [ambient Helm upgrade guide](https://istio.io/latest/docs/ambient/upgrade/helm/),
including Kubernetes and Gateway API compatibility and the Istio precheck.

## Spec Reference

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `clusterName` | string | **required** | Target cluster name, used for provider config |
| `labels` | map | `{}` | Labels merged with defaults on all resources |
| `namespace` | string | `istio-system` | Namespace for all Helm releases |
| `providerConfigRef.name` | string | `<clusterName>` | Helm ProviderConfig name |
| `providerConfigRef.kind` | string | `ProviderConfig` | ProviderConfig or ClusterProviderConfig |
| `chartVersion` | string | package default | Common Helm chart version for base, istiod, CNI and ztunnel |
| `base.chartVersion` | string | `chartVersion` | Override the base Helm chart version |
| `istiod.chartVersion` | string | `chartVersion` | Override the control plane Helm chart version |
| `cni.chartVersion` | string | `chartVersion` | Override the CNI Helm chart version |
| `ztunnel.chartVersion` | string | `chartVersion` | Override the ztunnel Helm chart version |
| `base.values` | object | `{}` | Helm values merged with istio-base defaults |
| `base.overrideAllValues` | object | | Replaces all istio-base defaults |
| `istiod.values` | object | `{}` | Helm values merged with istiod defaults |
| `istiod.overrideAllValues` | object | | Replaces all istiod defaults |
| `gateways` | array | ingress + egress | List of gateway instances |
| `gateways[].name` | string | `istio-ingressgateway` | Gateway name |
| `gateways[].type` | string | `LoadBalancer` | Service type |
| `gateways[].ports` | array | `[]` | Custom port definitions |
| `gateways[].values` | object | `{}` | Per-gateway Helm values |
| `gateways[].overrideAllValues` | object | | Replaces all gateway defaults |
| `egress.allowedHosts` | string[] | `[]` | Hosts to allow egress to (enables REGISTRY_ONLY) |
| `awsLoadBalancerController.enabled` | bool | `false` | Render AWS LBC NLB annotations on `LoadBalancer`-type gateway services |
| `awsLoadBalancerController.scheme` | string | `internet-facing` | NLB scheme (`internet-facing` or `internal`) |
| `awsLoadBalancerController.targetType` | string | `ip` | NLB target type (`ip` or `instance`) |
| `awsLoadBalancerController.crossZoneEnabled` | bool | `true` | Enable NLB cross-zone load balancing |
| `awsLoadBalancerController.additionalAnnotations` | map | `{}` | Extra service annotations merged with defaults |

## AWS Load Balancer Controller Integration

When `awsLoadBalancerController.enabled: true`, the stack adds NLB annotations to every `LoadBalancer`-typed gateway service so the [aws-lbc-stack](../../aws/lbc) provisions an NLB in TCP passthrough mode. TLS terminates inside the gateway pod (Istio), not at the NLB.

```yaml
spec:
  clusterName: example-cluster
  awsLoadBalancerController:
    enabled: true
    scheme: internet-facing   # or internal
```

This stack does NOT install the AWS Load Balancer Controller — install it separately via `aws-lbc-stack`.

## Development

```bash
make render        # Render all examples
make validate      # Validate against XRD schema
make test          # Run unit tests
make e2e           # Run E2E tests
```
