# ImmortalWrt firmware builds

Start either job with **Run workflow** in GitHub Actions.

| Target | Workflow | Boot | Root |
| --- | --- | --- | --- |
| PVE x86-64 UEFI (stable) | [Build stable x86-64](../../actions/workflows/build-x86-stable.yml) | 128 MiB | 2 GiB ext4 |
| PVE x86-64 UEFI | [Build x86-64](../../actions/workflows/build-x86.yml) | 128 MiB | 2 GiB ext4 |
| Orange Pi 5B | [Build Orange Pi 5B](../../actions/workflows/build-orangepi-5b.yml) | 512 MiB | 2 GiB Btrfs |

The x86 job builds a historical ImmortalWrt 25.12 development snapshot from pinned source and feeds. It publishes the EFI disk image, QCOW2, the package manifest and SHA-256 checksums. Test it in a separate VM before using it on an existing router.

The Orange Pi 5B job uses the official ImmortalWrt 25.12.2 ARM64 rootfs and the ophub board packer. It publishes a compressed image, its GPT partition table and SHA-256 checksums. The build is a board bring-up image with the base package set. Test it on microSD before installing it to eMMC.
