# Installing Precisely Spatial SDK Helm Chart on Azure AKS

---

## Before starting

Make sure you have the following items before starting:

- Access tokens to Docker image registry.
- A subscription that can be used to create Storage account, K8 cluster, file share.

It is recommended to use a single Azure subscription to complete this tutorial. To make it easier, this tutorial is based on Azure portal and
Azure Cloud Shell (Bash). In order to achieve the best performance, create all resources in the same region.

---

## Preview

- [Step 1: Prepare your environment](#step-1-prepare-your-environment)
- [Step 2: Create a AKS Cluster ](#step-2-create-k8s-cluster-aks)
- [Step 3: Download Precisely Spatial SDK Docker Images](#step-3-download-precisely-spatial-sdk-docker-images)
- [Step 4: Create a Persistent Volume](#step-4-create-a-persistent-volume)
- [Step 5: Prepare a database for repository](#step-5-prepare-a-database-for-repository)
- [Step 6: Installation of Precisely Spatial SDK Helm Chart](#step-6-installation-of-precisely-spatial-sdk-helm-chart)
- [Step 7: Enabling security - AuthN/AuthZ (Optional)](#step-7-enabling-security---authnauthz-optional)
<!-- - [Step 8: Use Spatial Utilities](#step-8-use-spatial-utilities) -->

---

## Step 1: Prepare your environment

To deploy Precisely Spatial SDK application in Azure AKS, install the following client tools on you machine:

- [Docker](https://docs.docker.com/engine/install/)
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/)

Above tools are required to push docker images to Azure Container Registry.

### Setup Cloud Shell

We use Azure Cloud Shell (VM) as a bridge to manage the cluster and move data to the Fileshares. Alternatively, you can use Azure CLI on your machine.

Login to [Microsoft Azure Portal](https://portal.azure.com/)

At the home page of Azure portal, click on the Azure Cloud Shell icon (next to the search field), following the instructions to enable the Bash (you may need to create a storage Fileshares if you are first time using the Cloud Shell).

>NOTE: in the Bash windows, you can use ctrl-c to copy and shift-insert
to paste.

Verify the following utilities,

```
az version 
```

```
kubectl version 
```

```
helm version 
```

### Clone Precisely Spatial SDK helm charts & resources

```
git clone https://github.com/PreciselyData/Spatial-SDK.git
```

---

## Step 2: Create K8s Cluster (AKS)

You can create an AKS cluster or use an existing EKS cluster.

-   [2.1 Create an AKS Cluster](#21-create-an-aks-cluster-)
-   [2.2 Connect to AKS Cluster](#22-connect-to-aks-cluster)
-   [2.3 Install Ingress-NGINX controller](#23-install-ingress-nginx-controller)

Also see:    
[Deploy an Azure Kubernetes Service (AKS) cluster using Azure portal](https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough-portal)  
[Create an unmanaged ingress controller](https://docs.microsoft.com/en-us/azure/aks/ingress-basic)  
[AKS ingress](https://github.com/MicrosoftDocs/azure-docs/blob/main/articles/aks/ingress-basic.md)

### 2.1 Create an AKS Cluster 
Default Precisely Spatial SDK deployment will need 30 vCPUs + 15GB RAM.
It is good to start from a single node AKS cluster with `F32s_v2` VM. It
has 32 vCPUs + 64GB RAM. Make sure you understand the costs before getting started.

#### Setup your account
```
az account set --subscription <your-subscription-id>
```

#### Create a resource group
```
az group create --name spatial-sdk-group --location eastus
```

#### Create an AKS cluster
```
az aks create --resource-group spatial-sdk-group --name spatial-sdk --node-count 1 --node-vm-size standard_f32s_v2 --generate-ssh-keys
```
It will take some time to get provisioned.
```
az aks list --output table
```
```
Name         Location    ResourceGroup      KubernetesVersion    CurrentKubernetesVersion    ProvisioningState    Fqdn
-----------  ----------  -----------------  -------------------  --------------------------  -------------------  ----------------------------------------------------------------
spatial-sdk  eastus      spatial-sdk-group  1.36                 1.36.5                      Succeeded            spatial-sd-spatial-sdk-grou-76f8b9-1n8w8hgf.hcp.eastus.azmk8s.io
```

### 2.2 Connect to AKS Cluster

#### Set kubectl context to AKS cluster

```
az aks get-credentials --resource-group spatial-sdk-group --name spatial-sdk --overwrite-existing
```

```
kubectl config use-context spatial-sdk
kubectl config current-context
````

Now kubectl is set default to the AKS spatial-sdk cluster. You can check
the status of the nodes
```
kubectl get nodes
```
```
NAME                                STATUS   ROLES   AGE    VERSION
aks-agentpool-39271417-vmss000000   Ready    <none>  106s   v1.36.0
```

###  2.3 Install Ingress-NGINX controller

> Note: If you would like to setup TLS for HTTPS traffic follow official azure docs: https://docs.microsoft.com/en-us/azure/aks/ingress-tls?tabs=azure-cli

The Precisely Spatial SDK services requires ingress controller setup. Run the following command in Cloud Shell for setting up NGINX ingress controller:
```
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
```
```
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --create-namespace \
  --namespace ingress-nginx \
  --set controller.service.annotations."service\.beta\.kubernetes\.io/azure-load-balancer-health-probe-request-path"=/healthz \
  --set controller.service.externalTrafficPolicy=Local
```
  
Once ingress controller setup is completed, you can verify the status and get the ingress URL by using the following command:
```
kubectl get svc -n ingress-nginx  
```
```
NAME                                 TYPE           CLUSTER-IP     EXTERNAL-IP    PORT(S)                      AGE
ingress-nginx-controller             LoadBalancer   10.0.5.175     23.96.127.58   80:31943/TCP,443:32142/TCP   45h
ingress-nginx-controller-admission   ClusterIP      10.0.134.147   <none>         443/TCP                      45h
```

> Make a note of `EXTERNAL-IP=23.96.127.58`, it will be used for later steps.

---

## Step 3: Download Precisely Spatial SDK Docker Images

<!-- The docker files can be downloaded from either Precisely's Data Portfolio or [Data Integrity Suite](https://cloud.precisely.com/). For information about Precisely's Data Portfolio,
see the [Precisely Data Guide](https://dataguide.precisely.com/) where you can also sign up for a free account and
access software, reference data and docker files available in [Precisely Data Experience](https://data.precisely.com/). -->

After download, the docker images need to be pushed to a container registry. You can create Azure Container Registry by following [these](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-get-started-portal?tabs=azure-) steps if you don't have one. Then you can use a script [push-images](../../../scripts/aks/push-images.sh) to push the docker images to container registry.

>Note: Azure Cloud Shell doesn't support docker daemon required by the script, so you have to install **[Docker](https://docs.docker.com/engine/install/)** and **[Azure CLI](https://learn.microsoft.com/en-us/cli/azure/get-started-with-azure-cli)** on your local system.  

Open a shell on you local system and execute the following steps.

Log in to your Azure Container Registry:
```
az login
az acr login --name <azure_container_registry>
```

> Note: Unzip the downloaded docker images to a directory <spatial_analytics_docker_images_dir> so that it contains tar files.

Run the shell script to push images to Azure Container Registry:
```
chmod a+x ~/Spatial-SDK/scripts/aks/push-images.sh
~/Spatial-SDK/scripts/aks/push-images.sh <azure_container_registry>.azurecr.io <spatial_analytics_docker_images_dir>
```
You can also load images one by one if there's no enough disk space available
```
~/Spatial-SDK/scripts/aks/push-images.sh <azure_container_registry>.azurecr.io <tar file name without ext> <spatial_analytics_docker_images_dir>
```
List images in the registry:

``az acr repository list --name <azure_container_registry> --output table``

There are ten docker images which will be pushed to container registry:
1. feature-service
2. mapping-service
3. tiling-service
4. resource-service
5. spatial-platform-ux-frontend
6. samples-data
7. composite-service
8. data-service
9. private-sdk-mcp
10. license-metering-service (optional: if its tar file is not in the directory, the bulk push skips it; install with `--set deployment.license-metering.enabled=false` in that case)

---

## Step 4: Create a Persistent Volume

A PV (Persistent Volume) is required to share files across all services (pods), including

- File based Spatial data sets, such as Mapinfo TAB, Shape, GeoPackage and Geodatabase etc.
- Tile cache
- Map image cache
- Custom Symbols
- Extended DataProviders
- JDBC drivers

This spatial data should be deployed using a [persistent volume](https://kubernetes.io/docs/concepts/storage/persistent-volumes/).
The persistent volume is backed by Azure File share so that the data is ready to use immediately when the
volume is mounted to the pods.

By default, Azure File shares use SMB protocol that doesn't perform
well with Precisely Spatial SDK deployment. We recommend the NFS protocol for production.
Also, see:\
[https://docs.microsoft.com/en-us/azure/aks/azure-files-volume](https://docs.microsoft.com/en-us/azure/cloud-shell/overview)\
[https://docs.microsoft.com/en-us/azure/vs-azure-tools-storage-explorer-files](https://docs.microsoft.com/en-us/azure/vs-azure-tools-storage-explorer-files)\
[https://docs.microsoft.com/en-us/azure/storage/files/storage-files-scale-targets](https://helm.sh/docs/chart_template_guide/values_files/)\
[https://docs.microsoft.com/en-us/azure/storage/files/storage-troubleshooting-files-performance](https://docs.microsoft.com/en-us/azure/storage/files/storage-troubleshooting-files-performance)

In this guide, we use azurefile-csi-premium storage class to auto-provisioning a PV for simplicity. It is a SSD backed SMB file share. Also, see [NFS PVC](nfs-pvc.md#step-4-create-a-persistent-volume) as a reference.

### Using azurefile-csi-premium StorageClass to auto-provisioning a PV
In Cloud Shell, create the PVC from the template file **pvc.yaml**
```
kubectl create namespace spatial-sdk
kubectl apply -f ~/Spatial-SDK/deploy/aks/pvc.yaml -n spatial-sdk 
```

To verify

```
kubectl get pvc -n spatial-sdk
```
```
NAME                STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS            VOLUMEATTRIBUTESCLASS   AGE
data-volume-claim   Bound    pvc-eae3e379-4408-484f-9b37-2959be5127a6   100Gi      RWX            azurefile-csi-premium   <unset>                 32s
```
Make sure the PVC is bound to the PV successfully.

---

## Step 5: Prepare a database for repository

> NOTE: if you only need Feature service, you may skip step 5,6 see [Feature only deployment](../../guides/feature-only-deployment.md).

A MongoDB replica set, or a JDBC-compatible database (SQL Server, PostgreSQL) is used to persistent repository content. See the [JDBC-based repository guide](../../guides/JDBC-repository.md) for details on using a JDBC database.

For a production deployment, a multi-node MongoDB replica set is recommended. Here is the link to [Install MongoDB](https://www.mongodb.com/docs/manual/installation/).

If you have a MongoDB replica set that can be accessed from inside the Kubernetes cluster, then collect the connection uri for further service config.

If you don't have a MongoDB replica set currently, for your convenience, you can deploy a single node MongoDB replica set for testing as below. Otherwise, go to the next step.

> NOTE: Azure [Cosmos DB for MongoDB](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/overview) can also be used for repository. Change Stream feature for Cosmos DB has to be enabled in order to use. Following the [link](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/vcore/change-streams?tabs=javascript%2CInsert) to enable Change Stream before use.

### Install a MongoDB instance by helm for testing
Create a persistent volume and install MongoDB from helm chart
```
kubectl create namespace mongo
kubectl apply -f ~/Spatial-SDK/deploy/aks/pvc.yaml -n mongo
```
```
helm install mongo ~/Spatial-SDK/charts/mongo-standalone -n mongo --set persistent.pvc=data-volume-claim
```

```
kubectl get pod -n mongo
```

Wait until the mongo pod is ready

```
NAME                                      READY   STATUS    RESTARTS   AGE
mongo-XXXXXXXXXX-XXXX                     1/1     Running   0          8m35s
```
This will install a single node replica set instance without authentication

```
connection uri = mongodb://mongo-svc.mongo.svc.cluster.local/spatial-repository?authSource=admin&ssl=false
```

---

## Step 6: Installation of Precisely Spatial SDK Helm Chart

> NOTE: For every helm chart version update, make sure you run the [Step 3](#step-3-download-Spatial-SDK-docker-images) for uploading the docker images with the newest tag.

There are two deployment files to choose from that require different amount of resources (CPU and Memory). Use `deploy/gitlab-deployment-small-values.yaml` for trying out the APIs. A production deployment should use `Spatial-SDK/deploy/gitlab-deployment-values.yaml`.

Create a secret for pulling image from ACR:

Following command gets a token for current user to authenticate against ACR, if you want to use a service principal credentials, refer to [Use Service principal](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-auth-kubernetes).
```
kubectl create secret docker-registry regcred \
    --namespace spatial-sdk \
    --docker-server=[acr_name].azurecr.io \
    --docker-username=00000000-0000-0000-0000-000000000000\
    --docker-password=$(az acr login --name [acr_name] --expose-token --output tsv --query accessToken)
```
To install/upgrade the Precisely Spatial SDK helm chart, use the following command:

```
cd ~/Spatial-SDK/

helm install spatial-sdk ~/Spatial-SDK/charts/precisely-spatial-sdk \
 -f ~/Spatial-SDK/deploy/gitlab-deployment-values.yaml \
 --set "repository.mongodb.url=[mongodb-url]" \ 
 --set "global.registry.url=[acr].azurecr.io" \
 --set "global.registry.tag=latest" \ 
 --set "global.registry.secrets=regcred" \  
 --set "license-metering-service.usage.snapshot.startTime=06:00" \
 --namespace spatial-sdk   
```

> Note: For a production environment, you should create a DNS record for ingress loadbalancer IP and use a domain name for `global.ingress.host`. 
> You can skip specifying the `global.ingress.host` parameter altogether to install the chart successfully but that is not recommended for production.   

This should install Precisely Spatial SDK and set up a sample dataset that can be used to play around with the product.

> Also, for more information, refer to the comments in [values.yaml](../../../charts/Spatial-SDK/values.yaml)

#### Mandatory Parameters

| Parameter | Description |
| --- | --- |
| ``global.ingress.host`` | The Host name of Ingress e.g. http://aab329b2d767544.us-east-1.elb.amazonaws.com |
| ``repository.mongodb.url`` | The Mongo DB connection URI e.g. mongodb+srv://<username>:<password>@mongo-svc.mongo.svc.cluster.local/spatial-repository?authSource=admin&ssl=false |
| ``global.registry.url`` | The ACR repository for Precisely Spatial SDK docker image e.g. spatialregistry.azurecr.io |
| ``global.registry.tag`` | The docker image tag value e.g. 1.3.3 or latest. |
| ``global.registry.secrets`` | The name of the secret holding Azure Container Registry (ACR)  credential information. |

For more information on helm values, follow [this link](../../../charts/Spatial-SDK/README.md#helm-values).

#### License metering service

The chart also installs `license-metering-service`, which records the daily usage of your datasets. The usage data is refreshed once a day at `license-metering-service.usage.snapshot.startTime` (`HH:mm`, UTC, default `06:00`, as in the install command above); see [Usage data refresh schedule](../../../charts/precisely-spatial-sdk/charts/license-metering-service/README.md#usage-data-refresh-schedule). To skip the service, add `--set deployment.license-metering.enabled=false`.

> NOTE: In case Helm chart deployment is not possible, check [here](../../guides/helm-template.md) for Kubernetes manifest deployment. 

Once you run Precisely Spatial SDK helm install/upgrade command, it might take few minutes to get ready for the first time. You can run the following command to check the creation of pods. Please wait until all the pods are in running state:
```
kubectl get pods -w --namespace spatial-sdk 
```

When all the pods are up, you can run the following command to check the ingress service host:
```
kubectl get services -o wide ingress-nginx-controller -n ingress-nginx
```


After all the pods in namespace 'spatial-sdk' are in 'ready' status, launch Spatial Platform in a browser with the URL below (You may need to accept the default self-signed certificate from Ingress. Check out the ingress document on how to change the certificate if you need). By default, the security is off, so you can login with any username/password. You should be able to browser named resources and pre-view maps. The link to Spatial Platform: `https://<your external ip>/spatial`


You can check HPA status while services are running

```
kubectl get hpa mapping-service
```

If you are using the OGC services please refer to the on-premise docs ([WFS](https://docs.precisely.com/docs/sftw/spectrum/24.1/en/webhelp/Spatial/Spatial/source/Resources/resources/repoman/wfs_settings.html), [WMS](https://docs.precisely.com/docs/sftw/spectrum/24.1/en/webhelp/Spatial/Spatial/source/Resources/resources/repoman/wms_settings.html), [WMTS](https://docs.precisely.com/docs/sftw/spectrum/24.1/en/webhelp/Spatial/Spatial/source/Resources/resources/repoman/wmts_settings.html)) to configure the Online resource / Service URL with the public access url (Ingress EXTERNAL-IP).

---

## Step 7: Enabling security - AuthN/AuthZ (Optional)

A `Keycloak` (>=24.0.3) is used for authentication and authorization.

- Authenticate a user
- Issue JWT token for an authenticated user
- Verify the JWT token used in a service request
- Resource based authorization
- Manage users(realm)/roles(client)
- Federate with other IDPs

General service flow,

<img src="../../../images/security-flow.png"  width="686" height="783">

Keycloak should have KC_HTTP_RELATIVE_PATH and KC_HOSTNAME_PATH set to ‘/auth’. Precisely Spatial SDK is compatible with Keycloak version >=24.0.3 ~ 24.0.4. For a production deployment, a multi-node Keycloak cluster is recommended. Here is a link to [Keycloak Install](https://www.keycloak.org/operator/installation), [Keycloak User Guides](https://www.keycloak.org/guides)

If you have a Keycloak instance that can be accessed from inside the Kubernetes cluster, then collect the issuer url for further service config.

If you don't have a Keycloak instance available currently, for your convenience, you can deploy a Keycloak for testing by following the first step below, otherwise, you can skip the step.


### Deploy Keycloak by helm chart for testing

Identify the external loadbalancer host to expose the Keycloak Management Console UI

```
kubectl get svc -n ingress-nginx
```

looking for the EXTERNAL-IP in the output for the value of `hostname` used in the command blow.

```
kubectl create namespace keycloak
kubectl apply -f ~/Spatial-SDK/deploy/aks/pvc.yaml -n keycloak
```
```
helm install keycloak ~/Spatial-SDK/charts/keycloak-standalone -n keycloak \
  --set adminUser=admin \
  --set adminPassword=admin \
  --set persistent.pvc=data-volume-claim
```
> Note: For a production environment, you should create a DNS record for ingress loadbalancer IP and use the domain name for `hostname`.
> You can skip specifying the `hostname` parameter altogether to install the chart successfully but that is not recommended for production.


Wait until `keycloak` pod is up and ready. It may take some time for Ingress to be deployed.
```
kubectl get pod -n keycloak
```

Open a browser and login to keycloak console with your admin credentials at
`https://<ingress external ip>/auth`

> NOTE: this keycloak server is running in DEV mode.

### Create a realm for spatial services

Precisely Spatial SDK has a realm template (realm-spatial.json) that helps to setup the required realm configuration and spatial client settings. Precisely Spatial SDK authenticate with realm users and authorize with spatial client roles and resource permissions. All resource permissions (ACLs) are managed in spatial client through UMA API.

Download `Spatial-SDK/deploy/realm-spatial.json` to your local system.
In the administration console, click on Manage realms and click Create realm.

Click on Browse... button, select the realm file realm-spatial.json, click the Create (do not double clicks). The realm name is case-sensitive.

After imported the realm from the template, use Keycloak Admin console to change admin credentials, default user credentials and client secrets.

Keycloak Admin console is used to manage users in realm and roles in spatial client. Precisely Spatial SDK do not use realm roles.

also see Keycloak document about the [Management Console](https://www.keycloak.org/docs/latest/server_admin/)

In your newly created realm, update and copy the client secret:
1. Go to **Clients** > **spatial** > **Credentials**, then **Regenerate** and copy the Client Secret. Use this value for `oauth2.client-secret` in the next section.

### Update service config to use your realm in the keycloak

```
kubectl edit cm spatial-config -n spatial-sdk
```

Set these properties to the values for your realm:

```yaml
...
oauth2.enabled: "true"
oauth2.issuer-uri: "http://<ingress external ip>/auth/realms/<your realm name>"
oauth2.client-id: "spatial"
oauth2.client-secret: "<get client secret from Keycloak>"
spring.security.oauth2.resourceserver.jwt.issuer-uri: "http://<ingress external ip>/auth/realms/<your realm name>"
...
```

> **Note:** `oauth2.required-authority` restricts access to users with at least the `user` client role by default. You can set it to another Spatial client role, or leave it empty (`""`) to disable the restriction.

After saving the ConfigMap, follow these steps in a Bash-compatible terminal (Bash, Git Bash, or WSL). Keep the same terminal open for steps 1 and 2.

**1. Generate a session secret**

`session.secret` is a server-only secret for encrypting and authenticating session cookies. Use a random value of at least 32 characters (or a JSON keyring for rotation); all frontend replicas must share the same value. This command generates a 44-character Base64 value.

```
SESSION_SECRET=$(openssl rand -base64 32)
```

**2. Create the Kubernetes secret**

```
kubectl create secret generic platform-secrets \
  -n spatial-sdk \
  --from-literal="session.secret=${SESSION_SECRET}"
```

**3. Restart the deployments and wait for the pods to become ready**

```
kubectl rollout restart deployment -n spatial-sdk
kubectl get pods -n spatial-sdk --watch
```

Once all pods are ready, sign in to Precisely Spatial with the `admin` password configured in Keycloak:

`https://<your external ip>/spatial`

Verify that you can preview a map. See the user guide for details on permissions and other security topics.

### LDAP and IdP Federation
Keycloak Federation allows you to authenticate users from your own IdP (such as LDAP) and map user roles to spatial client roles for authorization. Referring to Keycloak documents for the details.

also see [IDP integration](../../guides/ldap-idp-integration.md)

<!-- ## Step 8: Use Spatial Utilities
There are various utilities for:
- Generating MapTiling requests
- Generating Map tiles for the WMTS service
- Uploading maps from MapInfo Pro to the Spatial repository
- Importing and exporting Spatial repository.

More details on Spatial Utilities can be found [here](../../guides/spatial-utilities.md). -->

---

## Next Sections

- [Precisely Spatial SDK Usage](../../../charts/Spatial-SDK/README.md)
- [Metrics](../../Metrics.md#generating-insights-from-metrics)
- [FAQs](../../faq/FAQs.md)


[🔗 Return to `Table of Contents` 🔗](../../../README.md#guides)
