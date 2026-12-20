# Updating Talos Cluster

```bash
# Preflight
talosctl --talosconfig ./secrets/talosconfig --endpoints 192.168.1.190 health
talosctl --talosconfig ./secrets/talosconfig --endpoints 192.168.1.190 version -n 192.168.1.190,192.168.1.191
kubectl --kubeconfig ./secrets/kubeconfig get nodes -o wide

# Upgrade control plane
talosctl --talosconfig ./secrets/talosconfig --endpoints 192.168.1.190 \
  upgrade -n 192.168.1.190 \
  --image factory.talos.dev/metal-installer/376567988ad370138ad8b2698212367b8edcb69b5fd68c80be1f2ec7d603b4ba:v1.14.8
talosctl --talosconfig ./secrets/talosconfig --endpoints 192.168.1.190 health

# Upgrade worker
talosctl --talosconfig ./secrets/talosconfig --endpoints 192.168.1.190 \
  upgrade -n 192.168.1.191 \
  --image factory.talos.dev/metal-installer/ee21ef4a5ef808a9b7484cc0dda0f25075021691c8c09a276591eedb638ea1f9:v1.14.8
```

# Upgrade Kubernetes

```bash
# Dry-run the plan (pick target; latest is v1.38.0, confirm it's supported by your Talos/K8s matrix)
talosctl --talosconfig ./secrets/talosconfig --endpoints 192.168.1.190 -n 192.168.1.190 upgrade-k8s --to 1.38.0 --dry-run

# Run the upgrade (remove --dry-run; pre-pulls images and upgrades kubelets by default)
talosctl --talosconfig ./secrets/talosconfig --endpoints 192.168.1.190 -n 192.168.1.190 upgrade-k8s --to 1.38.0

# Verify
kubectl --kubeconfig ./secrets/kubeconfig get nodes -o wide
talosctl --talosconfig ./secrets/talosconfig --endpoints 192.168.1.190 -n 192.168.1.190,192.168.1.191 version
```
