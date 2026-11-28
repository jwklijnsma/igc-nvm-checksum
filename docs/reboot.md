# reboot: Transport endpoint is not connected

```
Failed to set wall message, ignoring: Transport endpoint is not connected
Call to Reboot failed: Transport endpoint is not connected
```

systemd (PID 1) lost its control socket, usually after a systemd upgrade inside an interrupted apt run. The installer checks for this after `dpkg --configure -a` and at the end, and re-executes systemd if needed. To fix it by hand:

```bash
kill -TERM 1        # same as 'systemctl daemon-reexec'
sleep 5
systemctl reboot
# still failing? clean reboot via the Ctrl+Alt+Del target:
kill -INT 1
```
