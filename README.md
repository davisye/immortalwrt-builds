# ImmortalWrt firmware builds

[GitHub Actions](../../actions/workflows/build-x86.yml) builds firmware for x86-64 virtual machines using UEFI, including Proxmox VE guests. Start a build with **Run workflow**. Successful runs publish an artifact containing the compressed EFI disk image, a QCOW2 image, a package manifest and SHA-256 checksums.

The first workflow reproduces a historical ImmortalWrt 25.12 development snapshot with pinned source and feed commits. It is intended for build validation on a test VM. Treat a move to a stable ImmortalWrt release as a separate change.

Orange Pi 5B will use a separate board-specific workflow.
