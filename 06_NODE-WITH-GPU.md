# Add Talos node with nvidia GPU

## Preparing the k8s node

1. Install Talos in the PC
1. Find the IP address of the Talos node (console output or check your router's DHCP leases)
1. Get the disk identifier for the PC (usually `/dev/nvme1n1`) and the network interface name (usually `enp42s0`):

```bash
talosctl get disks --insecure --nodes <node-ip>
talosctl get links --insecure --nodes <node-ip>
```

1. In the `output_config/worker_gpu.yaml` file, update the fields:

```yaml
machine.network.hostname: <desired-hostname-for-node> - e.g.: talos-gpu-1 (or define it on v1alpha1/HostnameConfig CR)
machine.network.interfaces[0].interface: enp42s0 # Ensure this matches the interface name found earlier
machine.network.interfaces[0].addresses: <desired-ip-address-for-node>/24 - e.g.: 192.168.1.192/24
machine.install.disk: /dev/nvme1n1 # Ensure this matches the disk identifier found earlier
```

1. Bootstrap the node to join the cluster:

```bash
talosctl apply-config --insecure --nodes <node-ip> --file homelab/output_config/worker_gpu.yaml
```

1. Or update the node config with

```bash
curl -sX POST --data-binary @homelab/schematic-gpu.yaml https://factory.talos.dev/schematics # Get GPU_SCHEMATIC_ID

talosctl --talosconfig secrets/talosconfig apply-config -n 192.168.1.192 -f homelab/output_config/worker_gpu.yaml
talosctl --talosconfig secrets/talosconfig upgrade -n 192.168.1.192 --image factory.talos.dev/metal-installer/<GPU_SCHEMATIC_ID>:v1.14.8
```

1. Patch GPU node to load nvidia modules

```bash
talosctl --talosconfig secrets/talosconfig patch mc -n 192.168.1.192 --patch @resources/gpu-worker-patch.yaml
talosctl -n 192.168.1.192 get extensions
```

1. Expose GPU to k8s

```bash
kubectl --kubeconfig secrets/kubeconfig apply -f resources/nvidia-runtime-class.yaml

helm --kubeconfig secrets/kubeconfig repo add nvdp https://nvidia.github.io/k8s-device-plugin && helm repo update
helm --kubeconfig secrets/kubeconfig upgrade --install nvidia-device-plugin nvdp/nvidia-device-plugin -n kube-system --set runtimeClassName=nvidia

kubectl --kubeconfig secrets/kubeconfig label node talos-gpu-1 nvidia.com/gpu.present=true --overwrite
kubectl --kubeconfig secrets/kubeconfig -n kube-system rollout status ds/nvidia-device-plugin
# OR: helm --kubeconfig secrets/kubeconfig -n kube-system upgrade nvidia-device-plugin nvdp/nvidia-device-plugin --reuse-values --set nfd.enabled=true

kubectl --kubeconfig secrets/kubeconfig describe node talos-gpu-1 | grep -A8 'Capacity:' # Verify: nvidia.com/gpu: 1
```

## Deploying an example App using nvidia GPU

1. Deploy Ollama (pinned to GPU node)

```bash
kubectl --kubeconfig secrets/kubeconfig apply -f resources/ollama.yaml

kubectl --kubeconfig secrets/kubeconfig -n demo rollout status deploy/ollama

kubectl --kubeconfig secrets/kubeconfig -n demo exec deploy/ollama -- ollama pull qwen2.5:7b-instruct

kubectl --kubeconfig secrets/kubeconfig -n demo exec deploy/ollama -- ollama ps # Expect 100% GPU
```

1. Verify and use

```bash
kubectl --kubeconfig secrets/kubeconfig describe node talos-gpu-1 | grep -A10 'Allocated' # Check "nvidia.com/gpu" requested 1

# Terminal 1
kubectl --kubeconfig secrets/kubeconfig -n demo port-forward svc/ollama 11434:11434

# Terminal 2
kubectl --kubeconfig secrets/kubeconfig -n demo exec -it deploy/ollama -- \
  nvidia-smi --query-gpu=timestamp,utilization.gpu,utilization.memory,memory.used,memory.total,power.draw \
  --format=csv -l 1

# Terminal 3
curl http://localhost:11434/api/generate -d '{"model":"qwen2.5:7b-instruct","prompt":"hello, write a 1000-word story about a robot","stream":false}'
```
