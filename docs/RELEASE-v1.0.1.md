# BloodMoon Voice v1.0.1 — Balanced proximity audio / Voix de proximité équilibrée

## Français

Correctif confirmé en situation réelle sur BloodMoon le 2 décembre 2026. La voix de proximité est désormais envoyée avec le même gain sur les deux canaux gauche et droite, indépendamment de l'orientation. L'atténuation avec la distance et les réglages individuels restent actifs. La localisation stéréo directionnelle est volontairement supprimée ; la position d'écoute du viewer peut encore modifier la distance.

Pour un serveur déjà compatible : remplacer uniquement le binaire, après vérification SHA-256 et sauvegarde ; redémarrer le service vocal. Aucun changement de DLL, de clés ou de configuration et aucun redémarrage des simulateurs. Restauration manuelle documentée, aucun retour automatique. Pour une nouvelle grille : utiliser l'installateur fourni et les modules compatibles ; déployer séparément l'API PHP/MySQL AdHoc si nécessaire.

- [Installation FR](https://github.com/Vlad-BloodMoon/BloodMoon-Voice/blob/v1.0.1/docs/INSTALLATION_FR.md)
- [Mise à jour et restauration FR](https://github.com/Vlad-BloodMoon/BloodMoon-Voice/blob/v1.0.1/docs/UPGRADE-v1.0.1.fr.md)

## English

Proximity fix confirmed in-world on BloodMoon on 2 December 2026. Nearby speech is now mixed equally into left and right channels regardless of orientation. Distance attenuation and individual volume controls remain active. Directional stereo localization is intentionally removed; the viewer's selected listener position can still affect distance.

Existing compatible installations only need a verified server binary replacement and voice service restart. Preserve keys, configuration and DLLs; no simulator restart. Manual rollback is documented, no automatic rollback. New grids use the supplied installer and matching modules; separately host the PHP/MySQL AdHoc API if needed.

- [Installation EN](https://github.com/Vlad-BloodMoon/BloodMoon-Voice/blob/v1.0.1/docs/INSTALLATION.md)
- [Upgrade and rollback EN](https://github.com/Vlad-BloodMoon/BloodMoon-Voice/blob/v1.0.1/docs/UPGRADE-v1.0.1.md)

## Downloads / Téléchargements

- wolfvoice-x86_64-linux-musl: exact field-tested static Linux x86-64 binary; SHA-256 provided.
- BloodMoon-Voice-installer-v1.0.1.tar.gz: new installations only; SHA-256 provided.
- WebRTC_Modules_BloodMoon_0.9.3.1-webrtc.3.zip: unchanged module archive from v1.0.0; SHA-256 provided.
- SERVER_PROVENANCE.txt: tested commit, build run and checksum.

Canonical modules: [OpenSimulator v0.9.3.1-webrtc.3](https://github.com/Vlad-BloodMoon/opensim/releases/tag/v0.9.3.1-webrtc.3). Independent [AdHoc conference API](https://github.com/Vlad-BloodMoon/OpenSimulator-AdHocConferences). Do not install older standalone regional DLLs over the matching module.

Source build: [9c47d51](https://github.com/Vlad-BloodMoon/BloodMoon-Voice/commit/9c47d518ee28504beb16237e8ea29a380d597d50), [successful regression and non-AVX TLS/RPC build](https://github.com/Vlad-BloodMoon/BloodMoon-Voice/actions/runs/46839479663). The main branch includes this source. Private/group/AdHoc paths are unchanged; full post-update conference regression and arbitrary other grids have not been independently validated. No keys or production settings bundled.

Credit: original WolfVoice project, Lone Wolf, Shadow Wolf and contributors, OpenSimulator and Firestorm communities, and BloodMoon testers.
