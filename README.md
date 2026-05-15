# Kvizor Self-Hosted Releases

This repo hosts release notes and Helm chart artifacts for the self-hosted edition of [Kvizor](https://kvizor.io).

## Install latest

```bash
helm install kvizor oci://ghcr.io/kvizor-io/charts/kvizor-selfhosted \
  --version <see-latest-release> \
  -n kvizor --create-namespace -f values.yaml
```

See the latest release for the current version and `values.yaml` template.
