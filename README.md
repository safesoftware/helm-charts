# Official Safe Software Helm Charts

This repository houses the helm charts for deploying FME Flow and the FME Flow Remote Engine Service. The remainder of this readme is focussed on the FME Flow Helm chart. To see the readme for the Remote Engine Service, see its [Readme](./README-RemoteEngine.md)

## Important Notice: Bitnami PostgreSQL Chart Changes (August 28, 2025)

Note: Applies only to Helm chart versions < 2.5.0. From 2.5.0+, we use the official PostgreSQL image (no Bitnami dependency).

**Bitnami is making changes to their PostgreSQL Helm chart and container images, scheduled for August 28, 2025.** After this date, only the latest PostgreSQL image tag will be available on Docker Hub, and older tags will be removed. This will impact users who rely on specific image tags for PostgreSQL.

**What you need to do:**

1. **Switch to the legacy image repository:**
   - Set the image repository to `bitnamilegacy/postgresql` to continue using older tags.
2. **Allow image substitutions:**
   - The Bitnami chart will block deployment with image substitutions unless you set `global.security.allowInsecureImages=true`.

You can do both in one command:

```
helm install ... \
  --set postgresql.image.repository=bitnamilegacy/postgresql \
  --set global.security.allowInsecureImages=true \
  ...
```

Or in your `values.yaml`:

```yaml
global:
  security:
    allowInsecureImages: true
postgresql:
  image:
    repository: bitnamilegacy/postgresql
```

If you do not make these changes, your deployments may fail to pull or start the required PostgreSQL image after August 28, 2025.

