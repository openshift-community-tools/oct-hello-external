# Hello External (OpenShift Community Tools)

**Community project. Not officially supported by Red Hat.**

Example external OCT module — a minimal OpenShift Console plugin designed to be installed via the storefront's "Add external extension" button, not from the community catalog.

- **Plugin ID:** `oct-hello-external`
- **Image:** `quay.io/openshift-community-tools/oct-hello-external:1.0.0-ocp4.22` (`<semver>-ocp<major.minor>`)
- **Route:** `/community-tools/management/hello-external`
- **Git branch:** `main`

This is **not** part of the Community Tools catalog. It lives in a separate repo and is installed by pasting the `external-tool.yaml` into the storefront's external extension modal.

Validated on OpenShift **4.22** (PatternFly 6).

## What it does

Displays a single page with:
1. A Community disclaimer banner
2. "Hello External!" heading with an explanation of external modules
3. A link to this GitHub repository

## Installing as an external extension

1. Open any Community Tools hub on your cluster (the OCT storefront must be installed)
2. Click **Add external extension**
3. Paste or upload [`external-tool.yaml`](external-tool.yaml)
4. Check the review screen and install: the storefront generates the Namespace, Deployment, Service, NetworkPolicy and ConsolePlugin, and enables the plugin

An external tool is added on one cluster only and isn't reviewed by OCT maintainers; the cluster policy decides whether it is reviewed before install or blocked. See the [OCT extension guide](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#84-tiers-catalog-tools-and-external-tools).

**Remove** disables the plugin and deletes nothing on the cluster; to remove it completely, delete the `oct-hello-external` namespace and the ConsolePlugin `oct-hello-external`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md): setup, `yarn verify`, testing on your own cluster, the project rules and what maintainers do at release.

Do **not** hardcode environment-specific values. See the guide's rule ([8.6](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#86-no-environment-hardcoding)).

## Build

```bash
yarn install
yarn build
```

## Deploy

`deploy/install.yaml` is for cluster-admin manual install. Prefer the storefront "Add external extension" flow. Do not `oc apply` unless asked.
