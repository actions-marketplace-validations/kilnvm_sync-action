# KilnVM Sync Lab & Image

GitHub Action (`kilnvm/sync-action@v1`) that keeps interactive browser CLI labs and custom container environments in sync with your git repository.

Point the action at a declarative `kiln.yaml` file and/or a public container image tag (`ghcr.io/...`, Docker Hub) so every release tag or docs merge updates your live interactive walkthrough (`https://kilnvm.dev/lab/<slug>`) automatically.

- Live published example created from `kiln.yaml`: https://kilnvm.dev/lab/atlas-schema-migrations
- Browse all live labs: https://kilnvm.dev/examples
- Full `kiln.yaml` and Action docs: https://kilnvm.dev/docs

## What a `kiln.yaml` Lab Looks Like

Each `kiln.yaml` declares the sandbox container image, starter files written to `/workspace`, and step-by-step exercises verified live inside the microVM via `check_cmd`:

```yaml
slug: mycli-quickstart
title: MyCLI Quickstart
description: Validate configs and test migrations inside an isolated workspace.
image: ghcr.io/your-org/mycli:v1.2.0
egress_allowlist: []
workspace_files:
  config.yaml: |
    mode: strict
    retries: 3
steps:
  - id: validate-config
    title: Validate starter configuration
    instructions_md: |
      Run `mycli check config.yaml > /workspace/report.txt` inside the terminal.
    hint: "Run mycli check config.yaml and redirect output to /workspace/report.txt."
    solution: "mycli check config.yaml > /workspace/report.txt"
    check_cmd: "test -s /workspace/report.txt && grep -q 'ok' /workspace/report.txt"
```

## Setup (2 Minutes)

1. Open https://kilnvm.dev/dashboard, select your project, and copy its **Project ID** (`proj_<24hex>`).
2. Under **API Keys**, create a scoped Bearer key (`kvm_live_...`).
3. In your GitHub repository settings (**Settings -> Secrets and variables -> Actions**), store the key as `KILNVM_API_KEY`. The action automatically calls `::add-mask::` so keys never appear in workflow logs.

## Workflow Examples

### Sync `kiln.yaml` on docs changes and log the live lab URL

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
        id: kilnvm
        with:
          api-key: ${{ secrets.KILNVM_API_KEY }}
          project-id: proj_your_project_id
          kiln-yaml: kiln.yaml
      - name: Print published lab link
        run: |
          echo "Published lab: ${{ steps.kilnvm.outputs.lab-url }}" >> "$GITHUB_STEP_SUMMARY"
```

### Rebuild sandbox image and sync lab on release tags

```yaml
name: Release CLI Sandbox

on:
  push:
    tags: ["v*"]

jobs:
  release-sandbox:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: kilnvm/sync-action@v1
        id: kilnvm
        with:
          api-key: ${{ secrets.KILNVM_API_KEY }}
          project-id: proj_your_project_id
          public-image: ghcr.io/your-org/your-cli:${{ github.ref_name }}
          kiln-yaml: kiln.yaml
```

At least one of `kiln-yaml` or `public-image` must be supplied.

## Inputs & Outputs

### Inputs

| Name | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `api-key` | Yes | None | Scoped KilnVM Bearer API key (`kvm_live_...`) from Dashboard -> API Keys. |
| `project-id` | Yes | None | Target KilnVM project ID matching `proj_<24hex>`. |
| `kiln-yaml` | No | `""` | Path to declarative `kiln.yaml` lab file to validate and publish. |
| `public-image` | No | `""` | Public OCI image reference (for example `ghcr.io/org/cli:v1.0.0`) to rebuild. |
| `api-base` | No | `"https://api.kilnvm.dev"` | Control API base URL. |

### Outputs

| Name | Description |
| :--- | :--- |
| `lab-url` | Published interactive lab URL (`https://kilnvm.dev/lab/<slug>`), when `kiln-yaml` is provided. |
| `lab-slug` | Published interactive lab slug, when `kiln-yaml` is provided. |
| `image-request-id` | Created custom image build request ID (`imgreq_...`), when `public-image` is provided. |

## Free Tier & Isolation

Labs run in non-root (`uid=1000`) `linux/amd64` microVMs with outbound network egress disabled by default (`egress_allowlist: []`). KilnVM's Free forever tier includes 300 sessions per month, 2 concurrent sandboxes, and 1 custom Dockerfile environment with no credit card required ([kilnvm.dev/#pricing](https://kilnvm.dev/#pricing)).

## License

MIT ([./LICENSE](./LICENSE))
