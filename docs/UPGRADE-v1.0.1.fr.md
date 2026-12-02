# BloodMoon Voice v1.0.1 — écoute de proximité et mise à jour

[English](UPGRADE-v1.0.1.md) · [Installation complète](INSTALLATION_FR.md)

## Ce qui change

L'ancien mixage de proximité utilisait une balance stéréo directionnelle à puissance constante. Une voix latérale pouvait être envoyée presque exclusivement sur un canal ; des utilisateurs devaient tourner leur avatar ou déplacer leur caméra pour mieux entendre. La cause exacte des pertes d'audibilité dans la chaîne audio n'est pas établie.

Le mixeur envoie maintenant chaque échantillon de voix de proximité, après atténuation selon la distance, avec le même coefficient sur les deux canaux (1/√2 chacun). Cela concerne les avatars et les voix PNJ si activées. La localisation stéréo directionnelle est volontairement supprimée, mais pas la distance : le calcul existant (plein gain jusqu'à 10 m, diminution linéaire jusqu'à zéro à 60 m), le volume individuel, la mise en sourdine et les positions restent inchangés. La position d'écoute choisie dans le viewer peut encore influencer la distance. Le code géométrique corrigé précédemment et ses tests restent dans les sources.

Les appels privés, la voix de groupe, les conférences AdHoc, l'authentification, TLS et les modules régionaux ne sont pas modifiés. Un serveur déjà compatible ne nécessite que le remplacement du binaire. Une nouvelle grille doit toujours installer [les trois paires DLL/PDB compatibles](https://github.com/Vlad-BloodMoon/opensim/releases/tag/v0.9.3.1-webrtc.3) et déployer séparément l'API des conférences si nécessaire.

## Mise à jour d'un serveur Linux x86-64 existant

Ces commandes supposent le chemin et le service systemd standards. Vérifier sa propre configuration, conserver les clés, TLS, le pare-feu et les réglages. Ne pas relancer setup.sh. Annoncer une courte interruption. Si la sauvegarde existe déjà, les commandes s'arrêtent pour ne pas l'écraser.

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

Consulter les journaux : `sudo journalctl -u wolfvoice.service -n 50 --no-pager -l`. Tester la voix à distance égale dans toutes les directions, les déplacements de caméra et d'avatar, l'atténuation avec la distance, le volume individuel, les appels privés, groupes et conférences AdHoc. Aucun redémarrage des simulateurs nécessaire pour cette mise à jour du serveur seul.

## Restauration manuelle uniquement

```bash
sudo test -x /usr/local/bin/wolfvoice.pre-v1.0.1 &&
sudo systemctl stop wolfvoice.service &&
sudo cp -a /usr/local/bin/wolfvoice.pre-v1.0.1 /usr/local/bin/wolfvoice &&
sudo systemctl start wolfvoice.service
sudo systemctl status wolfvoice.service --no-pager
```

Aucun retour automatique ni minuterie n'est installé.

## Provenance et limites

Binaire exact testé : commit `9c47d518ee28504beb16237e8ea29a380d597d50`, [exécution GitHub Actions 46839479663](https://github.com/Vlad-BloodMoon/BloodMoon-Voice/actions/runs/46839479663). Tests de non-régression et démarrage TLS/RPC sans AVX réussis ; correctif de proximité confirmé en situation réelle sur BloodMoon le 2 décembre 2026. Les autres grilles et l'ensemble des conférences après mise à jour n'ont pas fait l'objet d'une validation indépendante. Sans clé RPC, l'accès JSON-RPC doit rester limité aux simulateurs de confiance ; ne pas changer le mode de clés pendant cette mise à jour.