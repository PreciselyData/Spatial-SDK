# Spatial SDK
This Helm chart is an umbrella Helm chart for installing as many of the services/configuration as possible at once.

The following Kubernetes objects are created:

* feature-service
* mapping-service
* tiling-service
* data-service
* resource-service
* composite-service
* spatial-platform-ux
* private-sdk-mcp
* license-metering-service


## Pre-requisites
A MongoDB (Replica Set) or a JDBC-compatible database (SQL Server, PostgreSQL) is required to persist named resources. See the [JDBC-based repository guide](../../docs/guides/JDBC-repository.md) for details on using a JDBC database.
MongoDB is configured with this Helm variables:

| Value                                  | Description                 |
|----------------------------------------|-----------------------------|
| `repository.mongodb.url`               | A connection string         |

More details on Private Spatial APIs usage can be found [here](https://help.precisely.com/r/Precisely-Data-Integrity-Suite/Latest/en-US/Private-Spatial-APIs-Guide/Services/REST-Services).

## License metering service
`license-metering-service` records the daily usage of the datasets (size in bytes, billable or non-billable) and serves it at `/v1/spatial/usage`. It stores its data in the same MongoDB as the named resources (`repository.mongodb.url`), or in a JDBC database with `license-metering-service.usage.store.type=jpa`.

| Value                                                   | Description                 |
|---------------------------------------------------------|-----------------------------|
| `deployment.license-metering.enabled`                   | Install the service (default `true`). |
| `license-metering-service.usage.snapshot.startTime`     | Time of day (`HH:mm`, UTC) at which the usage data is refreshed every day (default `06:00`). |
| `license-metering-service.usage.store.type`             | `mongodb` (default) or `jpa`. |
| `jvm.opts.licensemetering`                              | JVM options, for example the OpenTelemetry agent. |

```shell
helm install spatial-sdk ~/Spatial-SDK/charts/precisely-spatial-sdk \
  -f ~/Spatial-SDK/deploy/gitlab-deployment-values.yaml \
  --set license-metering-service.usage.snapshot.startTime=02:30
```

See [the chart README](charts/license-metering-service/README.md) for all chart values and the [refresh schedule](charts/license-metering-service/README.md#usage-data-refresh-schedule).
