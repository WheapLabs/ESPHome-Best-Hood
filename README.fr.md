# ESPHome : contrôle Bluetooth local des hottes Best / Broan-NuTone

Contrôlez une hotte **Best** (app « Best Kitchen ») depuis Home Assistant **sans nuage**, avec un ESP32 bon marché sous ESPHome.

## Modèles

| Modèle | Fichier | Ce qui marche en Bluetooth |
|---|---|---|
| **HBN1306SS** | `best-hood.yaml` | tout ce qui suit |
| **HBN65366SS** | `best-hood.yaml` | tout ce qui suit (testé dans la [PR n° 5](https://github.com/WheapLabs/esphome-best-hood/pull/5)) |
| **WCS1306SS** | `best-hood.yaml` | tout ce qui suit (testé dans l'[issue n° 1](https://github.com/WheapLabs/esphome-best-hood/issues/1), avec la version 1.0.1) |
| **HBN542912SS** | `best-hood.yaml`, [réglé sur 8 niveaux](#hottes-à-8-vitesses-et-8-niveaux-de-lumière) | tout ce qui suit, avec 8 vitesses et 8 niveaux de lumière (testé dans l'[issue n° 12](https://github.com/WheapLabs/esphome-best-hood/issues/12)) |

Les quatre modèles utilisent le même fichier, `best-hood.yaml`. La HBN542912SS demande de changer trois lignes, voir plus bas.

Avec `best-hood.yaml`, dans Home Assistant : ventilateur (4 vitesses, 8 sur la HBN542912SS), lumière (3 niveaux, 8 sur la HBN542912SS), SmartSense (mode automatique), arrêt différé, état de la connexion Bluetooth, modèle, signal Wi-Fi, boutons Redémarrer / Reconnecter. Les boutons de la hotte se reflètent tout de suite dans HA, et l'app du téléphone continue de marcher.

## Installation

1. Copier `best-hood.yaml` dans le dossier ESPHome.
2. Ajouter dans `secrets.yaml` : `wifi_ssid`, `wifi_password`, `best_hood_api_key`, `best_hood_ap_password`.
3. Mettre l'adresse Bluetooth de votre hotte dans `hood_mac` : installer une première fois avec l'adresse d'exemple, puis lire les journaux de l'ESP32 pendant une minute. Tant qu'il n'est pas connecté, il affiche chaque hotte dont le nom commence par `BEST`, par exemple `[I][hood]: Found 'BEST WCS1306SS' at XX:XX:XX:XX:XX:XX`. Copier cette adresse dans `hood_mac` et réinstaller. D'ici là, les lignes `status=133` sont normales. Raccourci : sur notre HBN1306SS, l'adresse Bluetooth = l'adresse Wi-Fi de la hotte + 2. Rien n'apparaît ? Rapprocher l'ESP32 de la hotte et fermer l'app Best Kitchen pendant le test.
4. Ajouter l'appareil dans Home Assistant (découvert automatiquement).

### Hottes à 8 vitesses et 8 niveaux de lumière

La plupart des hottes ont 4 vitesses et 3 niveaux de lumière. Certaines, comme la HBN542912SS, en ont 8 et 8. La régler en haut de `best-hood.yaml` :

```yaml
substitutions:
  fan_speeds: "8"
  light_levels: "8"
```

Avec 8 vitesses, le fichier écrit et lit aussi la vitesse sur `21017` au lieu de `21005` (`fan_speed_char`) : la HBN542912SS
ignore la vitesse écrite dans `21005`. Si votre hotte a 8 vitesses mais utilise `21005`, ou l'inverse, remplacez la ligne
`fan_speed_char` par `fan_speed_char: "21005"` (ou `"21017"`) et dites-le-nous dans une issue.

Merci à la personne de l'[issue n° 12](https://github.com/WheapLabs/esphome-best-hood/issues/12) qui l'a trouvé et testé, `21017` compris.

### Réglages en plus (HBN542912SS)

La HBN542912SS a aussi une température de couleur de la lumière et d'autres options SmartSense. Les activer en haut
de `best-hood.yaml` :

```yaml
substitutions:
  extra_settings: "true"
```

On obtient : température de couleur (`21090`, 0 = la plus chaude à 7 = la plus froide), mode SmartSense (`21092`,
chaleur seule ou chaleur + qualité de l'air), sensibilité (`21042`, basse, moyenne, haute), allumage de la lumière par
SmartSense (`21094`) et sa durée (`21096`, 1 à 10 min, envoyée en millisecondes). Éteint par défaut : ces entités sont
alors cachées et jamais lues ni écrites, donc les autres hottes marchent et écrivent leurs journaux exactement comme
avant. Merci à la personne de l'[issue n° 16](https://github.com/WheapLabs/esphome-best-hood/issues/16) qui les a trouvés.

## Fonctionnement

1. **Annonce de réveil** : la hotte reste invisible tant qu'elle ne capte pas l'identifiant `0x5665` + `E4 D6 14 27 35 47`, que l'ESP32 diffuse en continu. Ces 6 octets ne sont **pas une adresse** : c'est une constante fixe inscrite dans l'app Best Kitchen, la même pour toutes les hottes et tous les téléphones (rien à changer).
2. **Chiffrement sans jumelage** (`no_bond`, Just Works), refait à chaque connexion : la hotte coupe la liaison si on lui demande d'enregistrer un jumelage.
3. **Valeurs** : un chiffre ASCII par caractéristique (voir le tableau du README anglais). La HBN542912SS a aussi des [réglages en plus](#réglages-en-plus-hbn542912ss).

L'ESP32 n'écrit rien avant d'avoir reçu l'état de la hotte : un redémarrage de l'ESP32 n'éteint jamais la hotte.

## Limites connues

Testé sur **une** HBN1306SS (septembre 2026), **une** WCS1306SS (octobre 2026, [issue n° 1](https://github.com/WheapLabs/esphome-best-hood/issues/1)), **une** HBN65366SS (octobre 2026, [PR n° 5](https://github.com/WheapLabs/esphome-best-hood/pull/5)) et **une** HBN542912SS (novembre 2026, 8 vitesses et 8 niveaux, [issue n° 12](https://github.com/WheapLabs/esphome-best-hood/issues/12)). Quelles hottes prennent la vitesse en `21017` : c'est déduit d'un seul modèle, `best-hood.yaml` le choisit pour toute hotte à plus de 4 vitesses. L'annonce de réveil marche sur tous les modèles testés. ESPHome écrit « Cannot poll, not connected » pour une caractéristique que la hotte n'a pas, même quand la connexion va bien. Il l'écrit aussi pour une caractéristique que l'ESP32 ne *voit* pas : par défaut, ESP-IDF ne garde que 40 caractéristiques GATT et ignore les autres sans prévenir. Une hotte Best peut en avoir plus (54 sur une HBN65366SS, dont `21026` et `21050`). `best-hood.yaml` fixe `CONFIG_BT_GATTC_MAX_CACHE_CHAR: "100"` : c'est ce qui a rendu la WCS1306SS complète (ventilateur 4 vitesses, lumière avec curseur continu calé sur ses niveaux, arrêt différé, SmartSense). Une ancienne copie du fichier a besoin de cette ligne. Le chien de garde Bluetooth reconnecte après 2 et 4 minutes sans liaison, puis redémarre l'ESP32 après 6 ; une hotte qui répond mais ne donne jamais sa vitesse n'est pas redémarrée : le journal écrit `fan speed (21005) was never received` et la commande du ventilateur reste coupée en attendant de savoir où votre modèle la range ([issue n° 19](https://github.com/WheapLabs/esphome-best-hood/issues/19)). Une mise à jour de la hotte pourrait changer le protocole. Signalez votre modèle (ça marche ou non) dans une « issue ».

## Contribuer

Les issues et les pull requests sont bienvenues. Travaillez sur une branche, donnez à la pull request
un titre en anglais `type(scope): summary`, remplissez le [modèle](.github/pull_request_template.md)
et ajoutez une fiche de changement dans [changes/](changes/README.md)
(`changes/<nom-court>.<patch|minor|major>.md`) au lieu de modifier `CHANGELOG.md`.

Les versions sont automatiques : après chaque fusion dans `main`, GitHub transforme les fiches en
attente en une nouvelle version dans [CHANGELOG.md](CHANGELOG.md), puis crée son étiquette et sa
[publication](https://github.com/WheapLabs/esphome-best-hood/releases).

Licence MIT — © 2026 WheapLabs. Aucun lien avec Best ou Broan-NuTone.
