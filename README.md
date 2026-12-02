# KilnVM Sync Lab & Image

GitHub Action to sync declarative `kiln.yaml` interactive CLI labs and public container image tags directly to [KilnVM](https://kilnvm.dev/) on release tags or docs commits.

## Usage

### Sync `kiln.yaml` on push to `main`

```yaml
name: Sync KilnVM Lab

on:
  push:
    branches: [main]
    paths: ["kiln.yaml"]

jobs:
  sync-lab:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: kilnvm/sync-action@v1
        with:
          api-key: ${{ secrets.KILNVM_API_KEY }}
          project-id: proj_your_project_id
          kiln-yaml: kiln.yaml
```

### Rebuild custom container image + sync lab on release tags

```yaml
- uses: kilnvm/sync-action@v1
  id: kilnvm
  with:
    api-key: ${{ secrets.KILNVM_API_KEY }}
    project-id: proj_your_project_id
    public-image: ghcr.io/your-org/your-cli:${{ github.ref_name }}
    kiln-yaml: kiln.yaml
```

## Inputs & Outputs

| Name | Type | Description |
| :--- | :--- | :--- |
| `api-key` | Input (required) | Scoped KilnVM Bearer API key (`kvm_live_...`) from Dashboard -> API Keys |
| `project-id` | Input (required) | Target KilnVM project ID (`proj_...`) |
| `kiln-yaml` | Input (optional) | Path to declarative `kiln.yaml` file |
| `public-image` | Input (optional) | Public OCI image reference (e.g. `ghcr.io/org/cli:v1.0.0`) |
| `api-base` | Input (optional) | Control API base URL (defaults to `https://api.kilnvm.dev`) |
| `lab-url` | Output | Published interactive lab URL (`https://kilnvm.dev/lab/<slug>`) |
| `lab-slug` | Output | Published interactive lab slug |
| `image-request-id` | Output | Created custom image build request ID (`imgreq_...`) |

Full documentation: https://kilnvm.dev/docs
