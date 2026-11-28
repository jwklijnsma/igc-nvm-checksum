# Notes

- **Network on upgrade:** building for a new kernel needs internet access, unless the source for that version is already cached. If the build fails, that kernel uses the stock (unpatched) driver. Check with `dkms status`.
- **Exact vendor source / offline:** place the igc driver directory for a kernel in `/etc/igc-nvmfix/src/<uname -r>/` (with `igc_main.c`, `Makefile`, …) and it's used instead of downloading.
- **Secure Boot:** the module must be signed with an enrolled MOK. If `modprobe` reports `Key was rejected`, run `mokutil --import /var/lib/dkms/mok.pub` and reboot to enroll.
- **Coming from the old non-DKMS script:** that script overwrote the in-tree `igc.ko` for the running kernel. The DKMS copy takes priority anyway, but to restore the original, reinstall the kernel package or copy it back from `/root/igc-backup-*`.
