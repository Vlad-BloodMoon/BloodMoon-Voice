# BloodMoon Voice v1.0.2 — Gentle spatial audio / Spatialisation douce

## Français

Validée en situation réelle sur BloodMoon le 2 décembre 2026. La spatialisation directionnelle revient avec un panoramique doux à puissance constante avant encodage : coefficients maximaux 80/60, centre 70,7/70,7. Atténuation avec la distance inchangée. Aucun changement de DLL, clés ou configuration ; voix privée, groupes et AdHoc inchangées. Mise à jour du seul binaire et redémarrage du service vocal. Retour manuel vers v1.0.1.

- [Installation](INSTALLATION_FR.md)
- [Mise à jour et restauration](UPGRADE-v1.0.2.fr.md)

## English

Field accepted on BloodMoon on 2 December 2026. Restores directional localization with gentle constant-power panning before encoding: maximum 80/60 coefficients, centre 70.7/70.7. Distance attenuation unchanged. No DLL, key or configuration changes; private, group and AdHoc paths unchanged. Replace only the binary and restart the voice service for compatible installations. Manual rollback to v1.0.1.

- [Installation](INSTALLATION.md)
- [Upgrade and rollback](UPGRADE-v1.0.2.md)

## Provenance

Exact tested binary: commit 7a8438765816031d47943e6de81bcd8fc51617b5, [successful build](https://github.com/Vlad-BloodMoon/BloodMoon-Voice/actions/runs/46873261825), artifact 15600230905. Regression and non-AVX TLS/RPC smoke tests passed. Viewer-specific camera behavior and full post-update conference regression have not been independently verified. Original WolfVoice contributors credited.

Modules remain [OpenSimulator v0.9.3.1-webrtc.3](https://github.com/Vlad-BloodMoon/opensim/releases/tag/v0.9.3.1-webrtc.3); separate [AdHoc API](https://github.com/Vlad-BloodMoon/OpenSimulator-AdHocConferences) if required.
