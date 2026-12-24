# Ummon Helm Charts

A collection of Helm charts for self-hosted and home-lab applications, maintained by [ummon](https://github.com/ummon-v).

## Available charts

| Chart | Description |
|-------|-------------|
| [evcc](charts/evcc) | Electric vehicle charge controller with PV integration ([evcc.io](https://evcc.io/)) |

## Usage

Install from the OCI registry or directly from source.

### Install from the OCI registry

```bash
helm install my-release oci://ghcr.io/ummon-v/charts/evcc \
  --namespace <namespace> --create-namespace \
  -f my-values.yaml
```

Charts are published by the [release workflow](.github/workflows/release.yml), dispatched manually from the Actions tab; it derives the next version from conventional commits since the last tag (or the current chart version when no tag exists yet). Pin a chart version with `--version <x.y.z>`.

### Install from source

```bash
git clone https://github.com/ummon-v/helm-charts.git
cd helm-charts

helm install my-release charts/<chart-name> \
  --namespace <namespace> --create-namespace \
  -f my-values.yaml
```

### Upgrade

```bash
helm upgrade my-release charts/<chart-name> \
  --namespace <namespace> \
  -f my-values.yaml
```

### Uninstall

```bash
helm uninstall my-release --namespace <namespace>
```

## Configuration

Each chart ships with a `values.yaml` documenting all configurable options, plus a generated `README.md` describing every value. Review the per-chart README before deploying:

- [charts/evcc/README.md](charts/evcc/README.md)

## Requirements

- [Helm](https://helm.sh/) 4+
- A Kubernetes cluster (see each chart's `kubeVersion` for minimum supported version)

## Contributing

Issues and pull requests are welcome on [GitHub](https://github.com/ummon-v/helm-charts).

When contributing a change to a chart:

1. Bump `appVersion` if the upstream application version changed. The chart `version` is derived from conventional commits and bumped by the [release workflow](.github/workflows/release.yml), not by hand.
2. Regenerate the chart README with [helm-docs](https://github.com/norwoodj/helm-docs):
   ```bash
   helm-docs --chart-search-root=charts
   ```
3. Run `helm lint charts/<chart-name>` before submitting.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
