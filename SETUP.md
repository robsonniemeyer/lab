# Set up your Debian lab

**Which operating system runs on your computer, and do you already have a Debian virtual machine (VM)?** Your computer’s operating system is the *host*. Debian inside the VM is the *guest*. Debian 13 “trixie” is the reference guest for this lab. If you already have a Debian VM, start it and go to **Verify the guest**.

## Before a new installation

Allow about an hour as a planning estimate. You’ll need permission to install software on the host, internet access, 2 GiB of RAM for the guest with room left for the host, and about 25 GB of free disk space. Recovery copies may need additional space. The menu names below are in English.

### Choose the installer on the host

- **Arch Linux:** Run `uname -m`. For `x86_64`, choose **amd64** on both Intel and AMD processors. For `aarch64`, confirm an arm64 virtualization path with the tutor before downloading.
- **Windows:** Open **Settings → System → About → System type**. For an x64 processor, choose **amd64**. On Windows on Arm, give the tutor your Windows edition and processor model so you can confirm support for the intended Debian guest before downloading. Oracle describes Windows-on-Arm hosting as experimental in VirtualBox 7.2. [Oracle release notes](https://docs.oracle.com/en/virtualization/virtualbox/7.2/relnotes/relnotes-rn-features.html)
- **Mac:** Open **Apple menu → About This Mac**. An Apple **Chip** uses **arm64**. An Intel **Processor** uses **amd64**.
- **Other hosts or managed computers:** Tell the tutor your operating system and any installation restrictions.

## Download and verify the installer

The ISO is the installer image file. The VM opens it as a virtual drive directly from your computer, so you don’t need a USB stick or a physical disc.

Create a new download folder. From the same Debian release directory, save the **netinst ISO for your architecture**, `SHA512SUMS`, and `SHA512SUMS.sign`. Keep one ISO in the folder and preserve the original filenames. Check that the ISO is for Debian 13 if using the moving “current” download directory. [amd64 images](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/) · [arm64 images](https://cdimage.debian.org/debian-cd/current/arm64/iso-cd/)

**Authenticate the checksum list.** Open a terminal in the download folder. On Windows, use PowerShell. If you need GnuPG, install it through your distribution, use Gpg4win on Windows, or choose a macOS installer. [Gpg4win](https://www.gpg4win.org/) · [GnuPG downloads](https://gnupg.org/download/)

Save the CD signing keys linked on Debian’s verification page and import each one with `gpg --import FILE`, replacing `FILE` with the downloaded key filename. Importing all of them is fine, because the verification output names the key that signed the list. Run `gpg --verify SHA512SUMS.sign SHA512SUMS`. Continue only after a good signature and a match between the signer's full primary-key fingerprint and a Debian CD signing-key fingerprint published by Debian. If necessary, display the imported key’s fingerprint with `gpg --fingerprint KEYID`, using the signing key identified in the verification output. GnuPG may also say the key is uncertified locally. If you cannot establish the fingerprint match, ask the tutor before proceeding. [Debian signing keys and image verification](https://www.debian.org/CD/verify)

**Check the ISO itself.** Use the command for your host in the same folder.

- **Arch Linux:** `sha512sum --ignore-missing -c SHA512SUMS`
- **macOS:** `shasum -a 512 --ignore-missing -c SHA512SUMS`

For either command, require successful completion **and your exact ISO filename followed by `: OK`** (or the corresponding success message in your language). If the check skips your ISO, fails, or lists only a different file, stop.

**Windows PowerShell:** Replace `IMAGE.iso` with the exact local filename before you paste the block. This block checks that exactly one signed entry names that file and compares its digest automatically. The surrounding `& { … }` makes PowerShell run it as one unit, so a failed check stops before the `OK` line even when the terminal sends pasted text one line at a time.

```powershell
& {
  $name = 'IMAGE.iso'
  $pattern = '^([0-9a-fA-F]{128}) [ *]' + [regex]::Escape($name) + '$'
  $entry = @(Select-String -LiteralPath 'SHA512SUMS' -Pattern $pattern -CaseSensitive -ErrorAction Stop)
  if ($entry.Count -ne 1) { throw "Expected one signed checksum for $name" }
  $actual = (Get-FileHash -LiteralPath $name -Algorithm SHA512 -ErrorAction Stop).Hash
  $expected = $entry[0].Matches[0].Groups[1].Value
  if ($actual -ine $expected) { throw "Checksum mismatch for $name" }
  Write-Output ("{0}: OK" -f $name)
}
```

Continue only when both the signature check and the selected ISO check succeed. Send the tutor the exact error if either fails.

## Create one VM on your host

Name the VM `debian-lab`. Start with two virtual CPUs, 2 GiB RAM, a new 20 GiB virtual disk, and NAT or shared networking. Attach the verified ISO as the boot medium. Leave physical disk passthrough, port forwarding, and shared folders off for the first lab.

### Arch Linux x86-64 — KVM and virt-manager

1. Run `ls -l /dev/kvm`. If the device is missing, ask the tutor to check hardware virtualization with you.
2. On a fresh host, run `sudo pacman -Syu --needed qemu-desktop libvirt virt-manager dnsmasq edk2-ovmf`. This updates the host. If the kernel is updated, reboot before continuing.
3. For a fresh setup using the monolithic libvirt daemon, run `sudo systemctl enable --now libvirtd.socket`. Keep an existing modular libvirt setup if already configured.
4. Open `virt-manager` as your regular user and connect to the **QEMU/KVM system** connection. If the connection succeeds or you receive an authentication prompt, continue. If virt-manager reports that no polkit authentication agent is available, which is common under dwm, start the one configured for your desktop session. If you have none, install `polkit-gnome` with `sudo pacman -S --needed polkit-gnome`, then run `/usr/lib/polkit-gnome/polkit-gnome-authentication-agent-1 &` as your regular user in the graphical session and retry. If authorization still fails, share the exact error before changing host permissions. [ArchWiki virt-manager](https://wiki.archlinux.org/title/Virt-manager) · [ArchWiki libvirt](https://wiki.archlinux.org/title/Libvirt)
5. Select **Create a new virtual machine → Local install media**, browse to the ISO, apply the common settings, and start installation. If the default NAT network is inactive, start it in **Connection Details → Virtual Networks**.

### Windows x64 — VirtualBox

1. Install the official VirtualBox package for Windows x64. If the installer reports a missing Visual C++ Redistributable, install Microsoft’s current x64 package and rerun the installer. [VirtualBox downloads](https://www.virtualbox.org/wiki/Downloads) · [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist)
2. Open **VirtualBox → New**, name the VM, select the Debian ISO, and choose Linux/Debian and manual installation. Apply the common settings and leave the first network adapter on **NAT**.
3. Select the VM and press **Start**. If VirtualBox reports unavailable hardware virtualization, check **Task Manager → Performance → CPU → Virtualization** and send the tutor the exact error before changing Windows settings.

### macOS — UTM

1. Install UTM for your macOS version. Choose **Create a New Virtual Machine → Virtualize → Linux** using the native architecture identified above. [UTM](https://getutm.app/) · [UTM documentation](https://docs.getutm.app/)
2. Choose the Debian ISO as the boot image, apply the common settings, and use shared networking. Skip directory sharing. This lab runs native Linux binaries.
3. Save the VM and press **Run**.

## Install Debian inside the VM

Begin when you see the Debian installer menu in the VM window.

1. Choose **Install**, select your language, keyboard and time zone when prompted, and accept automatic networking. Use a hostname such as `debian-lab`.
2. Leave the root password empty so the first regular user can administer the guest with `sudo`. Create that user and remember the password.
3. Choose **Guided — use entire disk** and **all files in one partition**. Before confirming any writes, verify that the selected disk is the **new virtual disk**. A 20 GiB disk may appear as about 21.5 decimal GB. If you see a physical workstation disk or an unexpected size, stop and inspect the VM’s storage settings.
4. Choose a Debian mirror. Keep **standard system utilities** and deselect desktop environments for the command-line lab. Finish installation and accept the bootloader setup on the virtual disk if prompted.
5. Reboot into a text login prompt such as `debian-lab login:`. If you see the installer again, power off the VM and eject the ISO: use the CDROM device in virt-manager, **Settings → Storage** in VirtualBox, or the removable CD/DVD drive in UTM. Keep the virtual hard disk attached and start the VM again.

## Verify the guest

At the Debian console, log in as your regular user and run each read-only check:

- `cat /etc/os-release` — identify the Debian release; a fresh reference installation should report Debian 13.
- `dpkg --print-architecture` — confirm the intended guest architecture.
- `findmnt /` — confirm a mounted root filesystem at `/`. Device names vary, particularly with LVM or encryption.
- `python3 --version` and `python3 -c 'print("Lab ready")'` — confirm Python 3 runs.

**Existing VM:** If it reports Debian 13 and the other checks pass, continue to **Opening sessions** in [README.md](README.md). If it reports another Debian release, ask the tutor before continuing. If only Python is missing, use the package step below. Ask about unexpected results before changing the guest.

**Fresh VM:** Update packages, then save a recovery point.

## Prepare packages and save a recovery point

Inside Debian, run `sudo apt-get --error-on=any update`. Wait for it to succeed. Resolve any failed download or stale-index warning with the tutor before continuing.

On a fresh installation, run `sudo apt upgrade`, review the proposed changes, and confirm successful completion. If Python is missing, run `sudo apt install python3`. After any error, stop at the failed step. Recheck Python after installation.

For a fresh VM, shut down with `sudo poweroff`. Use a baseline snapshot if your hypervisor and storage configuration support it. Otherwise use its powered-off full clone or export option, or copy the complete powered-off VM with all disks and firmware state. Keep project files backed up separately. Start the guest from its virtual disk and continue with **Opening sessions** in [README.md](README.md).
