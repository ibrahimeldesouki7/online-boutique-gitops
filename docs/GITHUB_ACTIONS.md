# GitHub Actions configuration

Workflow: [update-dev-image.yml](../.github/workflows/update-dev-image.yml)

The workflow receives an `image-updated` repository_dispatch event from the Online Boutique application repository, updates `overlays/dev/kustomization.yaml` with the immutable image URI and tag, validates the rendered Kustomize output, and commits the change to `master`.

It also supports a manual workflow_dispatch with `image_alias`, `image_uri`, and `image_tag` inputs. The workflow uses the repository's built-in `GITHUB_TOKEN` with contents write permission; no separate GitOps push credential is required in this repository.
