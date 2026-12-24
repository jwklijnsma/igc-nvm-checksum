# How it works

```mermaid
flowchart TD
  k([Installer run,<br>or a new kernel installed]) --> dkms[DKMS build for that kernel]
  ensure[igc-nvmfix-ensure<br>APT hook and boot service] -. "headers and a build for<br>every installed kernel" .-> dkms
  dkms --> fetch[Fetch the igc source<br>for that kernel version]
  fetch --> patch[Turn the fatal NVM checksum<br>check into a warning]
  patch --> build[Build with the upstream<br>igc Makefile]
  build -- "ok" --> inst["Install into updates/dkms<br>(wins over the stock driver)"]
  build -- "a step fails<br>on a new kernel" --> fb[Install the stock igc driver<br>and log FALLBACK]
  inst --> load[Update the initramfs<br>and reload igc]
```

1. Installs `dkms`, build tools, headers for the running kernel, and a **headers metapackage** (`proxmox-default-headers` on Proxmox VE, `linux-headers-<flavour>` on Debian/Ubuntu) so headers for future kernels arrive automatically.
2. Writes a DKMS source tree to `/usr/src/igc-nvmfix-<version>/`.
3. On every DKMS build (now, and automatically from the kernel postinst hook on upgrades) the `PRE_BUILD` step:
   - fetches only `drivers/net/ethernet/intel/igc` for **that kernel's version** with a sparse git checkout, exact stable tag first (`v6.8.12`) and then mainline (`v6.8`), cached in `/var/cache/igc-nvmfix`;
   - turns the fatal NVM checksum check into a warning;
   - adapts the `xsk_tx_metadata_request()` call when the installed headers expose the pool-based AF_XDP API (vendor backports such as `-pve` kernels);
   - builds with the upstream igc `Makefile`, so the object list always matches the version.
4. Installs the module into `/lib/modules/<kver>/updates/dkms`, which takes priority over the in-tree driver. **The stock driver is never overwritten.**
5. Updates the initramfs and reloads `igc`.

## Every kernel, including opt-in kernels

Headers metapackages only follow the **default** kernel series. `proxmox-default-headers` won't pull headers for an opt-in kernel, for example 7.3 when 7.0 is the default, and DKMS silently skips kernels without headers. You then boot into the stock driver and get `probe ... failed with error -5`. To prevent that the installer adds:

- `/usr/sbin/igc-nvmfix-ensure`: installs missing headers (`proxmox-headers-<kver>` / `linux-headers-<kver>`) and builds the module for **every** installed kernel;
- an APT hook (`/etc/apt/apt.conf.d/99igc-nvmfix`) that runs it in the background 30 s after each apt/dpkg run, so a newly installed kernel gets headers and the module before you reboot;
- `igc-nvmfix-ensure.service`, which runs it at boot. If the running kernel only got the module then, it loads it and runs `ifreload -a`. This needs network through another NIC (or a cached source plus headers already installed).

## Kernel upgrades never break apt

A failing DKMS build makes the kernel package's postinst fail, which leaves dpkg half-configured. To prevent that:

- if fetching, patching or compiling fails for a **new** kernel, the build installs the **stock** igc driver for that kernel and logs `FALLBACK` in its `make.log`. The kernel upgrade completes normally, but the bypass is not active on that kernel. `--status` lists such kernels;
- `/usr/share/dkms/modules_to_force_install/igc-nvmfix` tells DKMS to skip its "module already installed" version check, so the stock fallback isn't refused;
- for the **running** kernel the installer still fails hard, so you notice right away.

After loading you'll see this instead of the probe failure:

```
igc 0000:xx:00.0: The NVM Checksum Is Not Valid (ignoring, patched driver)
```