For more details, see the [Bitnami announcement](https://github.com/bitnami/containers/issues/83267), [bitnamilegacy Docker Hub](https://hub.docker.com/r/bitnamilegacy/postgresql), and [Bitnami chart image verification documentation](https://github.com/bitnami/charts/issues/30850).

## Helm Chart Rename

Starting with FME Flow 2024.0, the helm chart has been renamed from having separate charts for each major release (e.g., `safesoftware/fmeserver-2023-1`, `safesoftware/fmeserver-2023-2`, etc) to having a single chart `safesoftware/fmeflow`.

This change is being made to make this repo less complex with so many versions of the chart. The new `fmeflow` chart will be made compatible with versions of FME Flow moving forward starting with 2024.0. If there are changes we need to make that will break backwards compatibility, we will increment the major version of this chart and will provide guidance to users on which versions of the chart to use with which versions of FME Flow. These types of changes should be very infrequent.

Along with the rename of the chart itself, everything in the chart has been renamed from `fmeserver` to `fmeflow`, including values specified in the values.yaml file.   
**Ensure that you update any existing values.yaml files you have to the new parameter names.**

Deploying with versions prior to 2024.0 should still use the old `fmeserver-<version>` charts.

## Helm Chart Versioning

The chart's major version is **not** tied to a specific FME Flow release. It follows [semantic versioning](#semantic-versioning): the major version increments on any backward-incompatible change, either a new minimum FME Flow requirement or a change that breaks an in-place `helm upgrade` of an existing deployment.

| Chart major | Compatible FME Flow versions | Why it's a major version |
|-------------|------------------------------|--------------------------|
| 1 | 2024.0 | Original chart. |
| 2 | 2024.1+ | Deployment changes required by FME Flow 2024.1 that are not backwards compatible with 2024.0. |
| 3 | 2024.1+ | Each engine Deployment gained a unique selector label. A Deployment's `spec.selector` is immutable, so upgrading an existing install requires deleting and recreating the engine deployments (see [Upgrade Notes](#upgrade-notes)). Not tied to an FME Flow version. |

Because compatibility is not always keyed to the latest chart, pick the chart major that matches your FME Flow version (and your tolerance for the upgrade steps noted above), for example:

<b>2024.0</b>: `helm install --version 1 ...`<br>
<b>2024.1+</b>: `helm install ...` or `helm install --version 3 ...` <br>

You can view all versions of the helm chart by running the command `helm search repo fmeflow --versions` after adding the repository. It is a good idea to make your deployments reproducible to pin an exact version of the helm chart when deploying and use the same version for any helm operations you need to perform on that deployment. You can pin a helm chart version with the `--version` flag. For example, `helm install --version 2.0.4 ...`

## Prerequisites

To add the Safe Software charts repository:  
`helm repo add safesoftware https://safesoftware.github.io/helm-charts/`

## Installing the Chart

To quickly get started, find the latest docker image tag for FME Flow [on Docker Hub](https://hub.docker.com/r/safesoftware/fmeflow-core/tags?name=2025.0). It is recommended to use a date-stamped tag from this list. For example: `2025.0-20250303`.

Then run the command specifying the docker tag found above:
`helm install fmeflow safesoftware/fmeflow --set fmeflow.image.tag=<docker_tag>`

See all available parameters below.

For more information see the [documentation](https://docs.safe.com/fme/html/FME_Server_Documentation/AdminGuide/Kubernetes/Kubernetes-Deploying-Intro.htm) and our [FME Community landing page for Kubernetes](https://community.safe.com/s/article/Getting-Started-with-FME-Server-and-Kubernetes).

## Ingress Migration Notes

This chart now targets the official [NGINX Ingress Controller](https://docs.nginx.com/nginx-ingress-controller/), see [Community Ingress NGINX retirement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/).

If you are migrating from previous chart versions that used community `ingress-nginx`, update your values as follows:

1. Keep `deployment.useHostnameIngress=true` when using the official NGINX Ingress Controller.
2. Set `deployment.hostname` to a DNS hostname (for example `fmeflow.example.com`). Do not use an IP address with hostname-based ingress.
3. Replace old `nginx.ingress.kubernetes.io/*` annotations with `nginx.org/*` annotations.
4. Sticky session defaults were removed. If your deployment depended on sticky sessions, configure an alternative strategy outside these chart defaults.
5. If `deployment.disableTLS=false`, set `deployment.tlsSecretName` to use your own certificate, or leave it empty to use the chart-managed self-signed secret.

## Upgrade Notes

### 3.0.0 — Engine deployment selector change

Each engine deployment now carries a unique `safe.k8s.fmeflow.engine-group: <group-name>` label on its metadata, `spec.selector.matchLabels`, and pod template. This lets per-group KEDA `ScaledObject`s / HPAs target a single engine deployment instead of matching all engines through the shared `safe.k8s.fmeflow.component: engine` selector (fixing the `AmbiguousSelector` warning).

Because a Deployment's `spec.selector` is immutable, `helm upgrade` from an earlier chart version will fail for existing engine deployments with an error like:

```
The Deployment "engine-<name>" is invalid: spec.selector: field is immutable
```

To upgrade, delete the existing engine deployments first (this causes engine downtime), then run the upgrade so they are recreated with the new selector:

```
kubectl delete deployment -l safe.k8s.fmeflow.component=engine
helm upgrade <release> safesoftware/fmeflow ...
```

Fresh installs are unaffected.

### In-place upgrades

The chart supports in-place `helm upgrade` between minor versions of FME Flow. The database and data volume are kept, so the deployment keeps its configuration, repositories and history.

Supported:

* `2026.4.0` to `2026.4.1`
* `2026.4.1` to `2026.4.2.1`

Not supported:

* `2026.4.1` to `2027.1.0`

Set `fmeflow.image.tag` to the new build and run `helm upgrade` with a `--timeout`:

```
helm upgrade <release> safesoftware/fmeflow --set fmeflow.image.tag=<new build> --timeout 35m ...
```

Helm's default timeout is 5 minutes, which is less than the engines alone can take to finish their jobs. If it expires part way through, the upgrade fails and leaves the engines, or all of FME Flow, scaled to zero. Set it a few minutes above `deployment.upgrade.timeoutSeconds` (30 minutes by default).

With Helm older than 3.19, also pass `--atomic` (see [Upgrade with `--atomic`](#upgrade-with---atomic)). Without it, a timeout while the engines are still finishing their jobs fails the upgrade, but Core is scaled to zero shortly afterwards anyway.

The chart does not check that the two versions are a supported pair, so confirm that yourself before starting.

FME Flow does not support running different versions of its components at the same time, and Kubernetes does exactly that by default: StatefulSets replace one pod at a time, and Deployments start new pods alongside old ones. So on a version change the chart takes the whole deployment down before bringing any of it back. A `pre-upgrade` hook scales every engine deployment to zero and waits for the engines to finish their current jobs, which can take up to `fmeflow.engines.terminationGracePeriodSeconds` (300s by default). It then scales the Core, Queue and Websocket StatefulSets to zero and waits for those pods to go. Helm applies the new manifests and restores the replica counts, and every component starts on the new build together. **Expect an outage for the duration.**

If an autoscaler such as KEDA manages an engine deployment, pause it before upgrading (for KEDA, annotate the `ScaledObject` with `autoscaling.keda.sh/paused: "true"`) and unpause it afterwards. Otherwise it scales the engines back up while they drain, and the upgrade stops, normally before Core is touched.

The database keeps running throughout. It is versioned by `postgresql.image.tag` rather than by FME Flow, and its data is left in place.

Chart-only upgrades are unaffected. The hook compares the target image tag against the `safe.k8s.fmeflow.build` label on the running pods, and does nothing when they already match.

#### Multiple Cores

With `deployment.numCores` above 1, the Core and Queue StatefulSets also use `updateStrategy: OnDelete` with a `post-upgrade` hook that replaces any out-of-date pods in a single request. This covers chart-only changes, where Kubernetes would otherwise roll the pods one at a time and briefly run two versions. The hook waits for the replacements to become ready, so `helm upgrade --wait` still blocks until the deployment is back up. At the default single Core there is nothing to overlap, and none of this applies.

Engine deployments use `strategy: Recreate` for the same reason, at any Core count. Every engine stops before a replacement starts, so any change to the engine pod template costs a full engine outage rather than a rolling one, including a chart-only edit. Engines finish their in-flight job first, so this can take up to `fmeflow.engines.terminationGracePeriodSeconds` (300s by default).

To opt out of any of this, set `deployment.upgrade.drainOnVersionChange=false`, `deployment.upgrade.batched=false`, or `deployment.upgrade.engineStrategy=RollingUpdate`.

#### Upgrade with `--atomic`

Because a version upgrade takes the whole deployment down and back up, an upgrade that fails part way through leaves it down. Use `--atomic`:

```
helm upgrade <release> safesoftware/fmeflow --atomic --timeout 35m ...
```

Helm then rolls the release back automatically if anything fails. Hitting the timeout also triggers a rollback, so keep it well above the time a normal upgrade takes.

#### Recovering from a failed upgrade

If you did not use `--atomic`, roll the release back yourself. Find the last revision that was working before the upgrade began, and roll back to it by number:

```
helm history <release>
helm rollback <release> <revision>
```

Always give the revision. Without one, Helm rolls back to the previous revision, which is the failed upgrade if you have already retried it once.

Rolling back is safe at any point in an upgrade. A minor upgrade does not change the database schema and leaves the data in place, so there is nothing to unwind.

Do not assume a failed upgrade left the old version running. Helm applies resources one at a time and does not roll back on its own, so whatever it applied before the failure is on the new build, while the resource that failed stays at zero replicas. If that resource is the Core, FME Flow serves nothing until you act. If the upgrade failed before Helm applied anything, `kubectl logs job/fmeflow-version-drain` shows what the drain had already scaled down.

Rolling forward works too: fix the cause and re-run `helm upgrade`.

## Configuration

The following table lists the configurable parameters of the FME Flow helm chart and their default values.

|      Parameter      |               Description             |                    Default                |
|---------------------|---------------------------------------|-------------------------------------------|
| `fmeflow.image.tag` | The docker image tag to use. |  `Nil` You must provide a tag. You can find available tags [here](https://hub.docker.com/r/safesoftware/fmeflow-core/tags?page=1&name=2025.0&ordering=last_updated). |
| `fmeflow.image.pullPolicy` | Image pull policy. IfNotPresent means that the image is pulled only if it is not already present on the node. If this is changed to "Always", then the node will always try to pull to make sure it has the latest version of that tag. | `IfNotPresent` |
| `fmeflow.image.pullSecrets` | List of existing secrets to use for pulling images from private registries. Example: `["my-registry-secret"]` See [documentation](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/) for more details | `[]` |
| `fmeflow.image.registry` | Default Docker registry for all FME Flow images. Can be overridden per image (see below). | `docker.io` |
| `fmeflow.image.namespace` | Default Docker registry namespace for all FME Flow images. Can be overridden per image (see below). | `safesoftware` |
| `fmeflow.image.core.name` | Name of the FME Flow Core image | `fmeflow-core` |
| `fmeflow.image.core.registry` | Override the Docker registry for the Core image only. Falls back to `fmeflow.image.registry` if not set. | `Nil` |
| `fmeflow.image.core.namespace` | Override the Docker registry namespace for the Core image only. Falls back to `fmeflow.image.namespace` if not set. | `Nil` |
| `fmeflow.image.web.name` | Name of the FME Flow Web image | `fmeflow-web` |
| `fmeflow.image.web.registry` | Override the Docker registry for the Web image only. | `Nil` |
| `fmeflow.image.web.namespace` | Override the Docker registry namespace for the Web image only. | `Nil` |
| `fmeflow.image.queue.name` | Name of the FME Flow Queue image | `fmeflow-queue` |
| `fmeflow.image.queue.registry` | Override the Docker registry for the Queue image only. | `Nil` |
| `fmeflow.image.queue.namespace` | Override the Docker registry namespace for the Queue image only. | `Nil` |
| `fmeflow.image.utilityengine.name` | Name of the FME Flow Engine image to use for the utility engine | `fmeflow-engine` |
| `fmeflow.image.utilityengine.registry` | Override the Docker registry for the Utility Engine image only. | `Nil` |
| `fmeflow.image.utilityengine.namespace` | Override the Docker registry namespace for the Utility Engine image only. | `Nil` |
| `fmeflow.image.deploymenttester.name` | Name of the FME Flow Deployment Tester image | `fmeflow-deployment-tester` |
| `fmeflow.image.deploymenttester.registry` | Override the Docker registry for the Deployment Tester image only. | `Nil` |
| `fmeflow.image.deploymenttester.namespace` | Override the Docker registry namespace for the Deployment Tester image only. | `Nil` |
| `fmeflow.debugLevel` | Set the verbosity of the FME Flow Core logs. Can be set to NONE, LOW, MEDIUM, HIGH or SUPER_VERBOSE. | `NONE` |
| `deployment.hostname` | FME Flow hostname | `localhost` |
| `deployment.port` | FME Flow port | `443` |
| `deployment.serviceUrlMode` | Controls how the Core container manages FME Flow's service URLs (Data Download, job results, etc.). `ingress` derives service URLs from `deployment.hostname` (default behavior). `internal` forces service URLs to the internal Kubernetes service `http://fmeflowweb:8080` — use when the ingress hostname is not resolvable from inside the cluster; job submission works but Data Download URLs are not browser-reachable. `unmanaged` disables dynamic service URL configuration so URLs set in the FME Flow Web UI persist across pod restarts. **Requires FME Flow 2026.3 or newer** | `ingress` |
| `deployment.tlsSecretName` | Custom TLS certificate, see [documentation](http://docs.safe.com/fme/2021.0/html/FME_Server_Documentation/AdminGuide/Kubernetes/Kubernetes-Deploying-with-Custom-Certificate.htm) for more details. If not set, the chart will use a self-signed secret named `<release>-fmeflow-tls-selfsigned`. | `Nil` |
| `deployment.certManager.issuerName` | Cert Manager issuer name, see [documentation](http://docs.safe.com/fme/2021.0/html/FME_Server_Documentation/AdminGuide/Kubernetes/Kubernetes-Deploying-with-Custom-Certificate.htm) for more details | `Nil` |
| `deployment.certManager.issuerType` | Can be `cluster` or `namespace`, ignored if no issuerName is provided. See [documentation](http://docs.safe.com/fme/2021.0/html/FME_Server_Documentation/AdminGuide/Kubernetes/Kubernetes-Deploying-with-Custom-Certificate.htm) for more details | `cluster` |
| `deployment.numCores` | Number of cores to launch. Multi-core only works in a multi-host cluster with ReadWriteMany storage | `1` |
| `deployment.upgrade.batched` | Replace all Core and Queue pods together on `helm upgrade` instead of letting Kubernetes roll them one at a time. FME Flow does not support Cores of different versions running simultaneously. Has no effect when `deployment.numCores` is `1`. See [In-place upgrades](#in-place-upgrades) | `true` |
| `deployment.upgrade.timeoutSeconds` | How long the upgrade hook waits for the replaced pods to become ready before failing the release | `1800` |
| `deployment.upgrade.image.registry` | Registry for the upgrade hook image | `docker.io` |
| `deployment.upgrade.image.repository` | Repository for the upgrade hook image. Needs only a shell and `curl` | `curlimages/curl` |
| `deployment.upgrade.image.tag` | Tag for the upgrade hook image | `8.20.0` |
| `deployment.upgrade.image.pullPolicy` | Pull policy for the upgrade hook image | `IfNotPresent` |
| `deployment.upgrade.resources` | Resource requests for the upgrade hook job | `32Mi` / `50m` |
| `deployment.upgrade.engineStrategy` | Deployment strategy for the engine deployments. `Recreate` takes every engine down before starting any replacement, so two engine builds never run at once. `RollingUpdate` is Kubernetes' default and keeps some engines serving but briefly mixes builds. Note `Recreate` means any change to the engine pod template costs a full engine outage, including chart-only edits | `Recreate` |
| `deployment.upgrade.jobTtlSecondsAfterFinished` | Seconds after an upgrade hook job finishes before Kubernetes deletes it and its pod. Helm does not remove hook resources on `helm uninstall`, so without this the completed jobs stay in the namespace. Set to `null` to keep them indefinitely; `0` deletes immediately and loses the log | `86400` |
| `deployment.upgrade.drainOnVersionChange` | Scale every engine group, then Core, Queue and Websocket, to zero before applying a version change, so no component ever runs against another component on a different build. Only triggers on a real image-tag change; chart-only upgrades are unaffected. See [In-place upgrades](#in-place-upgrades) | `true` |
| `deployment.startAsRoot` | Starts core container as root and grants the fmeflow user access to the file system. | `false` |
| `deployment.useHostnameIngress` | Configures the ingress to route traffic to FME Flow only if the request host matches `deployment.hostname`. When using official NGINX Ingress Controller, setting this to `false` is unsupported. | `true` |
| `deployment.ingress.useNginxMergeable` | Enables NGINX mergeable ingress resources (master/minion) when `deployment.useHostnameIngress=true`. Set this to `false` to disable mergeable mode or when using an ingress controller other than official NGINX. | `true` |
| `deployment.deployPostgresql` | Deploy a Postgresql Database for FME Flow to use. Set this to `false` if you have an existing database you would like FME Flow to connect to. | `true` |
| `deployment.disableTLS` | Set this to `true` if you would like to disable TLS on the ingress. This is not recommended. | `false` |
| `deployment.automountServiceAccountToken` | Set this to `true` if you would like to automatically mount the service token for the namespace. See [documentation](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#opt-out-of-api-credential-automounting) for more details. | `false` |
| `resources.core` | [Core CPU/Memory resource requests/limits](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/) | Memory: `1.5Gi`, CPU: `200m` |
| `resources.web` | [Web CPU/Memory resource requests/limits](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/) | Memory: `1Gi`, CPU: `200m` |
| `resources.queue` | [Queue CPU/Memory resource requests/limits](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/) | Memory: `128Mi`, CPU: `100m` |
| `resources.websocket` | [Websocket CPU/Memory resource requests/limits](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/) | Memory: `256Mi`, CPU: `100m` |
| `resources.fmeutility` | [FMEUtility CPU/Memory resource requests/limits](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/) | Memory: `1.5Gi`, CPU: `200m`|
| `resources.dbinit` | [dbinit CPU/Memory resource requests/limits](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/) | Memory: `128Mi`, CPU: `100m` |
| `storage.reclaimPolicy` | [Volume Reclaim Policy](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#reclaim-policy). Only required if useHostDir is enabled. | `Delete` |
| `storage.useHostDir` | Allows to map data and database volumes to a directory on a node. Requires path parameters. | `false` |
| `storage.postgresql.class` | Storage class for PostgreSQL data. Ignored if host dir mapping is used. | `Nil` |
| `storage.postgresql.size` | PostgreSQL volume size | `1Gi` |
| `storage.postgresql.path` | Absolute path where database data should be stored on host. Only required if useHostDir is enabled. | `Nil` |
| `storage.postgresql.volumePath` | Optional subdirectory inside the persistent volume to mount for PostgreSQL data when using PVCs. Leave empty to mount the volume root, or specify a folder like "pgdata" to mount a subdirectory within the volume. See [documentation](https://kubernetes.io/docs/concepts/storage/volumes/#using-subpath) for more details. | `""` |
| `storage.fmeflow.accessMode` | Access mode for FME Flow data storage class. | `ReadWriteOnce` |
| `storage.fmeflow.class` | Storage class for FME Flow data. Ignored if host dir mapping is used. | `Nil` |
| `storage.fmeflow.size` | FME Flow data volume size | `10Gi` |
| `storage.fmeflow.path` | Absolute path where FME Flow data should be stored on host. Only required if useHostDir is enabled. | `Nil` |
| `storage.fmeflow.volumePath` | Optional subdirectory inside the persistent volume to mount for FME Flow data when using PVCs. Leave empty to mount the volume root, or specify a folder like "fmeflow" to mount a subdirectory within the volume. See [documentation](https://kubernetes.io/docs/concepts/storage/volumes/#using-subpath) for more details. | `""` |
| `fmeflow.engines.debugLevel` | Set the verbosity of the FME Flow Engine logs. Can be set to NONE, LOW, MEDIUM, HIGH or SUPER_VERBOSE. | `NONE` |
| `fmeflow.engines.receiveTimeout` | Engines that have not received a job in this period of time (measured in milliseconds) will be restarted. Set to 0 to never restart. | `0` |
| `fmeflow.engines.groups` | An array of engine deployments. Each deployment defines a name, queues to join, number of replicas, and scheduling information. |  |
| `fmeflow.engines.groups[].name` | The name of this group of engines. | `default` |
| `fmeflow.engines.groups[].engines` | The number of engines to deploy in this engine deployment. | `2` |
| `fmeflow.engines.groups[].type` | The FME Engine licensing type to use. Must be STANDARD or DYNAMIC. | `STANDARD` |
| `fmeflow.engines.groups[].engineProperties` | A comma delimited list of properties to set on this engine. The engine deployment `name` will be automatically added. [See this link for more info](https://community.safe.com/s/article/FME-Server-on-Kubernetes-Utilizing-Engine-Assignment-and-Job-Routing) | `""` |
| `fmeflow.engines.groups[].resources` | [Engine CPU/Memory resource requests/limits](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/). [Ephemeral storage](https://kubernetes.io/docs/concepts/storage/ephemeral-storage/#requests-limits) can also be set to manage temporary disk usage on the node. | Memory: `512Mi`, CPU: `200m` |
| `fmeflow.engines.groups[].memorylimit.top` | Tell the FME Engine the percentage of available memory to use. Only set this if a memory limit is being set for this engine group. Must be a float between 0.0 and 1.0 and greater than `memorylimit.bottom`. Note this parameter is set automatically when a memory limit is set for an engine. Use these parameters to override. |  |
| `fmeflow.engines.groups[].memorylimit.bottom` | Tell the FME Engine the percentage of available memory to use. Only set this if a memory limit is being set for this engine group. Must be a float between 0.0 and 1.0 and less than `memorylimit.top`. Note this parameter is set automatically when a memory limit is set for an engine. Use these parameters to override. |  |
| `fmeflow.engines.groups[].affinity` | Affinity labels for pod assignment for this engine deployment | `{}` |
| `fmeflow.engines.groups[].nodeSelector` | Map of nodeselector annotations to add to this engine deployment | `{}` |
| `fmeflow.engines.groups[].tolerations` | Toleration labels for pod assignment for this engine deployment | `[]` |
| `fmeflow.engines.groups[].labels` | Labels to apply to the engine pods | `{}` |
| `fmeflow.engines.awsServiceAccount.iamRoleArn` | `IAM Role to associate with the FME Engine pods (this will create a service account for FME Engine to access AWS)` | `Nil` |
| `fmeflow.engines.groups[].image` | Changes the image that the engine uses. Defaults to the image set in the `fmeflow.image` settings if not set. | |
| `fmeflow.engines.groups[].image.tag` | The docker image tag to use. |  |
| `fmeflow.engines.groups[].image.pullPolicy` | Image pull policy. IfNotPresent means that the image is pulled only if it is not already present on the node. If this is changed to "Always", then the node will always try to pull to make sure it has the latest version of that tag. |  |
| `fmeflow.engines.groups[].image.registry` | Docker registry |  |
| `fmeflow.engines.groups[].image.namespace` | Docker registry namespace |  |
| `fmeflow.engines.groups[].image.name` | Name of the FME Engine image | `fmeflow-engine` |
| `fmeflow.engines.groups[].trustedCACerts.secretName` | Name of a Kubernetes Secret containing CA certificate files (`.crt` or `.pem`) to import into the FME-bundled JRE keystore of engines in this group at startup. Use when workspaces run on this engine group need to trust a private CA for outbound TLS connections. Leave unset to disable. **Requires FME Flow 2026.2 or newer** | `Nil` |
| `fmeflow.engines.podDeletionCost.enabled` | When `true`, adds a sidecar to every Engine pod that reads a marker file written by the engine container's pod-deletion-cost-watcher and patches the [`controller.kubernetes.io/pod-deletion-cost`](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/#pod-deletion-cost) annotation on idle ↔ busy transitions. The Kubernetes scheduler then prefers to evict idle engines over busy ones when scaling down. **Requires FME Flow 2026.3 or newer** | `false` |
| `fmeflow.engines.podDeletionCost.busyValue` | Annotation value written when the engine is running a job. Higher = more costly for the scheduler to evict. | `10000` |
| `fmeflow.engines.podDeletionCost.idleValue` | Annotation value written when the engine is idle. | `0` |
| `fmeflow.engines.podDeletionCost.pollIntervalSeconds` | Seconds between job-state checks. Drives both the engine-side watcher (`POD_DELETION_COST_WATCHER_POLL_INTERVAL_SECONDS` env var) and the sidecar's marker-file polling. The annotation is only patched on transitions, not on every poll. | `5` |
| `fmeflow.engines.podDeletionCost.markerFilePath` | Path inside both the engine and sidecar containers where the engine writes and the sidecar reads the marker. The chart mounts an emptyDir at the containing directory and group-owns it via `fsGroup: 1363` so the engine user can write to it. | `/var/run/fmeflow/job-state` |
| `fmeflow.engines.podDeletionCost.bootstrapTimeoutSeconds` | How long the sidecar waits for the marker file to first appear before crash-looping with a clear error. Trips when the engine image is older than FME Flow 2026.3 (and so doesn't ship the watcher script) or something else prevents `POD_DELETION_COST_WATCHER_ENABLED` from being honored. | `60` |
| `fmeflow.engines.podDeletionCost.runAsUser` | UID for the sidecar. The marker file is written world-readable by the engine container so any nonroot UID works. | `65532` |
| `fmeflow.engines.podDeletionCost.image.registry` | Docker registry for the sidecar image. | `docker.io` |
| `fmeflow.engines.podDeletionCost.image.repository` | Repository for the sidecar image. The sidecar talks to the Kubernetes API via `curl`. Any image that provides `/bin/sh` and `curl` works. | `curlimages/curl` |
| `fmeflow.engines.podDeletionCost.image.tag` | Tag for the sidecar image. | `8.20.0` |
| `fmeflow.engines.podDeletionCost.image.pullPolicy` | Image pull policy for the sidecar. | `IfNotPresent` |
| `fmeflow.engines.podDeletionCost.resources` | CPU/memory requests and limits for the sidecar container. | Memory: `32Mi`, CPU: `10m` |
| `fmeflow.database.host` | The hostname of the Postgres database to use. Only set this if you are not using the included Postgres database |  _The service DNS of the Postgresql database deployed with this chart_ |
| `fmeflow.database.port` | The port of the Postgres database to use. |  `5432` |
| `fmeflow.database.name` | The database name for FME Flow to use for its schema. |  `fmeflow` |
| `fmeflow.database.user` | The database user for FME Flow to use/create. |  `fmeflow` |
| `fmeflow.database.password` | The database password for the fmeflow user. | `4fmmsgrz09` |
| `fmeflow.database.passwordSecret` | Instead of specifying a database password in plaintext, specify an existing secret that contains the password to use. |  |
| `fmeflow.database.passwordSecretKey` | The key in the above specified secret that contains the fmeflow database password. |  `fmeflow-db-password` |
| `fmeflow.database.adminUser` | The admin database user for FME Flow to use to create its schema in the database. |  `postgres` |
| `fmeflow.database.adminPasswordSecret` | The name of the secret that contains the password of the admin user specified in `fmeflow.database.adminUser` |  _Secret generated by the Postgresql chart_ |
| `fmeflow.database.adminPasswordSecretKey` | The key in the specified `fmeflow.database.adminPasswordSecret` that contains the password for the admin user specified in `fmeflow.database.adminUser` |  `postgres-password` |
| `fmeflow.database.adminDatabase` | The admin database to use when connecting with the adminUser. |  `postgres` |
| `fmeflow.database.ssl` | Adds `sslmode=require` to the JDBC connections to the database |  `false` |
| `fmeflow.database.azure` | NOTE: This flag is needed for Azure Database for PostgreSQL Single Server, which is being retired from Azure at the end of March 2025, and is no longer needed for the newer Azure PosgreSQL Flexible Servers. (more info [here](https://azure.microsoft.com/en-us/updates?id=azure-database-for-postgresql-single-server-will-be-retired-migrate-to-flexible-server-by-28-march-2025)) Set this to `true` only if connecting to an Azure Managed Postgresql Single Server database to format the username properly when connecting. |  `false` |
| `fmeflow.webserver.maxThreads` | Max threads the Tomcat webserver can use (more info [here](https://tomcat.apache.org/tomcat-8.0-doc/config/http.html)) | 200 |
| `fmeflow.webserver.showPasswordLoginUI` | Show the user/password fields on the FME Flow login page. Set to `false` to disable standard user/password login and only allow the configured external identity provider. **Requires FME Flow 2026.1.2.1 or newer** | `true` |
| `fmeflow.forcePasswordChange` | Force the admin user to change password on first login | `true` |
| `fmeflow.systemAuthenticationEnabled` | Allow username/password authentication against the backend API services. Set to `false` in SAML/SSO-only deployments to disable system username/password login on the backend so that only token-based authentication is accepted. Note that `FMEFlowJobSubmitter` and `FMEFlowNotifier` transformers won't work in a SAML-only deployment, as they don't support SAML or direct token auth. | `true` |
| `fmeflow.enableTransactionQueueTimeout` | Enable timeout on queue connections. | `false` |
| `fmeflow.maintenance.idleWait` | Amount of time in seconds an Engine must be idle after processing at least one job before it undergoes maintenance. A value of 0 or less disables maintenance. This feature is available for FME Flow 2026.3+. | `90` |
| `fmeflow.portpool` | Range of ports which can be assigned to FME Engines, Subscribers and Protocols when connecting to FME Flow. Port pools may be specified as a comma-seperated list of port numbers and port number ranges. E.g. 20000-21000,21200 | `Nil` |
| `fmeflow.trustedCACerts.secretName` | Name of a Kubernetes Secret containing CA certificate files (`.crt` or `.pem`) to import into the Java keystore of the Core and Web containers at startup. Used for trusting private CAs when FME Flow makes outbound TLS connections — most commonly a domain controller's CA for LDAPS authentication (see the [bare-metal equivalent](https://docs.safe.com/fme/html/FME-Flow/AdminGuide/Import_CA_Certificate_for_LDAPS_Connections.htm)). For certificates that engines need (e.g. for workspaces hitting private TLS endpoints), use `fmeflow.engines.groups[].trustedCACerts.secretName` instead. Leave unset to disable. **Requires FME Flow 2026.2 or newer** | `Nil` |
| `fmeflow.waitForDatabase` | Wait until the database is up and can be connected to before starting FME Flow Core and Engines. Only disable this if this check is causing issues.  | `true` |
| `fmeflow.waitForQueue` | Wait until the redis queue is up and can be connected to before starting FME Flow Core. Only disable this if this check is causing issues.  | `true` |
| `fmeflow.healthcheck.startup.initialDelaySeconds` | Set the initial delay before running the startup probes. | `10` |
| `fmeflow.healthcheck.startup.failureThreshold` | Set the failure threshold for the startup probes. This can be increased if pods take longer to start in your cluster. | `20` |
| `fmeflow.healthcheck.startup.timeoutSeconds` | Set the timeout for the the startup probes. | `5` |
| `fmeflow.healthcheck.startup.periodSeconds` | Set the time (in seconds) between startup probe invocations. This can be increased if pods take longer to start in your cluster. | `30` |
| `scheduling.core.affinity` | Affinity labels for pod assignment for Core pod. For information on how to assign pods to specific nodes using the affinity feature, read the [official documentation](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/). | `{}` |
| `scheduling.core.nodeselector` | Map of nodeselector annotations to add to the Core pod. For information on how to assign pods to specific nodes using the nodeSelector parameter, read the [official documentation](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/). | `{}` |
| `scheduling.core.tolerations` | Toleration labels for pod assignment for Core pod. [Official documentation](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/) on taints and tolerations. | `[]` |
| `scheduling.queue.affinity` | Affinity labels for pod assignment for Queue pod. For information on how to assign pods to specific nodes using the affinity feature, read the [official documentation](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/). | `{}` |
| `scheduling.queue.nodeselector` | Map of nodeselector annotations to add to the Queue pod. For information on how to assign pods to specific nodes using the nodeSelector parameter, read the [official documentation](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/). | `{}` |
| `scheduling.queue.tolerations` | Toleration labels for pod assignment for Queue pod. [Official documentation](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/) on taints and tolerations. | `[]` |
| `scheduling.websocket.affinity` | Affinity labels for pod assignment for Websocket pod. For information on how to assign pods to specific nodes using the affinity feature, read the [official documentation](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/). | `{}` |
| `scheduling.websocket.nodeselector` | Map of nodeselector  annotations to add to the Websocket pod. For information on how to assign pods to specific nodes using the nodeSelector parameter, read the [official documentation](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/). | `{}` |
| `scheduling.websocket.tolerations` | Toleration labels for pod assignment for Websocket pod. [Official documentation](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/) on taints ansd tolerations. | `[]` |
| `annotations.core.statefulset` | `Annotations for the core statefulset` | `{}` |
| `annotations.core.template` | `Annotations for the core pod template` | `{}` |
| `annotations.core.service` | `Annotations for the core service` | `{}` |
| `annotations.engine.deployment` | `Annotations for the engine deployment` | `{}` |
| `annotations.engine.template` | `Annotations for the engine pod template` | `{}` |
| `annotations.queue.statefulset` | `Annotations for the queue statefulset` | `{}` |
| `annotations.queue.template` | `Annotations for the queue pod template` | `{}` |
| `annotations.queue.service` | `Annotations for the queue service` | `{}` |
| `annotations.websocket.statefulset` | `Annotations for the websocket statefulset` | `{}` |
| `annotations.websocket.template` | `Annotations for the websocket pod template` | `{}` |
| `annotations.websocket.service` | `Annotations for the websocket service` | `{}` |
| `annotations.database.statefulset` | `Annotations for the database statefulset` | `{}` |
| `annotations.database.template` | `Annotations for the database pod template` | `{}` |
| `annotations.database.service` | `Annotations for the database service` | `{}` |
| `ingress.enabled` | `Optionally create Ingress objects.` | `true` |
| `deployment.ingress.general.ingressClassName` | `Ingress class name to use for ingress objects.` | `nginx` |
| `deployment.ingress.general.annotations` | `Annotations to apply to all ingress objects.` | `nginx.org/client-max-body-size: "0"` |
| `deployment.ingress.web.annotations` | `Annotations to apply to the default web ingress` | `nginx.org/proxy-read-timeout: "300s"` |
| `deployment.ingress.migration.annotations` | `Annotations to apply to the migration REST endpoint ingress. Typically a longer timeout is set for large backup and restore REST calls.` | `nginx.org/proxy-read-timeout: "1800s"` |
| `deployment.ingress.transact.annotations` | `Annotations to apply to the transact REST endpoint ingress. Typically a long timeout is set for synchronous calls to execute long running jobs.` | `nginx.org/proxy-read-timeout: "1209600s"` |
| `deployment.ingress.websocket.annotations` | `Annotations to apply to the websocket REST endpoint ingress. Typically a long timeout is set for long open websocket connections.` | `nginx.org/proxy-read-timeout: "2592000s"` |
| `labels.core` | Labels to apply to the core pods | `{}` |
| `labels.queue` | Labels to apply to the core pods | `{}` |
| `labels.websocket` | Labels to apply to the core pods | `{}` |
| `additionalStorage` | An array of additional volumes to mount into the Core, Web and Engine pods. This can be useful when needing to store data in a different volume from the system share, or if you wanted to share data with other things running in your cluster. Unless `existingClaim` is used, this will create a new persistentVolumeClaim which depending on your storage class will likely create an empty volume for you to use. | `[]`|
| `additionalStorage[].name` | The name of the volume. This will be used as the claim name and volume name. | `Nil` |
| `additionalStorage[].mountPath` | The path inside of the containers to mount the volume. This will be identical in the pods it is mounted in. | `Nil` |
| `additionalStorage[].accessMode` | Access mode for the storage. This should be ReadWriteMany if your pods will be deployed across multiple nodes. | `Nil` |
| `additionalStorage[].size` | Volume size. | `Nil` |
| `additionalStorage[].class` | Storage class for the volume. | `Nil` |
| `additionalStorage[].existingClaim` | Name of an existing PersistentVolumeClaim to use. This is useful if you want to mount an existing volume mounted inside another app in the cluster. Specifying this will set the `claimName` to this and will not create a new persistent volume claim. | `Nil` |
| `additionalStorage[].useHostDir` | Create the volume in a directory on the node instead of using a storage class. | `Nil` |
| `additionalStorage[].path` | Absolute path where data should be stored on host. Only required if useHostDir is enabled. | `Nil` |
| `additionalStorage[].reclaimPolicy` | [Volume Reclaim Policy](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#reclaim-policy). Only required if useHostDir is enabled. | `Nil` |

## Development

### Run unit tests

1. `helm plugin install https://github.com/lrills/helm-unittest`
2. `helm unittest <path/to/chart/source>`

## Third Party Dependancies
PostgreSQL Helm Chart  - Apache 2.0 - Available from [Bitnami](https://github.com/bitnami/charts/tree/master/bitnami/postgresql).

## Semantic Versioning

We follow the major.minor.patch versioning method (more details can be found on semver.org). Here is what each component means: 

### Major Version 

Major version refers to major, backward-incompatible changes.

### Minor Version

Minor version refers to back-compatible changes that does not break deploying earlier versions of FME Flow.

### Patch Version

Patch version refers to back-compatible bug fixes.
