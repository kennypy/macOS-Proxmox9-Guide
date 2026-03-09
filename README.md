# macOS on Proxmox VE 9 — Complete Installation Guide

A comprehensive, step-by-step guide for installing and running macOS (Sonoma / Sequoia) as a virtual machine on Proxmox VE 9 using OpenCore and KVM.

> **Disclaimer:** Running macOS on non-Apple hardware may violate Apple's EULA. This guide is provided for educational purposes. You should own genuine Apple hardware or use this for legitimate development/testing purposes. Proceed at your own risk.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Prepare the Proxmox Host](#prepare-the-proxmox-host)
3. [Download the macOS Installer](#download-the-macos-installer)
4. [Download OpenCore ISO](#download-opencore-iso)
5. [Create the Virtual Machine](#create-the-virtual-machine)
6. [Configure VM Hardware](#configure-vm-hardware)
7. [Add Required QEMU Arguments](#add-required-qemu-arguments)
8. [Install macOS](#install-macos)
9. [Post-Installation](#post-installation)
10. [GPU Passthrough (Optional)](#gpu-passthrough-optional)
11. [Performance Tuning](#performance-tuning)
12. [Troubleshooting](#troubleshooting)
13. [Credits & Resources](#credits--resources)

---

## Prerequisites

### Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **CPU** | Intel with SSE4.2 (Penryn+) or AMD Ryzen | Intel 8th Gen+ / AMD Ryzen 3000+ |
| **RAM** | 8 GB (host) | 32 GB+ (host) |
| **Storage** | 64 GB free | 128 GB+ NVMe/SSD |
| **GPU** (passthrough) | AMD RX 460+ | AMD RX 580 / RX 5700 / RX 6600+ |

> **Note:** NVIDIA GPUs are **not supported** by macOS since High Sierra (web drivers were dropped). Only AMD GPUs work for passthrough.

### Software Requirements

- **Proxmox VE 9.x** installed and up to date
- A working internet connection on the Proxmox host
- SSH or shell access to the Proxmox host

### Supported macOS Versions

| macOS Version | Status |
|---------------|--------|
| Ventura (13) | Fully supported |
| Sonoma (14) | Fully supported |
| Sequoia (15) | Supported (latest OpenCore required) |

---

## Prepare the Proxmox Host

### 1. Update Proxmox

```bash
apt update && apt full-upgrade -y
reboot
```

### 2. Verify IOMMU Support (required for passthrough)

If you plan to use GPU passthrough, ensure IOMMU is enabled.

**For Intel CPUs**, add to `/etc/default/grub`:

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on iommu=pt"
```

**For AMD CPUs**:

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet amd_iommu=on iommu=pt"
```

Then update GRUB and reboot:

```bash
update-grub
reboot
```

Verify IOMMU is active:

```bash
dmesg | grep -e DMAR -e IOMMU
```

### 3. Load Required Kernel Modules

Add the VFIO modules (needed for passthrough):

```bash
cat >> /etc/modules << EOF
vfio
vfio_iommu_type1
vfio_pci
EOF
```

Update initramfs and reboot:

```bash
update-initramfs -u -k all
reboot
```

---

## Download the macOS Installer

We use the `fetch-macOS-v2.py` script from the [OpenCore Legacy Patcher](https://github.com/kholia/OSX-KVM) project.

### 1. Install Dependencies

```bash
apt install -y python3 python3-pip dmg2img
```

### 2. Fetch the macOS Installer

```bash
cd /tmp
git clone --depth 1 https://github.com/kholia/OSX-KVM.git
cd OSX-KVM
./fetch-macOS-v2.py
```

You will be presented with a menu of available macOS versions. Select the version you want (e.g., Sonoma or Sequoia).

### 3. Convert the Installer to an IMG

```bash
dmg2img -i BaseSystem.dmg BaseSystem.img
```

### 4. Move the Installer to Proxmox Storage

```bash
mv BaseSystem.img /var/lib/vz/template/iso/BaseSystem.img
```

---

## Download OpenCore ISO

Download the latest OpenCore ISO built for Proxmox/KVM from the [thenickdude/KVM-Opencore](https://github.com/thenickdude/KVM-Opencore/releases) releases page.

```bash
cd /var/lib/vz/template/iso/
wget https://github.com/thenickdude/KVM-Opencore/releases/latest/download/OpenCore-v21.iso.gz
gunzip OpenCore-v21.iso.gz
```

> **Note:** Check for the latest release version — the URL above may be outdated. Visit the [releases page](https://github.com/thenickdude/KVM-Opencore/releases) for the newest version.

---

## Create the Virtual Machine

### Using the Proxmox Web UI

1. Click **Create VM** in the top-right corner
2. Configure as follows:

| Tab | Setting | Value |
|-----|---------|-------|
| **General** | VM ID | Pick an unused ID (e.g., `200`) |
| **General** | Name | `macOS-Sonoma` |
| **OS** | ISO image | Select `OpenCore-v21.iso` |
| **OS** | Guest OS Type | `Other` |
| **System** | Machine | `q35` |
| **System** | BIOS | `OVMF (UEFI)` |
| **System** | EFI Storage | Select your storage (e.g., `local-lvm`) |
| **System** | Pre-Enroll keys | **Uncheck** this |
| **Disks** | Bus/Device | `VirtIO Block` (`virtio0`) |
| **Disks** | Disk Size | `64` GB minimum (128+ recommended) |
| **Disks** | Cache | `Write back (unsafe)` — best performance |
| **Disks** | Discard | **Check** (if using SSD/thin provisioning) |
| **CPU** | Cores | `4` minimum (8+ recommended) |
| **CPU** | Type | `host` |
| **Memory** | Memory | `8192` MB minimum (16384+ recommended) |
| **Memory** | Ballooning | **Uncheck** (disable) |
| **Network** | Model | `VMXNet3` |

3. **Do not start the VM yet.**

### Using the CLI

```bash
qm create 200 \
  --name macOS-Sonoma \
  --machine q35 \
  --bios ovmf \
  --cpu host \
  --cores 8 \
  --memory 16384 \
  --balloon 0 \
  --net0 vmxnet3,bridge=vmbr0 \
  --ostype other \
  --scsihw virtio-scsi-single \
  --efidisk0 local-lvm:1,efitype=4m,pre-enrolled-keys=0 \
  --virtio0 local-lvm:128,cache=writeback,discard=on
```

---

## Configure VM Hardware

### 1. Add the macOS Installer Disk

Attach the BaseSystem image as an additional IDE drive:

```bash
qm set 200 --ide2 local:iso/BaseSystem.img,media=cdrom
```

### 2. Ensure the OpenCore ISO Is Attached

```bash
qm set 200 --ide0 local:iso/OpenCore-v21.iso,media=cdrom
```

### 3. Set Boot Order

```bash
qm set 200 --boot order='ide0;virtio0'
```

The VM should boot from the OpenCore ISO first.

---

## Add Required QEMU Arguments

This is the most critical step. macOS requires specific CPU flags and QEMU arguments to boot under KVM.

Edit the VM configuration file directly:

```bash
nano /etc/pve/qemu-server/200.conf
```

Add the following `args` line at the **top** of the file:

### For Intel CPUs

```
args: -device isa-applesmc,osk="ourhardworkbythesewordsguardedpleasedontsteal(c)AppleComputerInc" -smbios type=2 -device usb-kbd,bus=ehci.0,port=2 -global nec-usb-xhci.msi=off -global ICH9-LPC.acpi-pci-hotplug-with-bridge-support=off -cpu host,kvm=on,vendor=GenuineIntel,+kvm_pv_unhalt,+kvm_pv_eoi,+hypervisor,+invtsc
```

### For AMD CPUs

```
args: -device isa-applesmc,osk="ourhardworkbythesewordsguardedpleasedontsteal(c)AppleComputerInc" -smbios type=2 -device usb-kbd,bus=ehci.0,port=2 -global nec-usb-xhci.msi=off -global ICH9-LPC.acpi-pci-hotplug-with-bridge-support=off -cpu Penryn,kvm=on,vendor=GenuineIntel,+kvm_pv_unhalt,+kvm_pv_eoi,+hypervisor,+invtsc,+pcid,+ssse3,+sse4.2,+popcnt,+avx,+avx2,+aes,+fma,+fma4,+bmi1,+bmi2,+xsave,+xsaveopt,+rdrand,check
```

> **Important:** For AMD, we must use `Penryn` as the CPU model and spoof the vendor as `GenuineIntel` because macOS does not natively support AMD CPUs.

### Complete Example Configuration (200.conf)

```conf
args: -device isa-applesmc,osk="ourhardworkbythesewordsguardedpleasedontsteal(c)AppleComputerInc" -smbios type=2 -device usb-kbd,bus=ehci.0,port=2 -global nec-usb-xhci.msi=off -global ICH9-LPC.acpi-pci-hotplug-with-bridge-support=off -cpu host,kvm=on,vendor=GenuineIntel,+kvm_pv_unhalt,+kvm_pv_eoi,+hypervisor,+invtsc
balloon: 0
bios: ovmf
boot: order=ide0;virtio0
cores: 8
cpu: host
efidisk0: local-lvm:vm-200-disk-0,efitype=4m,size=4M
ide0: local:iso/OpenCore-v21.iso,media=cdrom
ide2: local:iso/BaseSystem.img,media=cdrom
machine: q35
memory: 16384
meta: creation-qemu=9.0.2,ctime=1700000000
name: macOS-Sonoma
net0: vmxnet3,bridge=vmbr0,firewall=1
ostype: other
scsihw: virtio-scsi-single
smbios1: uuid=YOUR-UUID-HERE
virtio0: local-lvm:vm-200-disk-1,cache=writeback,discard=on,size=128G
vmgenid: YOUR-VMGENID-HERE
```

---

## Install macOS

### 1. Start the VM

```bash
qm start 200
```

Open the console via **Proxmox Web UI → VM 200 → Console** (use noVNC or SPICE).

### 2. Boot from OpenCore

You will see the OpenCore boot picker. Select **macOS Base System** to boot the installer.

> **Tip:** If the screen stays black for a while, be patient — the first boot can take several minutes.

### 3. Format the Virtual Disk

1. In the macOS Recovery environment, open **Disk Utility**
2. Click **View → Show All Devices**
3. Select the VirtIO disk (it will appear as an unformatted drive, typically ~128 GB)
4. Click **Erase** with the following settings:
   - **Name:** `Macintosh HD` (or whatever you prefer)
   - **Format:** `APFS`
   - **Scheme:** `GUID Partition Map`
5. Close Disk Utility

### 4. Install macOS

1. Select **Reinstall macOS** (Sonoma/Sequoia/Ventura)
2. Click **Continue** and agree to the license terms
3. Select the disk you just formatted (`Macintosh HD`)
4. Wait for the installation to complete

> **Note:** The VM will reboot several times during installation. Each time, select **macOS Installer** from the OpenCore boot picker until it changes to **Macintosh HD**, then select that instead.

### 5. Complete Setup

After the final reboot, macOS will boot into the setup assistant. Configure your:
- Region and language
- Apple ID (optional — you can skip this)
- User account and password

---

## Post-Installation

### 1. Install OpenCore to the Internal Disk

Currently, macOS boots from the OpenCore ISO. To make it self-contained:

1. Download [OCAT (OpenCore Auxiliary Tools)](https://github.com/ic005k/OCAuxiliaryTools) or [ProperTree](https://github.com/corpnewt/ProperTree)
2. Mount the OpenCore ISO's EFI partition
3. Mount the EFI partition of the VirtIO disk
4. Copy the `EFI` folder from the OpenCore ISO to the VirtIO disk's EFI partition

Alternatively, from the macOS terminal:

```bash
# List disks to identify the EFI partitions
diskutil list

# Mount the OpenCore ISO EFI (usually disk1s1)
sudo diskutil mount disk1s1

# Mount the VirtIO disk EFI (usually disk0s1)
sudo diskutil mount disk0s1

# Copy the EFI folder
cp -R /Volumes/EFI/EFI /Volumes/NO\ NAME/EFI
```

After copying, you can remove the OpenCore ISO from the VM configuration:

```bash
qm set 200 --delete ide0
qm set 200 --boot order='virtio0'
```

### 2. Enable TRIM Support (for SSD-backed storage)

In the macOS terminal:

```bash
sudo trimforce enable
```

### 3. Set the Correct Display Resolution

Edit the OpenCore `config.plist` to set your preferred resolution:

```xml
<key>NVRAM</key>
<dict>
    <key>Add</key>
    <dict>
        <key>4D1EDE05-38C7-4A6A-9CC6-4BCCA8B38C14</key>
        <dict>
            <key>UIScale</key>
            <data>Ag==</data> <!-- Use 02 for HiDPI, 01 for standard -->
        </dict>
    </dict>
</dict>
```

### 4. Improve VM Display Performance

Add a VirtIO GPU via the Proxmox config for better display performance:

```bash
qm set 200 --vga virtio,memory=256
```

> **Note:** This gives a responsive desktop but no 3D acceleration. For 3D, you need GPU passthrough.

---

## GPU Passthrough (Optional)

GPU passthrough allows macOS to use a physical AMD GPU for full graphics acceleration.

### 1. Identify Your GPU

```bash
lspci -nn | grep -i vga
```

Example output:
```
01:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Ellesmere [Radeon RX 470/480/570/570X/580/580X/590] [1002:67df]
```

Note the PCI address (`01:00.0`) and device IDs (`1002:67df`).

Also find the audio device on the same IOMMU group:

```bash
lspci -nn | grep -i 01:00
```

### 2. Bind the GPU to VFIO

Create `/etc/modprobe.d/vfio.conf`:

```bash
echo "options vfio-pci ids=1002:67df,1002:aaf0 disable_vga=1" > /etc/modprobe.d/vfio.conf
```

Blacklist the AMD driver on the host:

```bash
echo "blacklist amdgpu" >> /etc/modprobe.d/blacklist.conf
echo "blacklist radeon" >> /etc/modprobe.d/blacklist.conf
```

Update initramfs and reboot:

```bash
update-initramfs -u -k all
reboot
```

Verify the GPU is bound to `vfio-pci`:

```bash
lspci -nnk -s 01:00
```

The `Kernel driver in use` should show `vfio-pci`.

### 3. Add the GPU to the VM

```bash
qm set 200 --hostpci0 01:00,pcie=1,x-vga=1
```

### 4. Update VM Display Settings

When using GPU passthrough, set the VM display to `none`:

```bash
qm set 200 --vga none
```

You will need a physical monitor connected to the GPU, or use a dummy HDMI plug with a remote desktop solution like Parsec or AnyDesk.

### Supported AMD GPUs

| GPU Series | macOS Support | Notes |
|------------|---------------|-------|
| RX 460/470/480 | Ventura & older | Polaris — natively supported |
| RX 560/570/580/590 | Up to Sonoma | Polaris — widely used, excellent support |
| RX 5500/5600/5700 | Up to Sonoma | Navi (RDNA1) — supported via `agdpmod=pikera` |
| RX 6600/6800/6900 | Up to Sequoia | Navi (RDNA2) — supported with recent OpenCore |
| RX 7000 series | Unsupported | RDNA3 — no macOS support |

---

## Performance Tuning

### CPU Pinning

Pin the VM's virtual CPUs to specific physical cores for better performance. Edit the VM config:

```bash
qm set 200 --cpuunits 1024
```

For manual pinning, edit `/etc/pve/qemu-server/200.conf` and use `taskset` in a hookscript, or use Proxmox's built-in affinity settings:

```bash
qm set 200 --affinity 0-7
```

### Hugepages

Enable 2 MB hugepages for better memory performance:

```bash
echo "vm.nr_hugepages = 8192" >> /etc/sysctl.conf
sysctl -p
```

Then add to the VM config args:

```
-mem-prealloc -mem-path /dev/hugepages
```

### Disk I/O Optimization

- Use **VirtIO** disks with `cache=writeback` for best performance
- Use `io_uring` or `io=native` for direct I/O when possible
- Store VM disks on NVMe SSDs or fast SSD arrays
- Enable **discard** for TRIM support

### Network Optimization

- `VMXNet3` provides the best macOS compatibility
- Alternatively, `virtio-net` works with additional kexts installed in OpenCore
- For maximum throughput, consider PCIe network card passthrough

---

## Troubleshooting

### macOS Installer Won't Boot

- **Symptom:** Black screen or kernel panic after selecting the installer
- **Fix:** Verify your `args` line is correct. Ensure the `osk` string is exact. Double-check CPU flags.
- **AMD users:** Make sure you're using `Penryn` as the CPU model, not `host`.

### "This copy of the Install macOS application is damaged"

- **Cause:** Clock mismatch — the VM's date is too far off
- **Fix:** In the recovery terminal, set the date manually:
  ```bash
  date 0309120026  # MMDDHHMMYY format
  ```

### Boot Loops During Installation

- **Normal behavior:** The installer reboots 2–3 times. Each time, select the correct entry from OpenCore (first "macOS Installer", then "Macintosh HD").

### No Network After Installation

- **Fix:** Ensure you're using `VMXNet3` as the network adapter. If using `virtio-net`, you need to add the `VirtIO` kext to OpenCore.

### Display Resolution Stuck at 1024x768

- **Fix:** Set the resolution via OpenCore's `config.plist` UEFI output section, or pass through a GPU.

### USB Passthrough Not Working

- **Fix:** Add USB devices via:
  ```bash
  qm set 200 --usb0 host=VENDOR:PRODUCT
  ```
  List available USB devices:
  ```bash
  lsusb
  ```

### iServices (iMessage, FaceTime) Not Working

- **Fix:** You need to configure proper SMBIOS data in OpenCore's `config.plist`:
  1. Use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate a valid serial number
  2. Choose the correct SMBIOS model:
     - `iMacPro1,1` — recommended for most setups
     - `MacPro7,1` — for multi-GPU setups
  3. Update the following fields in `config.plist` → `PlatformInfo` → `Generic`:
     - `SystemSerialNumber`
     - `MLB` (Board Serial)
     - `SystemUUID`
     - `ROM` (use your network adapter's MAC address)
  4. Verify the serial is **not** a real Apple serial at [Apple's Check Coverage page](https://checkcoverage.apple.com)

### VM Won't Start After Proxmox Upgrade

- **Fix:** After upgrading Proxmox, the QEMU version may change. Update your `args` line if needed and ensure the OpenCore version is compatible.

### Kernel Panic: "com.apple.xpc.launchd"

- **Fix:** This usually means the CPU configuration is wrong. Verify:
  - `vendor=GenuineIntel` is set
  - Required CPU flags are present
  - The `isa-applesmc` device is properly configured

---

## Updating macOS

1. **Snapshot first!** Always create a snapshot before updating:
   ```bash
   qm snapshot 200 pre-update --description "Before macOS update"
   ```
2. Update OpenCore to the latest version **before** updating macOS
3. Run the macOS update from **System Settings → General → Software Update**
4. If the update fails, restore the snapshot:
   ```bash
   qm rollback 200 pre-update
   ```

---

## Backup

### Using Proxmox Backup

```bash
# Create a full backup
vzdump 200 --storage local --compress zstd --mode snapshot

# Or schedule automatic backups via Proxmox UI:
# Datacenter → Backup → Add
```

### Using Time Machine

You can set up a Time Machine backup target via SMB share on your network for in-guest backups.

---

## Credits & Resources

- **[OSX-KVM](https://github.com/kholia/OSX-KVM)** — fetch-macOS scripts and QEMU configuration
- **[KVM-Opencore](https://github.com/thenickdude/KVM-Opencore)** — Pre-built OpenCore ISOs for KVM/Proxmox
- **[OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)** — Official OpenCore documentation
- **[Nicholas Sherlock's Blog](https://www.nicksherlock.com/)** — Detailed macOS-on-Proxmox tutorials
- **[Proxmox Wiki — QEMU/KVM](https://pve.proxmox.com/wiki/Qemu/KVM_Virtual_Machines)** — Proxmox VM documentation
- **[GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)** — Serial number generator for iServices
- **[OCAuxiliaryTools](https://github.com/ic005k/OCAuxiliaryTools)** — GUI tool for editing OpenCore config

---

## License

This guide is provided under the [MIT License](LICENSE). Use at your own risk.
