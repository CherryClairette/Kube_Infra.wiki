# How to seal a secret (Sealed Secrets)

## What this is

Plain Kubernetes `Secret` objects are only base64, so they must never go into Git.
A `SealedSecret` is an encrypted version of a Secret. It is safe to commit.
Only the controller inside the cluster can decrypt it, and it then creates the real `Secret`.

```
Secret (plain, local only) --kubeseal--> SealedSecret (in Git) --Argo CD--> cluster --controller--> Secret
```

- Controller: `sealed-secrets-controller`, namespace `kube-system`, version v0.41.2
- Deployed by Argo CD from `argocd/components/sealed-secrets/`
- CLI: `kubeseal` v0.41.2 (keep the CLI and controller versions the same)

## Rules

1. **Never commit a plain Secret** (not even a `--dry-run` output file). Only commit the sealed file.
2. **Never commit the sealing key backup.**
3. A SealedSecret is bound to its **name and namespace** (strict scope). Renaming it or moving it to another namespace makes it fail to decrypt. Seal again instead.

## Prerequisites

| Where | What | Check |
|---|---|---|
| kube-1 (EC2) | `kubectl` with cluster access | `kubectl get nodes` |
| kube-1 (EC2) | `kubeseal` for the right CPU type | `uname -m`, then `kubeseal --version` |
| Cluster | controller running | `kubectl -n kube-system get pods -l name=sealed-secrets-controller` |

Connect to kube-1 from your laptop:

```bash
make connect INSTANCE=<instance-id>
```

> If `kubeseal` says `Exec format error`, you installed the wrong architecture.
> `aarch64` needs the `linux-arm64` tarball, `x86_64` needs `linux-amd64`.

> If `kubeseal` says `no endpoints available for service "sealed-secrets-controller"`,
> the controller pod is not ready. Fix that first.

## Seal a secret

Run on kube-1. Replace `my-secret`, `my-namespace`, and the key/value.

1. Build the Secret locally without sending it to the cluster and seal it:

   ```bash
   kubectl create secret generic my-secret \
     --namespace my-namespace \
     --from-literal=password='S3cr3t!' \
     --dry-run=client -o yaml \
   | kubeseal --controller-name sealed-secrets-controller \
              --controller-namespace kube-system \
              --format yaml > my-secret-sealed.yaml
   ```

   Always pass `--namespace`: the namespace is part of what is encrypted.
   Do not save the plain Secret to a file. The pipe keeps it in memory only.

2. Check the output. It must contain `kind: SealedSecret` and `encryptedData`, and **no** readable value.

   ```bash
   cat my-secret-sealed.yaml
   ```

3. Copy `my-secret-sealed.yaml` to your laptop (or paste its content into a new file in the repo).
   It is safe to copy and paste because it is encrypted.

4. Put it in a component folder that Argo CD already syncs, for example
   `argocd/components/<component>/base/my-secret-sealed.yaml`, and list it under `resources:`
   in that folder's `kustomization.yaml`.

5. Open a PR to `dev`. After merge, Argo CD syncs it.

## Verify

On kube-1:

```bash
kubectl -n my-namespace get sealedsecret my-secret
kubectl -n my-namespace get secret my-secret
kubectl -n my-namespace get secret my-secret -o jsonpath='{.data.password}' | base64 -d
```

- The `Secret` appears: it works.
- No `Secret`: read the reason with `kubectl -n my-namespace describe sealedsecret my-secret`
  and `kubectl -n kube-system logs deploy/sealed-secrets-controller`.

The controller owns the Secret. Deleting the SealedSecret from Git (with prune on) deletes the Secret too.

## Sealing without cluster access (optional)

Fetch the public certificate once on kube-1. The certificate is public and safe to share:

```bash
kubeseal --controller-name sealed-secrets-controller --controller-namespace kube-system --fetch-cert > sealed-secrets-cert.pem
```

Then seal anywhere with `kubeseal --cert sealed-secrets-cert.pem ...` (same pipe as above).

## Update a secret

Seal the new value again with the same name and namespace, replace the file, and open a PR.
You cannot edit `encryptedData` by hand.

## Back up and restore the sealing key

The controller's private key lives in the cluster as a Secret. If the cluster is lost
and you have no backup, every SealedSecret in Git becomes unreadable.

Back up (on kube-1), then move the file **outside the cluster** and delete the copy on the node:

```bash
kubectl -n kube-system get secret -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > sealed-secrets-key.yaml
```

- Backup location: **<fill in: where the team stores it>**
- The controller creates a new key every 30 days by default and keeps the old ones.
  Take a new backup after each rotation, or at least every month.

Restore on a new cluster, before sealing anything new:

```bash
kubectl apply -f sealed-secrets-key.yaml
kubectl -n kube-system rollout restart deploy/sealed-secrets-controller
```

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Exec format error` | wrong CPU type for `kubeseal` | download the matching tarball |
| `no endpoints available` | controller not ready | check pod, Argo app, controller logs |
| `no key could decrypt secret` | sealed for another cluster, name, or namespace | seal again with the right name and namespace |
| SealedSecret exists, no Secret | decrypt error | `describe sealedsecret` and controller logs |
