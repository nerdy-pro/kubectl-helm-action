# kubectl-helm-action

Run Helm and kubectl commands in a GitHub Actions Docker step on Linux amd64 or arm64.
The image includes Helm v4.3.1, kubectl v1.36.8 and Mike Farah's yq v4.40.5.
The Docker build verifies each download's SHA-256 checksum and prints its version.

| Cluster | Kubernetes API observed on 2026-12-27 |
| --- | --- |
| `twc-nerdy-cluster` | `v1.37.4+k0s` |
| `twc-nerdy-prorucluster` | `v1.37.4+k0s` |

The DigitalOcean cluster `do-fra1-nerdy-pro-cluster` was retired.
kubectl v1.36 supports API servers from Kubernetes 1.35 through 1.37.
Helm v4.3 supports Kubernetes 1.34 through 1.37.
Verify the server versions again before publishing.
[Helm support policy](https://helm.sh/docs/topics/version_skew/) ·
[Kubernetes version skew policy](https://kubernetes.io/releases/version-skew-policy/#kubectl)

## Usage

Set `with.args` to a trusted shell program, using a folded YAML scalar for a
single command or a literal scalar for several commands. The action passes
that program to `sh -e` and reports the resulting shell status. In a pipeline,
the final command determines the status. Pass untrusted values through
environment variables and quote their expansions inside the program.

```yaml
- name: Deploy
  uses: nerdy-pro/kubectl-helm-action@<reviewed-full-commit-sha>
  with:
    args: >-
      helm upgrade --install app ./chart
      --kubeconfig=config.yaml -n app --create-namespace
      --wait=watcher --timeout 5m --rollback-on-failure
```

The action leaves readiness, timeout and rollback policy to the caller.
`--wait=watcher` waits for supported resource readiness and needs the
corresponding read and watch permissions. Choose an explicit `--timeout`
that covers image pulls and readiness. Use `--wait-for-jobs` when ordinary
Jobs must finish before the deployment succeeds. The action does not check
cert-manager certificate issuance or application-specific health by itself.

`--rollback-on-failure` can restore a previous Helm revision after an
unsuccessful upgrade. It cannot undo external side effects such as schema
or data migrations, changes by operators, or hook effects. Review those
separately before deploying and plan how to recover them. For a first
install there is no previous revision to restore. When upgrading an existing
Helm 3 release, review the
[Helm 4 upgrade guidance](https://helm.sh/docs/overview/#upgrading-to-helm-4),
including resource ownership. First installs default to server-side apply.
Existing Helm 3 releases default to their previous client-side apply method.
Validate upgrades against existing release history in isolation. Reverting the action SHA changes the
tools for future runs. It does not roll back a release or its data.

## Verify and roll out

Run `tests/smoke.sh` with Docker and kind. It uses a disposable
cluster and kubeconfig and verifies quoted and multiline inputs, the exact
failure status, first install, an upgrade with no rollout, an image upgrade
and the rollback after a failed image pull. It also checks YAML parsing with yq.
In a separate namespace, the previous image installs a release with Helm 3.13.3.
Helm 4 then upgrades it and rolls back to revision 1. The test checks the
Deployment UID, Helm ownership metadata, running image and release history.
Set `KIND` to the kind binary path. To rehearse the current Timeweb API
minor version, run the smoke test with kind v0.33.0 and its Kubernetes 1.37
node image.

```sh
KIND_NODE_IMAGE=kindest/node:v1.37.0@sha256:a1ed56cfb0e7b93589bdf97c8cd566405a265939e3620fc4f5de89adff580ae5 \
  bash tests/smoke.sh
```

1. Publish the reviewed candidate commit on a separate release ref. Use the
   complete candidate commit SHA after the candidate passes CI.
2. Update validation and deployment workflow pins together for each
   consuming repository. Inspect its rendered resources and validate the
   upgrade against the target Kubernetes version before enabling deployment.
3. Record the previous reviewed action SHA for each consumer. Check its
   Kubernetes compatibility before restoring that pin. Follow the
   consumer's release recovery procedure to restore deployed workloads.
