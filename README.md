# Ummon Helm Charts

A collection of Helm charts for self-hosted and home-lab applications, maintained by [ummon](https://codeberg.org/ummon).

## Available charts

| Chart | Description |
|-------|-------------|
| [evcc](charts/evcc) | Electric vehicle charge controller with PV integration ([evcc.io](https://evcc.io/)) |

## Usage

Add the chart repository (once published) or install directly from source.

### Install from source

```bash
git clone https://codeberg.org/ummon/helm-charts.git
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

Issues and pull requests are welcome on [Codeberg](https://codeberg.org/ummon/helm-charts).

When contributing a change to a chart:

1. Bump the chart `version` in `Chart.yaml` following [semver](https://semver.org/).
2. Bump `appVersion` if the upstream application version changed.
3. Regenerate the chart README with [helm-docs](https://github.com/norwoodj/helm-docs):
   ```bash
   helm-docs --chart-search-root=charts
   ```
4. Run `helm lint charts/<chart-name>` before submitting.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
