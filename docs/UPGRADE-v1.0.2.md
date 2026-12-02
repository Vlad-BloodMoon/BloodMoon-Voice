# BloodMoon Voice v1.0.2 — gentle directional proximity

[Français](UPGRADE-v1.0.2.fr.md) · [Installation](INSTALLATION.md)

## What changed

Directional stereo returns with maximum 80/60 coefficients (2.5 dB), 70.7/70.7 at centre, constant power before encoding. Distance curve (full gain through 10 m, zero at 60 m), individual controls, corrected geometry and viewer listener positions remain unchanged. No DLL, key, configuration or private/group/AdHoc path changes. v1.0.1 remains available for manual rollback.

## Upgrade an existing compatible Linux x86-64 server

Assumes the standard binary path and systemd service. Check your own service configuration first; preserve keys, TLS, firewall and configuration. Do not rerun setup.sh. Announce a brief interruption. A pre-existing backup causes the commands to stop rather than overwrite it.

```bash
(
set -eu
cd "$(mktemp -d "$HOME/bloodmoon-voice-v1.0.2.XXXXXX")"
base=https://github.com/Vlad-BloodMoon/BloodMoon-Voice/releases/download/v1.0.2
curl -fL "$base/wolfvoice-x86_64-linux-musl" -o wolfvoice-x86_64-linux-musl
curl -fL "$base/wolfvoice-x86_64-linux-musl.sha256" -o wolfvoice-x86_64-linux-musl.sha256
sha256sum -c wolfvoice-x86_64-linux-musl.sha256
sudo test ! -e /usr/local/bin/wolfvoice.pre-v1.0.2
sudo cp -a /usr/local/bin/wolfvoice /usr/local/bin/wolfvoice.pre-v1.0.2
sudo cmp /usr/local/bin/wolfvoice /usr/local/bin/wolfvoice.pre-v1.0.2
sudo install -o root -g root -m 755 wolfvoice-x86_64-linux-musl /usr/local/bin/wolfvoice.new
sudo systemctl stop wolfvoice.service
sudo mv -f /usr/local/bin/wolfvoice.new /usr/local/bin/wolfvoice
sudo systemctl start wolfvoice.service
sudo systemctl status wolfvoice.service --no-pager
)
```

Check logs with `sudo journalctl -u wolfvoice.service -n 50 --no-pager -l`. Test equal-distance speech in all directions, camera movement, walking and distance attenuation, participant volume/mute, private/group calls and AdHoc conferences. No simulator restart is required for this server-only upgrade.

## Manual rollback only

```bash
sudo test -x /usr/local/bin/wolfvoice.pre-v1.0.2 &&
sudo systemctl stop wolfvoice.service &&
sudo cp -a /usr/local/bin/wolfvoice.pre-v1.0.2 /usr/local/bin/wolfvoice &&
sudo systemctl start wolfvoice.service
sudo systemctl status wolfvoice.service --no-pager
```

No automatic rollback or timer is installed.

## Provenance and limits

Exact tested binary: commit `7a8438765816031d47943e6de81bcd8fc51617b5`, [Actions run 46873261825](https://github.com/Vlad-BloodMoon/BloodMoon-Voice/actions/runs/46873261825). Regression and non-AVX TLS/RPC smoke tests passed; the operator confirmed the proximity fix in-world on 2 December 2026. Other grids and full post-upgrade conference regression are not independently validated. JSON-RPC without a relay key must remain restricted to trusted region hosts; do not change the key mode during this upgrade.