# Shared configuration

This repository holds the shared CI for the Home Assistant Community Themes theme repositories.

The [`lint.yml`](.github/workflows/lint.yml) workflow runs yamllint on a theme's `themes/` folder. The rules are in [`lint/yamllint.yaml`](lint/yamllint.yaml), and the yamllint version is pinned in [`lint/requirements.txt`](lint/requirements.txt).

A change merged to `main` applies to every theme the next time its workflow runs.

## Use it in a theme

Call the shared workflow from a job in the theme's own workflow:

```yaml
jobs:
  lint:
    uses: home-assistant-community-themes/.github/.github/workflows/lint.yml@main
```

## Run it locally

Clone this repository next to the theme as `.github`, then run these commands from the theme repository:

```bash
pip install -r ../.github/lint/requirements.txt
yamllint -c ../.github/lint/yamllint.yaml themes
```
