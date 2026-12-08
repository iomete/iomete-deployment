# Mirroring IOMETE images to your own registry

If your Kubernetes cluster can't pull from IOMETE's registry, for example in an air-gapped install, copy the IOMETE images into a registry the cluster can reach and point IOMETE at it. The `Makefile` in this directory does the copy.

## What the image lists are

Each `<version>/images.list` names every image the IOMETE data plane Helm chart of that version runs, one per line, pinned by digest:

```
iomete.azurecr.io/iomete/spark:4.1.3-v3@sha256:51683acc...
```

IOMETE generates these lists when it publishes a release, so don't edit them. The digest guarantees you mirror exactly the image that was released, even if a tag is later moved.

The lists cover the images the chart runs with its default values. If you add images through your values, such as extra Spark versions in `docker.additionalSparkVersions` or your own custom images, mirror those yourself. If you install with the IOMETE operator, mirror the operator image too; it isn't in these lists.

## Which version to pick

Use the version of the `iomete-data-plane-enterprise` chart you install or upgrade to. With Helm, it's the `--version` you pass to `helm install` or `helm upgrade`, and `helm list -n <namespace>` shows it for an existing release as `iomete-data-plane-enterprise-<version>`. With the IOMETE operator, use the chart version your operator release installs.

Mirror the new version before you upgrade, since the cluster needs the new images in place when the upgrade starts.

## Requirements

- [skopeo](https://github.com/containers/skopeo/blob/main/install.md) 1.6 or later (the default), or [crane](https://github.com/google/go-containerregistry/blob/main/cmd/crane/README.md).
- `make` and a POSIX shell.
- A machine that can reach both IOMETE's registry and yours. The Makefile copies registry to registry; it doesn't stage images on disk.

Both tools copy registry to registry without a local Docker daemon. They copy every architecture in a multi-arch image and keep its digest, so the mirrored image has the same digest as the one in the list. `docker pull`, `docker tag` and `docker push` can't do that: they keep only your machine's architecture and the pushed image gets a new digest.

## Logging in

Log in to the source registry, the one in the list you picked, and to your target registry. Lists for 4.0.x use `iomete.azurecr.io`, which allows anonymous pulls. Lists from 4.1.0 use `iometerelease.azurecr.io`, which needs the pull credentials IOMETE gives you.

With skopeo:

```shell
skopeo login iometerelease.azurecr.io
skopeo login registry.example.com
```

With crane:

```shell
crane auth login iometerelease.azurecr.io -u <username> -p <password>
crane auth login registry.example.com -u <username> -p <password>
```

crane also uses credentials saved by `docker login`. If an anonymous pull from `iomete.azurecr.io` fails with `UNAUTHORIZED`, an old saved login for that registry is being sent; log out of it and retry.

## Copying the images

Set `VERSION` to the chart version and `TARGET_REPO` to the registry host and path the images should go under. Run it with `DRY_RUN=1` first to print the copy commands without running them:

```shell
make VERSION=4.0.3 TARGET_REPO=registry.example.com/iomete DRY_RUN=1
```

Then run the copy:

```shell
make VERSION=4.0.3 TARGET_REPO=registry.example.com/iomete
```

Each image lands at `<TARGET_REPO>/<name>:<tag>`, for example `registry.example.com/iomete/spark:4.1.3-v3`, with the same digest as in the list. The copy stops at the first image that fails. Running it again is safe: layers already in your registry are skipped.

Other options:

- `TOOL=crane` copies with crane instead of skopeo.
- `COPY_FLAGS` passes extra flags to the copy tool. For a target registry with a self-signed certificate, use `COPY_FLAGS=--dest-cert-dir=/path/to/certs` with skopeo. To allow plain HTTP or skip TLS verification, use `COPY_FLAGS=--dest-tls-verify=false` with skopeo or `COPY_FLAGS=--insecure` with crane.

## Pointing IOMETE at your registry

IOMETE builds each image reference as `<docker.repo>/<name>:<tag>`, so set `docker.repo` to the same value you used for `TARGET_REPO`. If your registry needs credentials, create a `kubernetes.io/dockerconfigjson` Secret and list it in `docker.imagePullSecrets`.

In your Helm values:

```yaml
docker:
  repo: registry.example.com/iomete
  imagePullSecrets:
    - name: my-registry-secret
```

With the IOMETE operator, set the same fields under `spec.docker` in the IOMETE resource.

The chart doesn't copy Secrets between namespaces. Create the pull Secret in the release namespace and in every other namespace IOMETE runs workloads in:

```shell
kubectl create secret docker-registry my-registry-secret \
  --docker-server=registry.example.com \
  --docker-username=<username> \
  --docker-password=<password> \
  -n <namespace>
```
