# EFS Storage

AWS EFS provides shared persistent storage for the cluster via the NFS subdir external provisioner.
EFS is pre-mounted on all three nodes at `/mnt/efs` by the school's environment.

- **Filesystem ID:** `fs-0c00794798689ba22`
- **NFS endpoint:** `fs-0c00794798689ba22.efs.eu-west-2.amazonaws.com`
- **StorageClass:** `efs-sc` (default, ReadWriteMany, reclaimPolicy: Retain)

No IAM role or OIDC setup is required. The provisioner mounts EFS directly over NFS from within the cluster.

## Storage quota

Each group is limited to **20 GB** (soft limit; hard limit at 40 GB makes the volume read-only).
Check current usage from any node: `sudo du -sh /mnt/efs`

## Setup checklist

No manual AWS setup required — the provisioner deploys fully via ArgoCD.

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