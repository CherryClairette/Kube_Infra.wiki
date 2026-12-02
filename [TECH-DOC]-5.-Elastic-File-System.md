# EFS Storage

AWS EFS provides shared persistent storage for the cluster via the EFS CSI driver.

## Storage quota

Each access point group is limited to **20 GB**. This is enforced at the EFS access point level via the `gidRangeStart`/`gidRangeEnd` parameters in the `efs-sc` StorageClass.

To increase or change this limit, edit [`argocd/components/efs-csi/base/storageclass.yaml`](../argocd/components/efs-csi/base/storageclass.yaml).

## Setup checklist

Before the StorageClass becomes functional, the following must be completed by someone with AWS admin access:

1. **Create the EFS filesystem** and replace `fs-REPLACE_ME` in `storageclass.yaml` with the real ID.
2. **Create mount targets** in each subnet the worker nodes use.
3. **Create IAM role** `efs-csi-controller-role` with the `AmazonEFSCSIDriverPolicy` and an OIDC trust policy for the `efs-csi-controller-sa` service account.
4. **Update the role ARN** in `argocd/components/efs-csi/base/kustomization.yaml` (`eks.amazonaws.com/role-arn`).

## Persistence test

Run on EC2 (kube-1):

```bash
kubectl apply -f argocd/components/efs-csi/base/test-pvc.yaml
kubectl apply -f argocd/components/efs-csi/base/test-pod.yaml
kubectl wait --for=condition=Ready pod/efs-test-pod --timeout=60s

# Write a file
kubectl exec efs-test-pod -- cat /data/test.txt

# Delete and recreate
kubectl delete pod efs-test-pod
kubectl apply -f argocd/components/efs-csi/base/test-pod.yaml
kubectl wait --for=condition=Ready pod/efs-test-pod --timeout=60s

# Confirm data survived
kubectl exec efs-test-pod -- cat /data/test.txt
# Expected output: EFS mount works
```