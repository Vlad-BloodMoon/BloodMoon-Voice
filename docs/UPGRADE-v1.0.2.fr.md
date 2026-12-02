# BloodMoon Voice v1.0.2 — spatialisation douce

[English](UPGRADE-v1.0.2.md) · [Installation](INSTALLATION_FR.md)

## Nouveautés

La localisation gauche/droite revient avec des coefficients maximaux 80/60 (2,5 dB), 70,7/70,7 au centre, à puissance constante avant encodage. La distance conserve sa courbe (gain maximal jusqu'à 10 m, nul à 60 m). Les réglages individuels, la géométrie corrigée et les positions d'écoute du viewer restent inchangés. Aucun changement de DLL, de clés, de configuration ni des chemins privés, groupes et AdHoc. La v1.0.1 reste disponible pour restauration manuelle.

## Mise à jour d'un serveur Linux x86-64 existant

Ces commandes supposent le chemin et le service systemd standards. Vérifier sa propre configuration, conserver les clés, TLS, le pare-feu et les réglages. Ne pas relancer setup.sh. Annoncer une courte interruption. Si la sauvegarde existe déjà, les commandes s'arrêtent pour ne pas l'écraser.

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

Consulter les journaux : `sudo journalctl -u wolfvoice.service -n 50 --no-pager -l`. Tester la voix à distance égale dans toutes les directions, les déplacements de caméra et d'avatar, l'atténuation avec la distance, le volume individuel, les appels privés, groupes et conférences AdHoc. Aucun redémarrage des simulateurs nécessaire pour cette mise à jour du serveur seul.

## Restauration manuelle uniquement

```bash
sudo test -x /usr/local/bin/wolfvoice.pre-v1.0.2 &&
sudo systemctl stop wolfvoice.service &&
sudo cp -a /usr/local/bin/wolfvoice.pre-v1.0.2 /usr/local/bin/wolfvoice &&
sudo systemctl start wolfvoice.service
sudo systemctl status wolfvoice.service --no-pager
```

Aucun retour automatique ni minuterie n'est installé.

## Provenance et limites

Binaire exact testé : commit `7a8438765816031d47943e6de81bcd8fc51617b5`, [exécution GitHub Actions 46873261825](https://github.com/Vlad-BloodMoon/BloodMoon-Voice/actions/runs/46873261825). Tests de non-régression et démarrage TLS/RPC sans AVX réussis ; correctif de proximité confirmé en situation réelle sur BloodMoon le 2 décembre 2026. Les autres grilles et l'ensemble des conférences après mise à jour n'ont pas fait l'objet d'une validation indépendante. Sans clé RPC, l'accès JSON-RPC doit rester limité aux simulateurs de confiance ; ne pas changer le mode de clés pendant cette mise à jour.