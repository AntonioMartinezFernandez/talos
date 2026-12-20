# Install Cilium (with Gateway API and L2 IPAM)

- Pick a free LAN IP range for LoadBalancers (L2/ARP, MetalLB-like), e.g. 192.168.1.200-192.168.1.220 (reserve in your DHCP)
- Confirm NIC names on each node (for L2 announcements):
  talosctl --talosconfig ./secrets/talosconfig -n 192.168.1.190,192.168.1.191 get links
- Have helm installed. This is disruptive (CNI swap = pod IP changes/restarts); do it in a maintenance window.

1. Install Gateway API CRDs (required before Cilium Gateway API)

```bash
kubectl --kubeconfig ~/.kube/talos apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.5.0/standard-install.yaml
# optional (GRPCRoute/TLSRoute etc): .../experimental-install.yaml
kubectl --kubeconfig ~/.kube/talos get crd | grep gateway
```

2. Install Cilium (Helm) — replaces kube-proxy, enables Gateway API + LB-IPAM + L2

```bash
helm repo add cilium https://helm.cilium.io/
helm repo update
helm install cilium cilium/cilium --version 1.20.6 -n kube-system \
  --set ipam.mode=kubernetes \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=localhost \
  --set k8sServicePort=7445 \
  --set cgroup.autoMount.enabled=false \
  --set cgroup.hostRoot=/sys/fs/cgroup \
  --set securityContext.capabilities.ciliumAgent="{CHOWN,KILL,NET_ADMIN,NET_RAW,IPC_LOCK,SYS_ADMIN,SYS_RESOURCE,DAC_OVERRIDE,FOWNER,SETGID,SETUID}" \
  --set securityContext.capabilities.cleanCiliumState="{NET_ADMIN,SYS_ADMIN,SYS_RESOURCE}" \
  --set bpf.hostLegacyRouting=true \
  --set gatewayAPI.enabled=true \
  --set l2announcements.enabled=true \
  --set externalIPs.enabled=true \
  --set 'devices={ens16,end0}'
```

Notes: k8sServiceHost/Port = Talos KubePrism (required for kube-proxy replacement). bpf.hostLegacyRouting=true is needed on Talos (host-DNS forwarding is on by default). devices is a glob for your NICs — adjust to what step 0 shows. (No SYS_MODULE; Talos forbids kernel-module loading.)

3. Disable flannel + kube-proxy in Talos machine config (both nodes)

```bash
talosctl --talosconfig secrets/talosconfig --endpoints 192.168.1.190 patch machineconfig -n 192.168.1.190 --patch @resources/patch-cilium.yaml
talosctl --talosconfig secrets/talosconfig --endpoints 192.168.1.190 patch machineconfig -n 192.168.1.191 --patch @resources/patch-cilium.yaml # in case of KubeProxyConfig message error, comment the first config part in the patch-cilium.yaml file, apply the config in the worker, and uncomment again

talosctl --talosconfig secrets/talosconfig --endpoints 192.168.1.190 reboot -n 192.168.1.190   # wait Ready/healthy
talosctl --talosconfig secrets/talosconfig --endpoints 192.168.1.190 reboot -n 192.168.1.191
```

4. Verify

```bash
kubectl --kubeconfig secrets/kubeconfig -n kube-system get pods -o wide
# Check: cilium/cilium-operator Running; no kube-flannel/kube-proxy

KUBECONFIG=secrets/kubeconfig cilium status
```

If kube-flannel or kube-proxy DAemonSets are still running, then:

```bash
# 1. Remove the leftover DaemonSets (and their RBAC/config) so they stop fighting Cilium:
kubectl --kubeconfig secrets/kubeconfig -n kube-system delete ds kube-flannel kube-proxy
kubectl --kubeconfig secrets/kubeconfig -n kube-system delete cm kube-flannel-cfg kube-proxy --ignore-not-found
kubectl --kubeconfig secrets/kubeconfig -n kube-system delete sa kube-flannel kube-proxy --ignore-not-found
kubectl --kubeconfig secrets/kubeconfig -n kube-system delete clusterrolebinding kube-flannel kube-proxy --ignore-not-found
kubectl --kubeconfig secrets/kubeconfig -n kube-system delete clusterrole kube-flannel kube-proxy --ignore-not-found

#2. Re-apply the same patch on 192.168.1.191 to be safe (ignore if it reports “no change”/not present), then confirm no flannel/proxy returns:
talosctl ... patch machineconfig -n 192.168.1.191 --patch @resources/patch-cilium.yaml

# 3. Verify
kubectl -n kube-system get ds # shows only cilium/cilium-envoy
KUBECONFIG=secrets/kubeconfig cilium status # OK; nodes Ready; pod networking still works (CoreDNS already Running).
```

5. LB IPAM (MetalLB-like IP assignment) + L2 announcements

```bash
kubectl --kubeconfig secrets/kubeconfig apply -f resources/lb-pool.yaml -f resources/l2-policy.yaml
```

IMPORTANT: To assign a specific IP to a specific LB (like MetalLB): annotate the Service:

```yaml
metadata:
  annotations:
    lbipam.cilium.io/ips: '192.168.1.201'

# (or split into multiple pools with serviceSelector.matchLabels / io.kubernetes.service.name)
```

6. Replace Ingress with Gateway API (Cilium)

Cilium's Gateway API controller provisions a LoadBalancer Service for a Gateway.

Example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata: { name: cilium }
spec:
  controllerName: io.cilium/gateway-controller
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata: { name: public-gw, namespace: default }
spec:
  gatewayClassName: cilium
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes: { namespaces: { from: Same } }
```

7. Verify

```bash
   kubectl --kubeconfig ~/.kube/talos get nodes -o wide
   kubectl --kubeconfig ~/.kube/talos -n kube-system get ds,deploy | grep cilium
   kubectl --kubeconfig ~/.kube/talos get ciliumloadbalancerippools,ciliuml2announcementpolicies
   kubectl --kubeconfig ~/.kube/talos get gatewayclass,gateway,httproute -A
```

- Don't re-enable flannel/kube-proxy. If you need BGP instead of L2 later, Cilium supports it (separate config)
