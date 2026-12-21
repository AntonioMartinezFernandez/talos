# Accessing ghcr private images

```bash
kubectl --kubeconfig secrets/kubeconfig -n demo create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io \
  --docker-username=antoniomartinezfernandez \
  --docker-password=<PAT_WITH_PULL_PERMISSIONS>

kubectl --kubeconfig secrets/kubeconfig -n demo patch deploy web \
  -p '{"spec":{"template":{"spec":{"imagePullSecrets":[{"name":"ghcr-pull"}]}}}}'
```
