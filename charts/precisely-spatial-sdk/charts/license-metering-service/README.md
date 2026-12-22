# license-metering-service
Helm chart for installing the license-metering-service into a Kubernetes cluster.

## Chart Values

| Value                     | Description
|---------------------------|---
| `registry.url`            | The registry and path to pull the image from in a standalone install. Under the umbrella chart `global.registry.url` is used, with a trailing `spatial-web-framework` segment replaced by `spatial-analytics`.
| `registry.tag`            | The tag of the image to pull in a standalone install. Under the umbrella chart `global.registry.tag` is used; a tag other than `latest` pulls from `license-metering-service/dev`.
| `registry.secrets`        | The image-pull Secret for a standalone install. Under the umbrella chart `global.registry.secrets` is used.
| `initReplicaCount`        | Replica count when HPA is disabled; minimum replica count when it is enabled.
| `maxReplicaCount`         | Maximum number of replicas when HPA is enabled (default `3`).
| `hpaEnabled`              | Enable CPU-based autoscaling (default `false`).
| `hpaCpuAverageUtilization`| Target average CPU utilization as a percentage of the CPU request (default `80`).
| `requestCPU`              | The value of the `spec.template.spec.containers.resources.requests.cpu` property.
| `requestMemory`           | The value of the `spec.template.spec.containers.resources.requests.memory` property.
| `limitCPU`                | The value of the `spec.template.spec.containers.resources.limits.cpu` property.
| `limitMemory`             | The value of the `spec.template.spec.containers.resources.limits.memory` property.
| `env`                     | Additional environment variables, as a name/value map.
| `envFrom`                 | Additional ConfigMap or Secret environment sources, added after the shared `spatial-config` ConfigMap and Secret.
| `usage.snapshot.startTime`| Time of day (24-hour `HH:mm`) at which the daily usage snapshot is taken and refreshed, passed as `usage.snapshot.start-time` (default `"06:00"`). It is read in `usage.snapshot.zone`, which is UTC unless set through `env`, so the default is 06:00 UTC. See [Usage snapshot schedule](#usage-snapshot-schedule).
| `usage.store.type`        | Where the service keeps its usage data, passed as `usage.store.type`: `"mongodb"` (default) or `"jpa"`; any other value fails startup. Independent of `property.repositoryFactory`, which is for named resources.
| `ingress.host`            | The Ingress host for a standalone install. Under the umbrella chart `global.ingress.host` is used instead. If the host is empty, the rule matches any host, including access by IP.
| `ingress.proxyBodySize`   | Optional NGINX maximum request-body size.
| `ingress.proxyReadTimeout`| Optional NGINX proxy read timeout in seconds.
| `ingress.proxySendTimeout`| Optional NGINX proxy send timeout in seconds.

The Ingress is always created, as for data-service.
The Ingress class is `global.ingress.ingressClassName` under the umbrella chart, otherwise `nginx`, as for the other services.
When `.Values.global.cors.enabled` is `true`, the Ingress receives the configured global CORS annotations.
The Ingress routes `/v1/spatial/usage`, `/v1/spatial/usage/summary`, `/v1/spatial/usage/trend`, and `/usage` to the license-metering service.

## Usage data refresh schedule

Usage data is refreshed **once a day at `usage.snapshot.startTime`**. The default is `06:00` UTC: `startTime` is read in `usage.snapshot.zone`, which is `UTC` unless you set it through `env`. At that time the service reads the current datasets from resource-service and stores a new daily snapshot:

| Data refreshed (MongoDB collection / JPA table) | Content |
|---|---|
| `usage_dataset_daily` | One row per dataset: key, display name, connection, `BILLABLE` or `NON_BILLABLE` classification, status, registration dates, **size in bytes** (`physicalBytes`) and its measure status. A rerun on the same day overwrites that day's rows. |
| `usage_snapshot` | One summary per day: dataset count, datasets added, removed and transient, billable bytes, non-billable bytes. |
| `usage_sealed_file` | The sealed record of the day in a tamper-evident hash chain; append-only, never removed. |
| `usage_run` | The run log: status, attempts, dataset counts. |

The usage API (`/v1/spatial/usage/summary`, `/trend`, `/connection`, `/export`) returns the last sealed day, so its figures change only after this refresh. Datasets added or resized after `startTime` appear at the next day's refresh.

* First run after a pod starts: the next `startTime` (today if it is still ahead, otherwise tomorrow). A restart does not shift the time of day.
* If no snapshot exists yet and `startTime` has already passed, one is taken at startup. Set `usage.snapshot.catch-up-on-first-run=false` through `env` to disable this.
* A failed run is retried (up to 3 attempts per run, 5 minutes apart), then repeated later the same day (up to 3 recovery runs, 10 minutes apart).
* With several replicas, one pod runs the job; the others skip it.

Set the time in a values file:

```yaml
license-metering-service:
  usage:
    snapshot:
      startTime: "02:30"   # 02:30 in usage.snapshot.zone (UTC by default)
```

Other service properties have no chart value; set them through `env`, for example `usage.snapshot.zone: "Asia/Kolkata"` to read `startTime` in that zone:

```yaml
license-metering-service:
  env:
    usage.snapshot.zone: "Asia/Kolkata"
```

## Metrics and tracing

The service serves its API on port 8080 and the actuator (health probes and `/actuator/prometheus`) on management port 8081; the probes use 8081. The pod has the `prometheus.io/scrape`, `prometheus.io/path` and `prometheus.io/port` annotations, so a Prometheus that discovers pods by these annotations scrapes `/actuator/prometheus` on port 8081 (no token is needed; the Service and the Ingress expose only 8080). This needs a service image with `management.server.port: 8081`; an older image serves the actuator on 8080 and fails these probes. The chart ships no alert rules.

Tracing is set up as for the other services: the container's `JAVA_TOOL_OPTIONS` is `$(jvm.opts.licensemetering)` from the shared `spatial-config` ConfigMap, which the umbrella chart fills from `jvm.opts.licensemetering`. With an empty value no agent is attached. See the [OpenTelemetry integration guide](../../../../docs/guides/OTel-integration.md).

## Requirements
The image-pull Secret (`global.registry.secrets` under the umbrella chart, otherwise `registry.secrets`) must exist in the namespace.
No PersistentVolumeClaim is required.
The MongoDB connection (`spring.mongodb.uri`) comes from the shared `spatial-config` ConfigMap/Secret created by the umbrella chart, as for resource-service. Both references are optional; without them the service falls back to its own defaults.
With `usage.store.type: "jpa"` the service needs `spring.datasource.*` instead; `spatial-config` renders it only when `property.repositoryFactory` or `property.repositoryFactoryNamedResource` is `JpaRepositoryFactory`, otherwise pass it through `env` or `envFrom`.
The resource-service URL also comes from `spatial-config`: `resource.url` (the umbrella chart's `url.resource`). The service uses it as its `usage.resource.url`, so this chart sets no URL of its own.

When HPA is enabled, the Deployment leaves its replica count to the autoscaler so GitOps syncs do not reset scaling. CPU autoscaling requires the Kubernetes resource metrics API and a CPU request for every container. Multi-pod operation requires a service image with the usage job leader lock and a shared MongoDB database.
