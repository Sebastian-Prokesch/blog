---
title: "From democratic-csi to truenas-csi Without Copying Data"
date: 2026-12-31
tags:
  - home-lab
  - kubernetes
  - truenas
  - storage
  - csi
  - iscsi
  - nfs
categories:
  - home lab
author: Sebastian
showToc: true
TocOpen: false
draft: false
hidemeta: false
comments: false
disableShare: false
disableHLJS: false
hideSummary: false
searchHidden: true
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
ShowRssButtonInSectionTermList: true
UseHugoToc: true
summary: "How I moved my homelab's iSCSI and NFS volumes from democratic-csi to the official TrueNAS CSI driver by re-binding the existing zvols and datasets with hand-written PersistentVolumes."
cover:
  image: "cover-images/Democratic-CSI-to-TrueNAS-CSI.png"
  alt: "From democratic-csi to truenas-csi"
  hidden: true
editPost:
  appendFilePath: true
---

## Why move

My [Kubernetes cluster](/posts/kubernetes-cluster-setup/) has used [democratic-csi](https://github.com/democratic-csi/democratic-csi) with TrueNAS for storage since the beginning. It did its job. But my setup talked to TrueNAS over its REST API, which TrueNAS is moving away from in favour of a websocket API, and there is now an official driver built on that API: [truenas-csi](https://github.com/truenas/truenas-csi).

The catch is the existing data. A PersistentVolume's driver cannot be changed. When I migrated, truenas-csi was at v1.4.0 and documented dynamic provisioning only. The obvious route is to create empty volumes and copy everything over.

I did not have to. A hand-written PersistentVolume that points at the existing zvol or dataset was enough for truenas-csi to take it over.

The result:

- 26 claims at the start, half iSCSI and half NFS
- 20 moved to truenas-csi, with no data copied
- 6 were no longer needed and were removed

> **Adopting volumes from another driver is not documented upstream.** I did this with truenas-csi v1.4.0. Since v1.5.0 there is a [guide for reusing the driver's own volumes](https://github.com/truenas/truenas-csi/blob/v1.5.0/docs/reusing-volumes.md) the same way, but it does not mention democratic-csi volumes. Test it on a volume you can afford to lose before you trust it with anything else.

## How the adoption works

The driver reads the `volumeHandle` of a volume as `<pool>/<dataset path>` and looks up the rest on TrueNAS:

- **NFS:** the dataset, its mountpoint and the share for it
- **iSCSI:** the zvol, the extent that uses it and the extent's target

democratic-csi had already created all of these objects. So the move for one volume is:

1. Stop the workload.
2. Delete the old claim, keeping the old PV and its data.
3. Create a new PV and claim that point at the same zvol or dataset.
4. Start the workload.

The old and new PVs point at **the same data**. Never have both in use at once, and do not expect the old one to be a backup.

## Prerequisites

### On TrueNAS

- TrueNAS SCALE 25.10.0 or newer
- An API key for the driver
- The iSCSI and NFS services you already use with democratic-csi
- The parent datasets democratic-csi provisions into. I pointed truenas-csi at the same ones, so new and adopted volumes live side by side

### In the cluster

- The CSI snapshot controller and its CRDs, if you want VolumeSnapshots. The chart does not bring them
- Network access from the nodes to TrueNAS: 443 (API), 3260 (iSCSI) and 2049 (NFS)

On your workstation you need `helm`, and `kubectl` with cluster admin rights.

### Tools on the nodes

My nodes run Ubuntu. These are the packages that matter:

| Package | Why |
|---|---|
| `open-iscsi` | Required for iSCSI. The only node package the driver's documentation asks for |
| `nfs-common` | NFS client tools. Part of my node setup for NFS mounts |
| `lsscsi`, `sg3-utils`, `scsitools` | Optional, useful when you debug block devices |

```bash
sudo apt update
sudo apt install -y open-iscsi nfs-common lsscsi sg3-utils scsitools
sudo systemctl enable --now iscsid open-iscsi
```

Also check the iSCSI replacement timeout. It decides how long a node holds I/O when the target disappears, before it reports errors to the filesystem:

```bash
grep replacement_timeout /etc/iscsi/iscsid.conf
```

My nodes had `15` seconds, which is shorter than a TrueNAS reboot. I raised it to 600:

```ini
node.session.timeo.replacement_timeout = 600
```

Sessions that are already logged in keep the old value. You can change them in place, as root, without restarting anything:

```bash
for f in /sys/class/iscsi_session/session*/recovery_tmo; do echo 600 > "$f"; done
```

Do **not** restart `open-iscsi` on a node with mounted volumes. That drops their sessions.

I manage these settings with Ansible, so new nodes get them too.

## Install truenas-csi next to democratic-csi

Both drivers can run at the same time. They have different provisioner names, so nothing moves until you move it.

Create the namespace and a Secret with the API key. Reading the key from a file keeps it out of your shell history:

```bash
kubectl create namespace truenas-csi
kubectl -n truenas-csi create secret generic truenas-csi-api-key --from-file=api-key=./api-key
```

My values file, with addresses replaced:

```yaml
truenas:
  url: "wss://<truenas-ip>"
  defaultPool: "<pool>"
  nfsServer: "<truenas-nfs-ip>"
  # one portal per driver installation
  iscsiPortal: "<truenas-iscsi-ip>:3260"
  # only for a self-signed certificate
  insecureSkipTLS: true
  existingSecret: truenas-csi-api-key
  existingSecretKey: api-key

storageClasses:
  - name: truenas-iscsi
    reclaimPolicy: Retain
    volumeBindingMode: WaitForFirstConsumer
    allowVolumeExpansion: true
    parameters:
      protocol: iscsi
      pool: <pool>
      datasetPath: <iscsi-parent-dataset>
      # match the filesystem of your existing volumes
      csi.storage.k8s.io/fstype: xfs
  - name: truenas-nfs
    reclaimPolicy: Retain
    volumeBindingMode: WaitForFirstConsumer
    allowVolumeExpansion: true
    mountOptions:
      - noatime
      - nfsvers=4
    parameters:
      protocol: nfs
      pool: <pool>
      datasetPath: <nfs-parent-dataset>

volumeSnapshotClass:
  enabled: true
  name: truenas-csi-snapshot
  deletionPolicy: Delete
```

I deploy it with ArgoCD from the chart in the Git repository at tag `v1.4.0`. That is the version I used for everything in this post. [v1.5.0](https://github.com/truenas/truenas-csi/releases/tag/v1.5.0) has been released since, and I have not tested it yet. With plain Helm, v1.4.0 is:

```bash
git clone --depth 1 --branch v1.4.0 https://github.com/truenas/truenas-csi.git
helm install truenas-csi truenas-csi/charts/truenas-csi -n truenas-csi -f values.yaml
```

Before touching real data, create one small claim and pod per StorageClass, write a file, and check that the dataset or zvol appears on TrueNAS. With `Retain`, deleting the test claim leaves the volume behind. Patch the test PVs to `Delete` first.

## Move one volume

Start with something unimportant. My pilot was Grafana Tempo: a single replica holding only traces.

### 1. Protect the old PV

```bash
kubectl patch pv <old-pv> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

With `Delete`, removing the claim in step 4 destroys your data.

### 2. Note what you are adopting

```bash
kubectl get pv <old-pv> -o jsonpath='{.spec.csi.volumeHandle}{"\n"}{.spec.csi.fsType}{"\n"}'
```

Find the full dataset path on TrueNAS with `zfs list`. For iSCSI, check that exactly one extent uses the zvol:

```bash
midclt call iscsi.extent.query | jq '.[] | select(.disk | test("<volume-name>")) | {name, disk}'
```

### 3. Stop the workload and take a snapshot

If ArgoCD or an operator manages the workload, read [Workloads that fight back](#workloads-that-fight-back) first. They can undo a manual scale.

```bash
kubectl -n <namespace> scale statefulset <name> --replicas=0
```

Wait until the pod and its VolumeAttachment are gone:

```bash
kubectl get volumeattachment | grep <old-pv>
```

On the node, the iSCSI session for the volume should be closed:

```bash
sudo iscsiadm -m session | grep <volume-name>
```

Both commands should print nothing. Then, on TrueNAS:

```bash
zfs snapshot <pool>/<parent>/<volume-name>@pre-truenas-csi
```

Taken after the stop, the snapshot is consistent. For a thick-provisioned zvol, the parent dataset needs enough free space for the snapshot, up to the data the zvol currently holds. Check that before you stop anything. Keep the snapshot until you trust the migrated volume, then destroy it, because it holds on to old blocks.

### 4. Swap the claim

A StatefulSet's `volumeClaimTemplates` cannot be edited, so delete the StatefulSet if its storage class has to change:

```bash
kubectl -n <namespace> delete statefulset <name>
kubectl -n <namespace> delete pvc <claim>
```

The new PV and claim:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: <app>-truenas
spec:
  capacity:
    storage: 20Gi
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: truenas-iscsi
  volumeMode: Filesystem
  claimRef:
    namespace: <namespace>
    name: <claim>
  csi:
    driver: csi.truenas.io
    volumeHandle: <pool>/<parent>/<volume-name>
    fsType: xfs
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: <claim>
  namespace: <namespace>
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: truenas-iscsi
  volumeName: <app>-truenas
  resources:
    requests:
      storage: 20Gi
```

```bash
kubectl create -f pv-pvc.yaml
```

A few details matter:

- **Keep the claim name** the workload expects.
- **Set `fsType`** to what the old PV had. The driver assumes `ext4` if it is missing, and my volumes were XFS.
- **Keep the size and access mode** of the old claim.
- **CHAP:** my targets do not use it. If yours do, the new PV also needs the credentials in `spec.csi.volumeAttributes`. The [upstream guide](https://github.com/truenas/truenas-csi/blob/v1.5.0/docs/reusing-volumes.md) lists the keys. They are stored in the PV in plain text.

### 5. Start and verify

Change the storage class in Git or in your Helm values, deploy, and scale back up. Then check the application, not only the pod status. A Ready pod on an empty directory looks fine to Kubernetes. Look for old data: old traces, old dashboards, a database log that reports a clean previous shutdown instead of initialising a new one.

### NFS is the same, only simpler

Use `storageClassName: truenas-nfs`, point `volumeHandle` at the dataset, leave out `fsType`, and add your mount options to the PV:

```yaml
  mountOptions: [noatime, nfsvers=4]
```

## Workloads that fight back

- **ArgoCD with self-heal** undoes your manual scaling. Pause automated sync in Git for the cutover and turn it back on afterwards.
- **Claims managed by ArgoCD:** create them with `kubectl create`, not `apply`. The last-applied annotation can make ArgoCD try to remove fields that are immutable.
- **Operators** undo a manual scale too. For the Prometheus stack I set `replicas: 0` and the new storage class in the Helm values, and let the operator recreate the StatefulSets.
- **Percona XtraDB Cluster:** the operator cannot change the claim template of an existing StatefulSet. I paused the cluster with `spec.pause: true`, changed the class, deleted the StatefulSet, swapped all three claims and unpaused. All three members came back with the same cluster state UUID.

To give you an idea of downtime: Loki was down for about 3 minutes, Authentik for about 6, the monitoring stack for about 11 and the database cluster for about 14.

## Rollback

Because the old PV is retained, you can bind it again:

1. Pause ArgoCD's automated sync if it manages the workload, scale to 0 and wait for the detach.
2. Delete the new claim and the new PV. For a StatefulSet, delete the StatefulSet too, because its storage class has to change back.
3. Release the old PV: `kubectl patch pv <old-pv> --type merge -p '{"spec":{"claimRef":null}}'`
4. Create the claim again with `volumeName: <old-pv>` and the old storage class.
5. Change the storage class back in Git or in your Helm values, deploy, and start the workload again. Then turn automated sync back on.

This changes which driver serves the volume. It does **not** undo writes. To get the old data back, you need the ZFS snapshot and `zfs rollback`.

## Removing democratic-csi

Once no claim uses the old storage classes:

1. Make one of the new classes the default. Mine is `truenas-nfs`: set `isDefault: true` on its entry under `storageClasses` in the values file, and remove the default from the old class. It uses `Retain`, so claims without a class now leave their dataset behind when deleted.
2. Delete old VolumeSnapshots while the old driver is still running. They belong to it and cannot be restored through the new one.
3. **Check what else your democratic-csi deployment installed.** My ArgoCD app also carried the snapshot controller and its CRDs, which truenas-csi needs. I moved those into their own app first. Deleting the CRDs would delete every VolumeSnapshot.
4. Remove the old releases, StorageClasses, VolumeSnapshotClasses, CSIDriver objects and RBAC.
5. Keep the iSCSI portals, targets, extents and NFS shares on TrueNAS. The adopted volumes use them.

For cleanup afterwards: a `Released` PV left over from a move points at the same dataset as your new, live volume. **Never use the list of `Released` PVs to decide what to destroy on TrueNAS.** Compare the datasets with the PVs that are `Bound`.

## What I have not tested

- **A NAS outage.** In v1.4.0, the driver pods could not start while TrueNAS was unreachable, so iSCSI volumes could not be detached until it was back ([#97](https://github.com/truenas/truenas-csi/issues/97)). v1.5.0 fixes this, but I have tested neither version in an outage. My NAS is a VM on the same hypervisor as most of the nodes, so I accepted the risk. Before planned NAS maintenance, scale iSCSI workloads to 0.
- **Long-term behaviour.** The driver is young. Read the [open issues](https://github.com/truenas/truenas-csi/issues) before you start, including [#98](https://github.com/truenas/truenas-csi/issues/98) about iSCSI targets not being limited to the node that uses them.

## Takeaway

The migration I expected to be a large copy job was mostly careful bookkeeping: which claim belongs to which zvol, who is still writing to it, and what will try to recreate it behind your back. Get those three right, start with a volume you do not care about, and the data can stay where it is.
