# private-sdk-mcp

Helm chart for deploying the Private Spatial MCP service.

## Requirements

The target namespace must contain `regcred-gitlab` (or the value of
`image.pullSecret`) for pulling the MCP image.

Set `image.tag` to the immutable tag published by the `private-sdk-mcp` GitLab
pipeline. The chart sends Spatial API requests to `https://<host>` when
`global.ingress.host` (or `ingress.host` for a standalone install) is set.
For IP-only deployments, leave the ingress host empty. By default, MCP then
sends requests to `http://ingress-nginx-controller.ingress-nginx.svc`, which
routes requests to the individual Spatial API services. If your ingress
controller uses a different Kubernetes Service, namespace, or port, set
`private-sdk-mcp.spatialApi.inClusterBaseUrl` in the SDK chart
(`spatialApi.inClusterBaseUrl` for a standalone install) to the controller's
in-cluster URL.

The MCP client must send its short-lived bearer token in the `Authorization`
header. The service forwards that header to the Spatial APIs and does not use a
static Kubernetes token Secret.

The chart exposes the MCP endpoint at `/mcp`. When the ingress host is empty,
the rule also matches requests made directly to the ingress controller IP.