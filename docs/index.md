# igc-nvm-checksum

**Get Intel i225 / i226 NICs working again** when the Linux `igc` driver refuses to load with:

```
igc 0000:xx:00.0: The NVM Checksum Is Not Valid
igc: probe of 0000:xx:00.0 failed with error -5
```

The installer sets up a DKMS package (`igc-nvmfix`) that rebuilds a patched `igc` module
**for every kernel you install**, so the fix survives kernel upgrades.

<div class="grid cards" markdown>

-   :material-rocket-launch: **[Quick start](quickstart.md)**

    Clone and run `sudo ./install-igc-nvmfix-dkms.sh`.

-   :material-cloud-off-outline: **[Offline use](offline.md)**

    No internet on the box because the NIC is the problem? Start here.

-   :material-cog-transfer: **[How it works](how-it-works.md)**

    Sparse kernel source checkout, patch, DKMS build per kernel.

-   :material-lifebuoy: **[Troubleshooting](troubleshooting.md)**

    Broken apt, reboot errors, missing module.

</div>

## Features

| Feature | What you get |
|---|---|
| **Every kernel** | DKMS rebuilds the module on each kernel install, including opt-in kernels |
| **Right source** | Fetches the igc driver for that exact kernel version (stable tag, then mainline) |
| **Vendor kernels** | Adapts to backported AF_XDP APIs such as Proxmox `-pve` kernels |
| **Non-invasive** | Installs into `updates/dkms`; the stock driver is never overwritten |
| **Proxmox and Debian/Ubuntu** | Pulls the headers metapackage so future headers arrive automatically |

!!! danger "This disables a hardware sanity check"
    It doesn't repair the NVM; it only lets the driver continue when the checksum is invalid.
    A BIOS/firmware update or a proper NVM reflash is the real fix.
