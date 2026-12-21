# Talos Linux

Talos Linux is a modern, secure, and immutable operating system designed specifically for running Kubernetes clusters. This repository provides configuration files and instructions to set up a single-node Talos cluster on Proxmox.

Tools:

- [Talos CLI](https://formulae.brew.sh/formula/talosctl)
- [kubectl](https://formulae.brew.sh/formula/kubernetes-cli)
- [Helm](https://formulae.brew.sh/formula/helm)
- [cilium CLI](https://formulae.brew.sh/formula/cilium-cli)

## Resources

- [Install k8s Cluster Assets](./assets/README.md)

- [Talos Linux Official Documentation](https://docs.siderolabs.com/talos/v1.11/platform-specific-installations/virtualized-platforms/proxmox)
- [Deploy Cilium CLI on Talos](https://cilium.io/blog/2023/09/28/cilium-cli-talos/)
- [Having fun with Cilium (BGP)](https://medium.com/@rob.de.graaf88/having-fun-with-cilium-bgp-talos-and-unifi-cloud-gateway-ultra-111ffb39757e)

## Build and download the Talos boot media

### Control plane (amd64, with QEMU guest agent)

```bash
mkdir -p ~/homelab/talos && cd ~/homelab/talos

cat > schematic-cp.yaml <<'EOF'
customization:
  systemExtensions:
    officialExtensions:
      - siderolabs/qemu-guest-agent
EOF

curl -s -X POST --data-binary @schematic-cp.yaml https://factory.talos.dev/schematics
# {"id":"<CP_SCHEMATIC_ID>"}   <-- copy this value

export TALOS_VERSION=v1.14.2
export CP_SCHEMATIC_ID=<paste-id-here>

# ISO to upload to Proxmox
curl -LO https://factory.talos.dev/image/${CP_SCHEMATIC_ID}/${TALOS_VERSION}/metal-amd64.iso
```

Upload the ISO to Proxmox (_Datacenter → Storage → ISO Images_).

### Raspberry Pi (arm64)

The default "vanilla" Raspberry Pi schematic ID is published in the Talos docs:

```bash
export PI_SCHEMATIC_ID=ee21ef4a5ef808a9b7484cc0dda0f25075021691c8c09a276591eedb638ea1f9

curl -LO https://factory.talos.dev/image/${PI_SCHEMATIC_ID}/${TALOS_VERSION}/metal-arm64.raw.xz
xz -d metal-arm64.raw.xz
```

> **Hardware note:** Talos officially tests the generic Raspberry Pi image on the **Pi 4**. A Pi 5 should be treated as community-tested. For a Pi 4, update the bootloader EEPROM once (Raspberry Pi Imager → _Misc utility images_ → _Bootloader_), boot it, wait for the green LED to blink rapidly, then power off.

Write the image to the SD card or USB SSD. **Double-check the device name, `dd` will overwrite it without asking.**

```bash
   sudo diskutil list # Identify your SD card (e.g., /dev/disk4)
   sudo diskutil eraseDisk FAT32 raspi MBRFormat /dev/<diskN> # Replace <diskN> with your SD card identifier
   sudo diskutil unmountDisk /dev/<diskN> # Replace <diskN> with your SD card identifier
   sudo dd if=metal-arm64.raw of=/dev/<diskN> conv=fsync bs=4M # Replace <diskN> with your SD card identifier
```

## Get disks information for the VM and the Pi

Once the machines are running (see steps below), start the VM and the Pi. Both show a Talos console in _maintenance mode_ with their IP. Confirm the install disks:

```bash
# Get the IP addresses of the Talos nodes from the console output or your router's DHCP leases
export DHCP_MASTER_IP=192.168.1.40
export DHCP_PI_IP=192.168.1.41

talosctl -n $DHCP_MASTER_IP get disks --insecure
talosctl -n $DHCP_PI_IP get disks --insecure
```

Typical results: `/dev/sda` (Proxmox VirtIO SCSI) or `/dev/vda` (VirtIO block), and `/dev/mmcblk0` (SD card) or `/dev/sda` (USB SSD) on the Pi. Adjust the patches below if yours differ.

## Control Plane Setup Guide (using VM on Proxmox)

1. Install talosctl (`brew install talosctl`)
2. Create Proxmox VM with the following specifications:
   - OS Type: Linux
   - Disk Size: 20 GB
   - CPU: 4 cores
   - RAM: 4096 MB
   - QEMU Guest Agent: Enabled
   - Network: Bridged mode (ensure it can get an IP via DHCP) (\*) You can also set a passthrough NIC if needed
3. Mount Talos ISO and boot from it (Talos ISO created in the previous step)
4. Find the IP address of the Talos node (console output)
5. Set the Talos node IP address:

```bash
export DHCP_MASTER_IP=<ip-address-from-console>
export MASTER_NODE_IP=<desired-talos-node-ip>
```

6. Generate secrets for the Talos cluster:

```bash
talosctl gen secrets
```

7. Generate Talos configuration files (IMPORTANT: make sure to customize the `talos-cluster-config.yaml` before running this command, for example publishing the cilium-gateway-api-helm-template.yaml file generated above as a github gist and referencing it in the `talos-cluster-config.yaml` file):

```bash
talosctl gen config talos-proxmox-cluster https://$MASTER_NODE_IP:6443 \
   --with-secrets secrets.yaml \
   --config-patch @talos-cluster-config.yaml \
   --output output_config
```

8. Remove the `node-role.kubernetes.io/control-plane: NoSchedule` taint from the `output_config/controlplane.yaml` file if you want to schedule workloads on the control plane node.

9. Validate the `output_config/controlplane.yaml` file:

```bash
talosctl validate --config output_config/controlplane.yaml --mode metal
```

10. Apply the Talos configuration to the control plane (the only node in this case):

```bash
talosctl apply-config --insecure --nodes $DHCP_MASTER_IP --file output_config/controlplane.yaml
```

11. Wait until the node reboots and gets the desired IP address

12. Bootstrap the cluster:

```bash
talosctl --nodes 192.168.1.190 bootstrap
talosctl --nodes 192.168.1.190 services # etcd should be ready
```

13. Get the kubeconfig and put it in `~/.kube/config`:

```bash
talosctl \
  --endpoints 192.168.1.190 \
  --nodes 192.168.1.190 \
  kubeconfig ~/.kube/config \
  --force \
  --merge=false
```

## Worker Node Setup Guide (using Raspberry Pi)

1. Update the Raspberry Pi EPROM to the latest version using the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) and selecting Misc utility images under the Operating System tab. Power the Raspberry Pi on with the SD card recently flashed, and wait at least 10 seconds. If successful, the green LED light will blink rapidly (forever), otherwise an error pattern will be displayed. If an HDMI display is attached to the port closest to the power/USB-C port, the screen will display green for success or red if a failure occurs.
1. Download the Talos image for Raspberry Pi (check last version at [Talos Linux Image Factory](https://factory.talos.dev/))
   ```bash
   curl -LO https://factory.talos.dev/image/ee21ef4a5ef808a9b7484cc0dda0f25075021691c8c09a276591eedb638ea1f9/v1.14.2/metal-arm64.raw.xz
   xz -d metal-arm64.raw.xz
   ```
1. Flash the Talos image to the SD card
   ```bash
   sudo diskutil list # Identify your SD card (e.g., /dev/disk4)
   sudo diskutil eraseDisk FAT32 raspi MBRFormat /dev/<diskN> # Replace <diskN> with your SD card identifier
   sudo diskutil unmountDisk /dev/<diskN> # Replace <diskN> with your SD card identifier
   sudo dd if=metal-arm64.raw of=/dev/<diskN> conv=fsync bs=4M # Replace <diskN> with your SD card identifier
   ```
1. Insert the SD card into the Raspberry Pi and power it on
1. Find the IP address of the Talos node (console output or check your router's DHCP leases)
1. Get the disk identifier for the Raspbberry Pi (usually `/dev/mmcblk0`) and the network interface name (usually `end0`):
   ```bash
   talosctl get disks --insecure --nodes <raspberry-pi-ip>
   talosctl get links --insecure --nodes <raspberry-pi-ip>
   ```
1. In the `output_config/worker.yaml` file, update the fields:

```
machine.network.hostname: <desired-hostname-for-raspberry-pi> - e.g.: talos-raspi-1 (or define it on v1alpha1/HostnameConfig CR at the bottom)
machine.network.interfaces[0].interface: end0 # Ensure this matches the interface name found earlier
machine.network.interfaces[0].addresses: <desired-ip-address-for-raspberry-pi>/24 - e.g.: 192.168.1.191/24
machine.install.disk: /dev/mmcblk0 # Ensure this matches the disk identifier found earlier
```

1. Bootstrap the node to join the cluster:
   ```bash
   talosctl apply-config --insecure --nodes <raspberry-pi-ip> --file output_config/worker.yaml
   ```

## Util commands for Talos Cluster Management

Commands to bootstrap and manage the Talos cluster:

```bash
export TALOSCONFIG=output_config/talosconfig # Configure talosctl to use the generated talosconfig
cp output_config/talosconfig ~/.talos/config # Optional: copy talosconfig to default location

talosctl config contexts # List contexts
talosctl config endpoint $MASTER_NODE_IP # Define the endpoint
talosctl bootstrap -n $MASTER_NODE_IP # Bootstrap the cluster
talosctl kubeconfig -n $MASTER_NODE_IP # Get kubeconfig and put it in ~/.kube/config
talosctl dashboard -n $MASTER_NODE_IP # Access Talos dashboard

talosctl -n <node-ip> reset # (*) Remove a node from the cluster (if needed)
```

To update the configuration of the node (not use `--insecure`):

```bash
talosctl apply-config -f output_config/controlplane.yaml -n $MASTER_NODE_IP

# Example:
talosctl --context talos-proxmox-cluster apply-config -f output_config/controlplane.yaml -n 192.168.1.190
```

For testing purposes, you can run an nginx pod:

```bash
kubectl run nginx --image=nginx --port=80
kubectl port-forward pod/nginx 8080:80

curl http://localhost:8080

kubectl delete pod/nginx
```

## Update Talos cluster

```bash
# Upgrade Talos version
talosctl --context talos-proxmox-cluster upgrade -n <CONTROL_PLANE_IP_ADDRESS>
talosctl --context talos-proxmox-cluster upgrade -n <NODE_IP_ADDRESS>

# Upgrade k8s version
talosctl --context talos-proxmox-cluster upgrade-k8s -n <CONTROL_PLANE_IP_ADDRESS>
```
