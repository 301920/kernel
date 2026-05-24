Optimized Custom XanMod Kernel (v7.0.10-x64v3) - NVIDIA 580 Compatible for the DKMS

This repository contains a performance-tuned Linux kernel build based on the XanMod patchset, compiled specifically for modern x86-64 architectures supporting the x86-64-v3 instruction set (AVX2).

Build Specifications

Base Version: Linux 7.0.10

Patchset: XanMod 1

Compiler: GCC 15.2.0

Optimization Flags: -march=x86-64-v3 -O3 -pipe

Architecture: amd64

Hardware & Driver Target

This build is optimized for CPUs supporting x86-64-v3 (e.g., Intel Haswell or newer, AMD Excavator or newer).

NVIDIA Compatibility: This kernel has been verified for compatibility with NVIDIA Driver 580. The included linux-headers package ensures that DKMS can correctly build the necessary NVIDIA modules upon installation.

Provided Artifacts

linux-image-7.0.10-x64v3_7.0.10-1_amd64.deb: The kernel image and modules.

linux-headers-7.0.10-x64v3_7.0.10-1_amd64.deb: Matched headers for DKMS and module compilation.

linux-libc-dev_7.0.10-1_amd64.deb: Essential user-space development headers.

Installation

Ensure you have a current, working kernel installed as a fallback before proceeding.

Download the files to a directory.

Install via dpkg:

yes | sudo add-apt-repository -y ppa:graphics-drivers/ppa && sudo apt update && sudo apt full-upgrade -y

sudo apt install -y --install-recommends nvidia-driver-580 nvidia-dkms-580 \
    libncurses-dev libssl-dev libelf-dev dwarves build-essential bc curl \
    zstd cpio rsync kmod dkms xz-utils patch dracut wget git bison flex \
    pkg-config libdw-dev libnuma-dev libcap-dev libudev-dev libvirt-daemon-system \
    lz4 f2fs-tools xfsprogs e2fsprogs dosfstools btrfs-progs qemu-system-x86 \
    ntfs-3g exfatprogs sbsigntool openssl selinux-basics alsa-utils pipewire \
    policycoreutils ethtool net-tools iw wpasupplicant ppp modemmanager bluez rfkill

echo "blacklist nouveau" | sudo tee /etc/modprobe.d/nvidia-disable-nouveau.conf
echo "options nouveau modeset=0" | sudo tee -a /etc/modprobe.d/nvidia-disable-nouveau.conf

sudo dpkg -i "$HOME/Downloads/linux-image-7.0.10-x64v3_7.0.10-1_amd64.deb" \
             "$HOME/Downloads/linux-headers-7.0.10-x64v3_7.0.10-1_amd64.deb" \
             "$HOME/Downloads/linux-libc-dev_7.0.10-1_amd64.deb

Reboot your system.

Configuration & Notes

This build has been sanitized for GCC compatibility, removing redundant Clang dependencies and Android-specific binder warnings found in the upstream configuration. The build pipeline is fully automated and it focus on the perfect balance within practical and performance.
