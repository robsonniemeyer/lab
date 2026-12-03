# Set up your Debian lab

**Which operating system runs on the computer you’ll use, and do you already have a Debian VM?** The operating system on that computer is the *host*. Debian running inside the VM is the *guest*. If the VM already exists, start it and go directly to **Verify the guest**.

## Choose the installer on the host

- **Arch Linux:** Run `uname -m`. For `x86_64`, download Debian **amd64**. This works with both Intel and AMD processors. For `aarch64`, choose **arm64** and confirm your host’s virtualization support with the tutor.
- **Windows:** Open **Settings → System → About** and read **System type**. Choose **amd64** for an x64 processor or **arm64** for an ARM-based processor.
- **Mac:** Open **Apple menu → About This Mac**. An Apple M-series chip uses **arm64**. An Intel processor uses **amd64**.
- **Another host or a managed computer:** Tell the tutor the OS and any installation restrictions so they can select a supported way to reach the same guest checkpoint.

Download the stable Debian **netinst ISO** for that architecture. An ISO is the installer disc image. Keep internet access available during installation. Verify the signature on Debian’s checksum list using the Debian CD signing key, then compare the ISO’s checksum with its entry. Ask the tutor for the commands for your host if needed. [Download Debian](https://www.debian.org/distrib/netinst) · [Verify the image](https://www.debian.org/CD/verify)

## Create one VM on your host

Use the branch for your computer. Give the VM a name such as `debian-lab`, two virtual CPUs, 2 GiB RAM, a new 20 GiB virtual disk, and NAT or shared networking. Select the verified ISO as the boot medium. Leave physical disk passthrough, port forwarding, and shared folders off for the first lab.

### Arch Linux — KVM and virt-manager

1. On an x86-64 host, run `ls -l /dev/kvm`. If the device is missing, tell the tutor what you saw so they can check hardware virtualization before you install packages.
2. For a fresh host, install the tools with `sudo pacman -Syu --needed qemu-desktop libvirt virt-manager dnsmasq edk2-ovmf`. This also updates the host; if the kernel is updated, reboot before continuing.
3. For a fresh libvirt setup using the monolithic daemon, run `sudo systemctl enable --now libvirtd.socket`. If the computer already uses modular libvirt services, keep that setup. Open `virt-manager` as your normal user and connect to **QEMU/KVM system**. If authorization fails under dwm, check that a polkit authentication agent is running.
4. Select **Create a new virtual machine → Local install media**, browse to the ISO, choose the resources above and the default NAT network, then start installation. If the default network is inactive, start it in **Connection Details → Virtual Networks**. [ArchWiki virt-manager](https://wiki.archlinux.org/title/Virt-manager) · [ArchWiki libvirt](https://wiki.archlinux.org/title/Libvirt)

### Windows — VirtualBox

1. Download the official VirtualBox Windows installer for the host processor and run it with installation permission. A Windows x64 host uses an x86-64 guest; a Windows ARM host needs an ARM-capable VirtualBox build and an arm64 guest. Check the vendor’s Windows-on-Arm limitations for your release. [Downloads](https://www.virtualbox.org/wiki/Downloads) · [Supported hosts](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/installation.html)
2. Open **VirtualBox → New**, name the VM, select the Debian ISO and Linux/Debian type. Select manual installation (disable unattended installation if offered). Apply the common resource settings, create a new virtual disk, and leave the first network adapter on **NAT**.
3. Select the VM and press **Start**. If hardware virtualization is reported unavailable, check **Task Manager → Performance → CPU → Virtualization** and give the tutor the exact error before changing host settings.

### macOS — UTM

1. Install UTM and open **Create a New Virtual Machine → Virtualize → Linux**. Use the native architecture identified above. [UTM](https://getutm.app/) · [UTM Linux setup example](https://docs.getutm.app/guides/debian/)
2. Select the Debian ISO as the boot image, set the common CPU, memory, and disk values, and use shared networking. Skip directory sharing. The lab uses native Linux binaries and needs no Rosetta configuration.
3. Save the VM and press **Run**. The Debian installer should appear inside the VM window.

## Install Debian inside the VM

1. Select **Install**, choose language, keyboard, and time zone, and accept automatic networking. Choose a hostname such as `debian-lab`.
2. Leave the root password empty to give the first regular user administrative access through `sudo`. Create that user and remember the password.
3. At partitioning, choose **Guided — use entire disk** and **all files in one partition**. Before confirming writes, check that the disk is the new virtual disk of approximately 20 GiB. If you see a physical workstation disk or an unexpected size, stop and check the VM’s storage settings.
4. Select a Debian mirror. At software selection, keep **standard system utilities** and deselect desktop environments. Finish installation, accept the bootloader setup on the VM disk if prompted, and reboot. If the installer starts again, eject the virtual ISO and boot from the VM disk.

## Verify the guest

Log in at the Debian console. Run these **inside Debian**:

```sh
cat /etc/os-release
dpkg --print-architecture
findmnt /
sudo apt update
sudo apt upgrade
sudo apt install python3
python3 -c 'print("Lab ready")'
```

You are ready when the OS identifies itself as Debian, the architecture matches the ISO, the root filesystem is mounted, package updates succeed, and Python prints `Lab ready`. If a check fails, send its command and error to the tutor. After a clean shutdown, save a baseline snapshot where supported, or copy the powered-off VM as a recovery point. Keep your project files backed up separately. Start the guest again and continue with **Opening sessions** in [README.md](README.md).
