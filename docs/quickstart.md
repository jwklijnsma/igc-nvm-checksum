# Quick start

```bash
git clone https://github.com/jwklijnsma/igc-nvm-checksum.git
cd igc-nvm-checksum
sudo ./install-igc-nvmfix-dkms.sh
```

| Command | What it does |
|---|---|
| `sudo ./install-igc-nvmfix-dkms.sh` | Install or reinstall, build for the running kernel and every other installed kernel with headers |
| `sudo ./install-igc-nvmfix-dkms.sh --status` | Show DKMS status, which `igc.ko` is in use, recent dmesg |
| `sudo ./install-igc-nvmfix-dkms.sh --uninstall` | Remove the package and go back to the stock driver |
| `sudo ./install-igc-nvmfix-dkms.sh --no-mac` | Install, but don't pin a MAC address (see below) |
| `sudo ./install-igc-nvmfix-dkms.sh --make-bundle [DIR]` | On a machine **with** internet: download everything for an offline install into `DIR` (default `./bundle`) |
| `sudo ./install-igc-nvmfix-dkms.sh --offline [DIR]` | Install from that bundle with **no network at all** |
