# Troubleshooting

```bash
dkms status igc-nvmfix
cat /var/lib/dkms/igc-nvmfix/*/build/make.log
modinfo -n igc            # should point to .../updates/dkms/igc.ko*
dmesg | grep -i igc
```

If the build fails with `NVM checksum block not found`, upstream changed the code around the check and `igc-patch.py` (embedded in the installer) needs updating. Please open an issue with your `uname -r`.
