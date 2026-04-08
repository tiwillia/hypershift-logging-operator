# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Status

**This repository is DEPRECATED and no longer maintained.** It was the Hypershift Logging Operator, which ran in hosted control plane (HCP) namespaces on management clusters to combine data-plane and control-plane logging configuration for API audit log forwarding.

## Build Commands

This project uses the [openshift/boilerplate](https://github.com/openshift/boilerplate) framework (`golang-osd-operator` convention), which provides most Make targets via `boilerplate/openshift/golang-osd-operator/standard.mk`.

```bash
# Build (default target runs: go-check, go-test, go-build)
make

# Individual targets
make go-build        # Build binary to build/_output/bin/hypershift-logging-operator
make go-test         # Run unit tests (uses envtest for k8s API mocking)
make go-check        # Lint with golangci-lint
make lint            # YAML validation + go-check
make generate        # Regenerate CRDs, deepcopy, openapi, manifests

# Run locally
make run

# Run a single test
go test ./controllers/clusterlogforwardertemplate/... -run TestReconcile -v

# Container targets (run make inside boilerplate backing container)
make container-test
make container-lint
```

## Architecture

The operator manages two flows for forwarding API audit logs from HyperShift hosted clusters to log sinks (e.g., CloudWatch):

### Custom Resources (api/v1alpha1/)

- **ClusterLogForwarderTemplate (CLFT)** — Management-cluster-scoped template. The operator fans it out as `ClusterLogForwarder` (CLF) resources into every HCP namespace.
- **HyperShiftLogForwarder (HLF)** — Guest-cluster-scoped CR (lives in `openshift-logging` namespace inside hosted clusters). The operator translates it into a CLF in the corresponding HCP namespace on the management cluster.

### Controllers (controllers/)

1. **ClusterLogForwarderTemplate** — Watches CLFTs in the operator namespace and `HostedControlPlane` resources. On change, builds a CLF per HCP namespace using `ClusterLogForwarderBuilder`.

2. **HostedCluster** — Watches `HostedCluster` resources on the management cluster. When a hosted cluster becomes ready, it builds a kubeconfig to the guest cluster and starts a **sub-manager** (separate controller-runtime Manager goroutine) containing the HyperShiftLogForwarder and ServiceAccount controllers scoped to that guest cluster.

3. **HyperShiftLogForwarder** — Runs inside per-cluster sub-managers. Watches HLF resources in the guest cluster's `openshift-logging` namespace, validates them (audit-only inputs, `kubeAPIAudit` filters only), and creates/updates CLF resources in the HCP namespace on the management cluster.

4. **ServiceAccount** — Runs inside per-cluster sub-managers. Mints short-lived tokens for the `cloudwatch-audit-exporter` service account in the guest cluster and syncs them into `collector-cloudwatch-credentials` secrets in the HCP namespace.

### Key Packages (pkg/)

- **clusterlogforwarder** — `ClusterLogForwarderBuilder` with a fluent API that constructs CLF specs from either CLFT or HLF sources. Always injects an HTTP receiver input on port 8443 for `kubeAPIAudit` format.
- **constants** — Operator namespace (`openshift-hypershift-logging-operator`), secret names, token refresh interval (30m).
- **hostedcluster** — Utilities for listing HostedControlPlanes, building guest kubeconfigs, and validating kubeconfig validity.

### Multi-Manager Pattern

The operator uses a hierarchical manager pattern: a root manager watches `HostedCluster` and `ClusterLogForwarderTemplate` resources, then spawns per-hosted-cluster sub-managers that connect to guest cluster APIs. Sub-managers are tracked in a `hostedClusters` map and their contexts are cancelled when the hosted cluster is deleted or becomes unready.

## Key Dependencies

- `sigs.k8s.io/controller-runtime` (pinned to v0.12.3 via replace directive)
- `github.com/openshift/cluster-logging-operator` — CLF/logging API types
- `github.com/openshift/hypershift` — HostedCluster/HostedControlPlane API types
- Go 1.19; k8s API libraries pinned to v0.24.2 via replace directives

## Testing

Tests use envtest (kubebuilder test framework). Only two test files exist:
- `controllers/clusterlogforwardertemplate/clusterlogforwardertemplate_controller_test.go`
- `pkg/hostedcluster/hosted_cluster_test.go`

## CI

Prow CI via `.ci-operator.yaml` using the boilerplate builder image (`image-v5.0.1`). PR approval uses Prow `/lgtm` and `/approve` commands based on OWNERS file.
