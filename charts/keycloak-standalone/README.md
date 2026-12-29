# keycloak standalone
Helm chart to install a keycloak single node instance (v23.0.7) running in dev mode for testing.

## Chart Values

| Value               | Description
|---------------------|---
| `hostname`          | The external hostname for admin-console.
| `adminUser`         | The initial admin username. **REQUIRED** - must be set during installation.
| `adminPassword`     | The initial admin password. **REQUIRED** - must be set during installation.
| `adminSecret`       | Existing Secret with `username` and `password` keys for the bootstrap admin. Replaces `adminUser`/`adminPassword`.
| `publicUrl`         | Public Keycloak URL with scheme and `/auth`, e.g. `https://<host>/auth`. Overrides `hostname` for `KC_HOSTNAME`.
| `proxyHeaders`      | Forwarded headers to trust from the ingress (`xforwarded` or `forwarded`). Set with `publicUrl` behind an HTTPS ingress.
| `persistent.pvc`    | Existing PVC for `/opt/keycloak/data`. Uses the `Recreate` strategy.
| `ingress.enabled`   | Create the `/auth` ingress. Default `true`.
| `ingress.tls.secretName` | Existing TLS Secret in the release namespace that covers `hostname`.

## Install

### Secure Installation (Recommended)

**Using --set flags**
```bash
helm install keycloak keycloak-standalone -n keycloak --create-namespace \
  --set hostname=<ingress external ip> \
  --set adminUser=<your-admin-username> \
  --set adminPassword=<your-secure-password>
```

Once all pods are up and ready, open the url http://<ingress external ip>/auth for Keycloak admin-console.

### Behind an HTTPS ingress

```bash
helm upgrade --install keycloak keycloak-standalone -n keycloak --create-namespace \
  --set hostname=<host> \
  --set publicUrl=https://<host>/auth \
  --set proxyHeaders=xforwarded \
  --set adminSecret=<existing-secret>
```

Issuer URLs then use `https://<host>/auth/realms/<realm>`.

### On the load balancer IP, without a hostname

Leave `hostname` empty so the `/auth` ingress matches any host, and set `publicUrl` to the IP:

```bash
helm upgrade --install keycloak keycloak-standalone -n keycloak --create-namespace \
  --set publicUrl=https://<load-balancer-ip>/auth \
  --set proxyHeaders=xforwarded \
  --set adminSecret=<existing-secret>
```

Browsers send no SNI for an IP, so the ingress controller must serve a certificate for the IP as its
default (`--default-ssl-certificate`).
