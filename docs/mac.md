# Placeholder MAC address

A corrupt NVM often has no valid MAC either. The driver then comes up with a placeholder such as:

```
igc 0000:02:00.0 eth0: MAC: 00:a0:c9:00:00:00
```

Every affected card gets **the same** MAC, which causes ARP, switch-table and DHCP conflicts between nodes. When the installer sees such a placeholder (`00:a0:c9:00:00:00`, all zeros or all `ff`), it writes `/etc/systemd/network/10-igc-nvmfix-<pci>.link`. That file pins a unique, locally administered MAC (`02:…`), derived from `/etc/machine-id` and the PCI address, so it stays the same across re-runs. The interface name stays the same. udev applies it at the module reload and on every boot.

- An existing `.link` file that already matches the port is never overwritten. The installer warns instead.
- Use `--no-mac` to skip this. Delete the `.link` file to undo it.
- After the change, update any DHCP reservation or static ARP/switch entries.
