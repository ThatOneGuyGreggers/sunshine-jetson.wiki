# Rollback

## Restore the Preserved Binary

The installer preserves the first existing Sunshine binary as
`/usr/bin/sunshine.pre-jetson`.

```bash
systemctl --user stop app-dev.lizardbyte.app.Sunshine.service
sudo cp /usr/bin/sunshine.pre-jetson /usr/bin/sunshine
systemctl --user start app-dev.lizardbyte.app.Sunshine.service
```

## Restore the Distribution Package

Reinstall the same Sunshine package used before this project for a complete
restoration of package-owned binaries, assets, service files, and udev rules.

The project does not modify or delete `~/.config/sunshine`, credentials,
pairings, or application definitions.

## libnvmpi

The restored stock Sunshine does not use libnvmpi. Leaving the library under
`/usr/local/lib` is harmless. If no other application uses it, remove the
installed `libnvmpi.so*`, `libnvmpi.a`, headers, and pkg-config files manually,
then run `sudo ldconfig`.
