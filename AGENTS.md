# AGENTS.md — Hello External (OCT extension)

This is **OpenShift Community Tools (OCT)**, a **community project**, not an official Red Hat supported product. Do not describe it as official Red Hat software.

This repository is an **example external module** for the OCT storefront. It demonstrates how to add a ConsolePlugin via the "Add external extension" button (pasting a CommunityTool YAML) rather than from the community catalog.

## How this module fits OCT

This repository is an OCT extension. Build and release it as the guide says: **[Building an OCT extension](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md)** (oct-storefront `docs/extension-standard.md`). When this file and the guide disagree, the guide wins; fix this file. The exception: released identifiers (routes, proxy aliases, ports, Service and ServiceAccount names) stay as they are, even where they differ from the guide's conventions.

- **Shape:** plugin-only. The page runs in the browser with the signed-in user's own permissions; no backend, no companions.
- **Tier: external tool** ([guide, 8.4](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#84-tiers-catalog-tools-and-external-tools)). It is not in the storefront catalog (`catalog/tools/`) or the public catalog API, so there is no catalog pull request. Someone adds it on one cluster with **Add external extension** by pasting or uploading `external-tool.yaml`, a `CommunityTool` with `source: external`. The tile is labelled as added on this cluster; under the default cluster policy the install goes through the review screen, and the policy's `external` setting can also block external tools. Its name and plugin must not be a catalog tool's.
- **Current release model:** the rows in `external-tool.yaml` carry no manifest, so the storefront generates the plugin's install manifests (Namespace, Deployment, Service, NetworkPolicy, ConsolePlugin) and runs the row's image for the cluster's minor. The image therefore serves HTTPS on port 9443 with the certificate at `/var/serving-cert/`, as a random non-root UID. A release is the two public image tags (`<x.y.z>-ocp4.21` and `-ocp4.22`, one build), the `v<x.y.z>` tag, and new rows at the top of `versions` in `external-tool.yaml`. A cluster gets it when someone adds the updated file again: it replaces that cluster's entry for `oct-hello-external`.
- An external tool may also bring its own manifest: inline `deployYAML` (external tools only; the public catalog can't carry it), or a `deployURL` fetched over HTTPS from `raw.githubusercontent.com`, `gitlab.com`, `codeberg.org`, the catalog API's host or hosts the cluster admin allows. This example uses neither.

## Identifiers

| | Value |
| --- | --- |
| Plugin ID / ConsolePlugin / `package.json` `consolePlugin.name` | **`oct-hello-external`** |
| Image | `quay.io/openshift-community-tools/oct-hello-external:1.0.0-ocp4.22` (`<semver>-ocp<major.minor>`) |
| i18n | `plugin__oct-hello-external` |
| Route | `/community-tools/management/hello-external` |

Display name is **Hello External**. No PVC or discovery sidecar.

**Current version:** `1.0.0` (package.json / consolePlugin.version).

## What this plugin owns

A single page at `/community-tools/management/hello-external` that displays:
- A CommunityDisclaimer banner
- "Hello External!" with an explanation that this is an external (non-catalog) module
- A link to the GitHub repository

Uses the signed-in user's console credentials (Console SDK). No extra ServiceAccount.

## External module flow

This plugin is **not** in the storefront catalog. To install it:
1. Open any Community Tools hub → **Add external extension**
2. Paste or upload `external-tool.yaml`
3. Check the review screen, then install: the storefront generates and applies the Namespace, Deployment, Service, NetworkPolicy and ConsolePlugin, then enables the plugin

`external-tool.yaml` in the repository root is the `CommunityTool` definition. Keep it working with **Add external extension**: `spec.consolePlugin` and `spec.href` match `package.json` and `console-extensions.json`, every row's image is a public `<semver>-ocp<minor>` tag, and `spec.security` describes the tool (optional for external tools; without it the review shows "Not declared").

## OpenShift and extension versions

Image tags are **always** `<semver>-ocp<major.minor>` (e.g. `1.0.0-ocp4.22`).

- Git: `main` tracks the newest supported minor (currently **4.22**).
- PatternFly 6 on 4.22; do not mix PF majors on one branch.

## Navigation

This plugin **does not** register the Community Tools section or hubs. Open from the storefront after adding the external extension.

## No environment-specific hardcoding

Never bake in lab hostnames, StorageClasses, networks, or similar. See the guide's rule ([8.6](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#86-no-environment-hardcoding)).

## PatternFly 6

Import from `@patternfly/react-core` ^6. Do **not** import PatternFly CSS. Prefix new CSS `he-`. Include `CommunityDisclaimer`.

## Verify

```bash
yarn install
yarn verify   # ts-check, check-i18n, check-repo, build (same as CI)
```

`yarn check-i18n --fix` adds missing translation keys. Contributor workflow and the maintainer-only release steps: [CONTRIBUTING.md](CONTRIBUTING.md).

Do not `oc apply` or push images unless asked.
