# Boot readiness drop-ins

Orpheus can draw its splash before networking is available, but Mopidy must
not construct the Jellyfin backend until NetworkManager has a real connection.
Install these drop-ins alongside the existing device-specific service units:

```sh
sudo install -d -o root -g root -m 0755 \
  /etc/systemd/system/mopidy.service.d \
  /etc/systemd/system/orpheus-splash.service.d
sudo install -o root -g root -m 0644 systemd/mopidy-network-online.conf \
  /etc/systemd/system/mopidy.service.d/network-online.conf
sudo install -o root -g root -m 0644 systemd/orpheus-splash-readiness.conf \
  /etc/systemd/system/orpheus-splash.service.d/readiness.conf
sudo systemctl daemon-reload
```

The Mopidy drop-in uses NetworkManager's `nm-online` command in connection
mode. This differs from the distribution wait-online unit's startup-complete
mode, which may succeed before Wi-Fi receives an address. A three-minute
timeout fails the Mopidy start attempt; its existing restart policy retries
five seconds later.

The splash drop-in clears the original early `ConditionPathExists` check. The
splash binary instead waits up to ten seconds for SPI, GPIO, and PWM device
nodes. Its frame remains on the panel after the three-second process exits,
while networking and Mopidy continue to start in parallel.
