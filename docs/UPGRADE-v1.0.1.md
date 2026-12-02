# BloodMoon Voice v1.0.1 — proximity audio and upgrade

[Français](UPGRADE-v1.0.1.fr.md) · [Full installation](INSTALLATION.md)

## What changed

Previously proximity speech used constant-power directional stereo panning. A speaker on one side could be sent almost entirely to one output channel; users reported near-inaudible speech until turning their avatar or moving the camera. The precise downstream reason for the reported dropouts is not established.

The proximity room mixer now sends each distance-attenuated speech sample equally to both channels (1/√2 per channel). It applies to human and enabled NPC proximity speech. This intentionally removes directional stereo localization, not spatial distance attenuation: the existing distance calculation (full gain up to 10 m, linear decline to zero at 60 m), per-participant gain/mute and position updates are unchanged. Viewer-selected listener position may still affect distance. The prior corrected geometry code and tests remain in the source.

Private calls, group calls, AdHoc conference paths, authentication, TLS and region modules are unchanged. Existing compatible deployments need only the server binary; new grids must still install the matching [three DLL/PDB pairs](https://github.com/Vlad-BloodMoon/opensim/releases/tag/v0.9.3.1-webrtc.3) and independently deploy the conference API if required.

## Upgrade an existing compatible Linux x86-64 server

Assumes the standard binary path and systemd service. Check your own service configuration first; preserve keys, TLS, firewall and configuration. Do not rerun setup.sh. Announce a brief interruption. A pre-existing backup causes the commands to stop rather than overwrite it.

```bash
(
set -eu
cd "$(mktemp -d "$HOME/bloodmoon-voice-v1.0.1.XXXXXX")"
base=https://github.com/Vlad-BloodMoon/BloodMoon-Voice/releases/download/v1.0.1
curl -fL "$base/wolfvoice-x86_64-linux-musl" -o wolfvoice-x86_64-linux-musl
curl -fL "$base/wolfvoice-x86_64-linux-musl.sha256" -o wolfvoice-x86_64-linux-musl.sha256
sha256sum -c wolfvoice-x86_64-linux-musl.sha256
sudo test ! -e /usr/local/bin/wolfvoice.pre-v1.0.1
sudo cp -a /usr/local/bin/wolfvoice /usr/local/bin/wolfvoice.pre-v1.0.1
sudo cmp /usr/local/bin/wolfvoice /usr/local/bin/wolfvoice.pre-v1.0.1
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
sudo test -x /usr/local/bin/wolfvoice.pre-v1.0.1 &&
sudo systemctl stop wolfvoice.service &&
sudo cp -a /usr/local/bin/wolfvoice.pre-v1.0.1 /usr/local/bin/wolfvoice &&
sudo systemctl start wolfvoice.service
sudo systemctl status wolfvoice.service --no-pager
```

No automatic rollback or timer is installed.

## Provenance and limits

Exact tested binary: commit `9c47d518ee28504beb16237e8ea29a380d597d50`, [Actions run 46839479663](https://github.com/Vlad-BloodMoon/BloodMoon-Voice/actions/runs/46839479663). Regression and non-AVX TLS/RPC smoke tests passed; the operator confirmed the proximity fix in-world on 2 December 2026. Other grids and full post-upgrade conference regression are not independently validated. JSON-RPC without a relay key must remain restricted to trusted region hosts; do not change the key mode during this upgrade.