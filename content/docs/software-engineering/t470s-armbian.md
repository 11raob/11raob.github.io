+++
title = "Encrypted Linux Deployment with LUKS2 and Btrfs"
weight = 40
draft = false
+++

# Engineering an Encrypted, Rollback-Aware Linux Filesystem with LUKS2 and Btrfs

<p class="portfolio-subtitle">Linux · Debian · Armbian · LUKS2 · Btrfs · Snapper · UEFI · GRUB</p>

## Introduction

How can an existing multiboot laptop gain an encrypted Linux installation with meaningful recovery boundaries without sacrificing its existing partitions or boot paths?

I deployed Armbian Debian 14 Forky with Hyprland on a ThinkPad T470s, using a manually designed LUKS2 and Btrfs storage architecture. The live desktop was replicated in **68.688 seconds**, and the installed system subsequently booted independently, through Debian GRUB, and from a temporary root snapshot.

## Design objectives

- Preserve nine existing partitions and the shared 100 MiB EFI System Partition
- Encrypt the new root filesystem while retaining independent boot paths
- Define snapshot boundaries that preserve Debian package database consistency
- Retain user and application data across root recovery
- Verify installation, boot, and recovery behavior without performing a destructive restoration on the working laptop

## Storage architecture

After inspecting the GPT and EFI configuration and verifying independent backups, I created two partitions in the available space: a 2 GiB ext4 boot partition and a 93.7 GiB LUKS2 container for Btrfs. The existing partitions did not require resizing.

![Physical disk and partition layout](/images/projects/t470s-armbian/mirage/disk-layout.svg)

The kernel and initramfs reside on the separate boot partition, with Armbian's EFI loader on the shared ESP. The new root is encrypted; the ESP, boot partition, shared DATA partition, and disk swap remain outside LUKS2. This is not whole-disk encryption.

## Deliberate snapshot boundaries

Drawing on SUSE and siduction filesystem design ideas, I separated operating-system state from user files, logs, and application data. The final layout has **18 mounted sibling subvolumes and two nested snapshot repositories**.

![Btrfs subvolume architecture](/images/projects/t470s-armbian/mirage/btrfs-subvolumes.svg)

The root snapshot includes `/var/lib/dpkg`, keeping Debian's package database within the same recovery boundary as the operating system. The nested snapshot stores conform to Armbian's own GRUB and restoration mechanisms. Four selected directories use the inherited NOCOW attribute for new files, with the associated loss of data compression and checksums; encryption still applies beneath Btrfs.

## Replicating an operating system in 68 seconds

I copied the merged live filesystem with `rsync`, preserving ownership, permissions, links, ACLs, extended attributes, and sparse-file information. Live-specific credentials, identity files, and temporary or virtual filesystem contents were deliberately excluded.

The hardware was a ThinkPad T470s with an Intel Core i7-6600U, 20 GiB of RAM, and a Kingston NVMe SSD.

| Metric | Result |
| --- | ---: |
| Filesystem entries examined | 238,838 |
| Regular files transferred | 161,929 |
| Logical file data transferred | 9.05 GiB |
| Elapsed time for rsync | 68.688 s |
| Btrfs data space used after replication | 4.78 GiB |

![Storage write pipeline](/images/projects/t470s-armbian/mirage/write-pipeline.svg)

Btrfs compresses eligible data with Zstandard level 3 before dm-crypt encrypts it. The kernel can process earlier writes while the copying process continues. The separate ext4 boot partition takes its own unencrypted path to the SSD.

The timing excludes the subsequent `sync`. The logical transfer total includes the ext4 boot destination, and the Btrfs data-space figure does not. Sparse files and compression also affect those values, so they cannot be used to isolate a compression ratio or a sustained physical write rate.

## Boot and recovery

A private mount namespace and chroot provided an isolated environment for preparing the installed system. I generated a new initramfs, configured explicit root subvolume selection, and installed a separate Armbian EFI loader. Debian remained the default firmware boot choice.

![Boot and recovery architecture](/images/projects/t470s-armbian/mirage/boot-recovery.svg)

Normal boot works through both the independent firmware entry and the Debian GRUB chainloader. Snapper creates root snapshots around package operations and at boot. Armbian also supports starting a selected root snapshot with a read-only lower layer and a writable RAM overlay.

I booted snapshot 12 to the graphical desktop, verified the layered filesystem, and returned to the normal root without committing a restoration. The separately mounted home filesystem remained writable; a temporary root snapshot is not a disposable copy of the entire machine.

## Validation

| Check | Result |
| --- | --- |
| Independent encrypted boot | Passed |
| Debian GRUB chainloaded boot | Passed |
| Graphical login and SSH | Passed |
| Subvolume layout and directory-level +C policies | Verified |
| Root and home snapshot creation | Verified |
| Read-only Btrfs scrub | 8.59 GiB, no errors |
| Temporary snapshot 12 boot and return to normal root | Passed |
| Kernel 7.4.0-edge-x86 upgrade and normal reboot | Passed |
| Shared DATA mount after reboot | Passed |
| Permanent root restoration | Deliberately deferred |

Validation through 1 January 2027 established the key storage and boot behavior. Intermittent unintended suspension and a loss of external HDMI signal at graphical login remain separate diagnostic issues; reconnecting HDMI restored the display on the latest boot. A permanent restoration will require a disposable-clone test and verification of matching boot files, kernel modules, and independent application data. Snapshots are not independent backups.

## Outcome

The result is a working encrypted Linux installation with explicit recovery boundaries, two validated boot routes, and temporary snapshot recovery, achieved without replacing the existing storage hardware. It illustrates how careful filesystem and boot architecture can extend the useful life of nearly decade-old equipment.

*I designed and conducted the installation and validation with ChatGPT assistance for technical research, configuration guidance, troubleshooting, documentation, and diagrams.*
