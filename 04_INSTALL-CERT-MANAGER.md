# Install cert-manager and create certificate for the example App

## Install cert-manager

```bash
helm repo add jetstack https://charts.jetstack.io --force-update
KUBECONFIG=secrets/kubeconfig helm upgrade --install cert-manager jetstack/cert-manager \
  -n cert-manager --create-namespace \
  --version v1.22.0 \
  --set crds.enabled=true \
  --set config.apiVersion="controller.config.cert-manager.io/v1alpha1" \
  --set config.kind="ControllerConfiguration" \
  --set config.enableGatewayAPI=true

kubectl --kubeconfig secrets/kubeconfig -n cert-manager rollout status deploy/cert-manager
kubectl --kubeconfig secrets/kubeconfig -n cert-manager get pods
```

## Creating certificate for the example App

1. Create the cluster issuer

```bash
kubectl --kubeconfig secrets/kubeconfig apply -f resources/example-app-cluster-issuer.yaml
```

2. Update the Gateway to terminate TLS (cert-manager creates the cert/secret)

cert-manager watches Gateways annotated with cert-manager.io/cluster-issuer and issues a Certificate for tls.certificateRefs.
Keep the http (80) listener (needed for HTTP-01).
Apply this (replaces the Gateway; keep your LB IP annotation)

```yaml
kubectl --kubeconfig secrets/kubeconfig apply -f resources/example-app-gw-patch-https.yaml
```

3. Bind the HTTPRoute to HTTPS (and optionally redirect HTTP→HTTPS)

Update HTTPRoute to attach to https (so the app serves over TLS). Optional redirect on http is safe because the ACME solver creates a more-specific /.well-known/acme-challenge/... HTTPRoute that wins

```yaml
kubectl --kubeconfig secrets/kubeconfig apply -f resources/example-app-gw-httproute-patch.yaml
```
