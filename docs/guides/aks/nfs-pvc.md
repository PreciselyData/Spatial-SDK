## Step 4: Create a Persistent Volume

###  4.1 Register the NFS feature to Subscription ID
To use the NFS Fileshares, the feature needs to be registered to your
Subscription ID first.

```
az feature register --name AllowNfsFileShares --namespace Microsoft.Storage --subscription 78f8b96e-f0bf-47a9-81b6-xxxxxx
```

It may take an hour to get approved. Check and wait until the state
becomes "**Registered**",

```
az feature show --name AllowNfsFileShares --namespace Microsoft.Storage --subscription 78f8b96e-f0bf-47a9-81b6 xxxxxx
```

```
{
"id": "/subscriptions/78f8b96e-f0bf-47a9-81b6-xxxxxx/providers/Microsoft.Features/providers/Microsoft.Storage/features/AllowNfsFileShares",
"name": "Microsoft.Storage/AllowNfsFileShares",
"properties": {
"state": " Registered"
},
"type": "Microsoft.Features/providers/features"
}
```
Once the feature 'AllowNfsFileShares' is registered, invoking 'az provider register -n Microsoft.Storage' is required to get the change propagated
```
az provider register -n Microsoft.Storage
```

### 4.2 Create a Storage Account for Fileshares

Click on [Azure Portal Home](https://portal.azure.com/#home) -> **Storage Accounts**

![azure storage](images/azure-storage.png "azure storage")

| Setting | Value |
| --- | --- |
| Storage Account | Create |
| Resource group | Create new → `spatial-fileshares` |
| Storage account name | `spatialstorage001` |
| Select performance | `Premium` |
| Select Premium account type | `File shares` |

Advanced → Security → Require secure transfer for REST API operations
to allow HTTP → `Uncheck`\
Click -> `Review + Create`\
Click -> `Create`

###  4.3 Configure virtual network

In Azure portal, go to spatial-fileshares → spatialstorage001, select
Networking,

![storage aks networking](images/storage-connect-aks-network1.png "storage aks networking")

Add existing virtual network from the resource group of spatial32 AKS
cluster, so AKS cluster can access the NFS Fileshares.

![storage aks networking 2](images/storage-connect-aks-network2.png "storage aks networking 2")

And select the subnets, Enable..., Add...\
Save ...

##  4.4 Create a Fileshare

In Azure portal, go to

Home -> Resource Group -> spatial-fileshares ->
spatialstorage001 -> File shares

![Create File Shares](images/fileshare-create.PNG "Create File Shares")

Add a Fileshares\
Give a name `fileshares`

Specify Provisioned capacity to 100GB (The size defines the cost and
performance, check out the number of Maximum IO/s below it). The
capacity can be enlarged after creation. Select the NFS protocol

Create the Fileshares.

#### 4.5 Create PersistentVolume (PV) and PersistentVolumeClaim (PVC)

In Cloud Shell, clone Precisely Spatial SDK repository.

```
git clone https://github.com/PreciselyData/Spatial-SDK.git
```

```
cd SpatialAnalytics/deploy/azure-aks
```

##### Create PV from the Fileshares

If you used different names of resource group and storage account, find
out the actual NFS server name and path as below and update the template
before creating PV, otherwise, you can skip the following part.\
In Azure portal, go to the

spatialstorage001 → Fileshares → fileshares

###### Find connection server info for fileshares
![Fileshares connect from linux](images/file-shares-connect.png "Fileshares connect from linux")

After clicking on `Connect from Linux` it should display with information that can be used to mount Fileshares.
we need server information so we can update `fileshare-pv.yaml`.

![Fileshares connect from linux server info](images/file-shares-connect-string.png "Fileshares connect from linux  server info")

In Cloud Shell, update the server and path in fileshare-pv.yaml if needed.

**fileshare-pv.yaml**

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: data-volume
  labels:
    app: spatial
spec:
  capacity:
    storage: 100Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteMany
  storageClassName: ""
  mountOptions:
    - hard
  nfs: #update server name and or path as needed based on storage creation
    server: spatialstorage001.file.core.windows.net
    path: /spatialstorage001/fileshares
```
Create the PV from the template file.

```
kubectl apply -f ~/Spatial-SDK/deploy/aks/fileshare-pv.yaml 
```

To verify

```
kubectl get pv
```

```
NAME          CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASS   REASON   AGE
data-volume   100Gi      RWX            Retain           Available                                   13s
```

### Create PVC from the Fileshares PV

In Cloud Shell, create the PVC from the template file **fileshare-pvc.yaml**

```
kubectl create namespace spatial-sdk
kubectl apply -f ~/Spatial-SDK/deploy/aks/fileshare-pvc.yaml -n spatial-sdk 
```

To verify

```
kubectl get pvc -n spatial-sdk
```
```
NAME                STATUS   VOLUME        CAPACITY   ACCESS MODES   STORAGECLASS   AGE
data-volume-claim   Bound    data-volume   100Gi      RWX                           15s
```
Make sure the PVC is bound to the PV successfully.

---
[Step 5: Prepare a database for repository](QuickStartAKS.md#step-5-prepare-a-database-for-repository)