+++
title = 'Température de couleur'
date = 2026-12-15T00:00:00Z
weight = 45
summary = 'Blanc chaud à froid sur les lumières MQTT et Zigbee : configuration, règles, scripts et interfaces'
+++

## De quoi s'agit-il

Une lumière variable ou RGB peut aussi exposer sa **température de couleur** : la teinte de son blanc, du chaud (proche d'une bougie) au froid (lumière du jour). Calaos la manipule en **kelvins**, quelle que soit l'unité du périphérique.

La température de couleur est disponible sur les lumières MQTT (dont les lumières Zigbee via [Zigbee2MQTT]({{% relref "hardware/zigbee" %}})) de type `MqttOutputLightDimmer` et `MqttOutputLightRGB`. Elle n'est **active que si la lumière est configurée avec `path_color_temp`** : sans lui, la lumière se comporte comme avant et aucune interface n'affiche de réglage de température.

Elle nécessite `calaos-server` 4.10.0 ou plus récent.

## Configurer l'IO

En plus des [paramètres MQTT]({{% relref "hardware/mqtt" %}}) habituels, ajoutez ces paramètres à la lumière Dimmer ou RGB :

| Nom | Type | Obligatoire | Description |
|---|---|---|---|
| path_color_temp | string | oui | Chemin de la température de couleur dans le payload reçu du broker. Active la fonction. |
| data_color_temp | string | oui | Payload envoyé pour régler la température. `__##VALUE_COLOR_TEMP##__` est remplacé par la valeur. |
| color_temp_unit | string | non | Unité utilisée par le broker : `mired` (par défaut, comme Zigbee2MQTT) ou `kelvin`. |
| color_temp_min | int | non | Plus petite valeur acceptée par la lampe, dans l'unité du broker. Défaut 150 (mired) ou 2000 (kelvin). |
| color_temp_max | int | non | Plus grande valeur acceptée par la lampe, dans l'unité du broker. Défaut 500 (mired) ou 6667 (kelvin). |
| path_color_mode | string | non | Lumière RGB seulement. Chemin indiquant si la lampe est en mode couleur ou blanc. Défaut `color_mode`. |

- Si `color_temp_min` et `color_temp_max` sont inversés, Calaos les échange. C'est pratique, car le mired et le kelvin vont en sens contraire.
- La valeur envoyée au broker est toujours ramenée dans ces bornes. Une valeur nulle ou négative lue sur le broker est ignorée.
- Les interfaces Calaos affichent toujours des kelvins : la plage par défaut de 150 à 500 mired s'affiche de 2000 à 6667 K.
- Sur une lumière RGB, le mode est lu dans `path_color_mode` : `color_temp` signifie mode blanc, `hs` ou `xy` signifient mode couleur.
- Demander une température sur une lumière éteinte **l'allume d'abord** (avec `data_on`), puis applique la température. Une lumière RGB a donc besoin de `data_on` pour s'allumer ainsi.

### Exemple : plafonnier RGB Zigbee

Configuration d'un `MqttOutputLightRGB` pour une lampe nommée `plafonnier` dans Zigbee2MQTT :

| Nom | Valeur |
|---|---|
| topic_sub | `zigbee2mqtt/plafonnier` |
| topic_pub | `zigbee2mqtt/plafonnier/set` |
| path_state | `state` |
| path_brightness | `brightness` |
| path_x | `color/x` |
| path_y | `color/y` |
| data_on | `{"state":"ON"}` |
| data_off | `{"state":"OFF"}` |
| data | `{"color":{"x":__##VALUE_X##__,"y":__##VALUE_Y##__},"brightness":__##VALUE_BRIGHTNESS##__}` |
| path_color_temp | `color_temp` |
| path_color_mode | `color_mode` |
| data_color_temp | `{"color_temp":__##VALUE_COLOR_TEMP##__}` |
| color_temp_min | `153` |
| color_temp_max | `500` |

Pour une lampe variable sans couleur, utilisez `MqttOutputLightDimmer` avec les mêmes `path_color_temp`, `data_color_temp` et bornes : un dimmer est toujours en mode blanc.

## Régler la température

La commande est la valeur `set_ct` suivie d'une température en kelvins, ou d'un préréglage :

| Valeur | Signification |
|---|---|
| `set_ct 3000` | 3000 K |
| `set_ct warm` | blanc chaud, 2700 K |
| `set_ct neutral` | blanc neutre, 4000 K |
| `set_ct cold` | blanc froid, 6500 K |

La température est ramenée dans les bornes de la lumière, et une lumière éteinte est allumée. Sur une lumière sans température de couleur, la commande est refusée.

### Dans les règles

Dans une action de sortie d'une [règle]({{% relref "calaos_installer/rules" %}}), utilisez `set_ct 3000` ou `set_ct warm` comme valeur d'action, sur une lumière Dimmer ou RGB qui a une température de couleur.

### Dans un script Lua

```lua
calaos:setIOValue("plafonnier_salon", "set_ct 3000")
calaos:setIOValue("plafonnier_salon", "set_ct warm")
```

### Avec l'assistant MCP

L'outil `set_io_state` accepte `set_ct <kelvin>` ou `set_ct warm|neutral|cold` sur les lumières qui ont une température de couleur. `get_io_state` renvoie la température actuelle, ses bornes et le mode (`color` ou `temp`).

## Dans les interfaces

Quand une lumière annonce sa plage de température, les interfaces affichent un réglage. Rien n'est affiché pour les autres lumières.

- **Interface web et Calaos Home** : un dimmer reçoit une ligne *Température de couleur* avec un curseur en dégradé et les raccourcis **Chaud / Neutre / Froid**. Un raccourci hors de la plage de la lampe est remplacé par sa limite **Min** ou **Max**. Une lumière RGB reçoit un sélecteur **Couleur / Blanc** dans son sélecteur de couleur, et sa tuile montre la teinte du blanc avec la température en kelvins en mode blanc. Le curseur envoie sa valeur au relâchement, et l'interface n'affiche la nouvelle valeur qu'une fois la lumière revenue la confirmer.
- **Écrans Remote UI** : la tuile d'une lumière affiche sa luminosité et sa température, par exemple `70% · 3200 K`. La vue détail, ouverte depuis la tuile, offre Marche/Arrêt, un curseur de luminosité (dimmer), le curseur de température et les préréglages Chaud, Neutre et Froid. Pour une lumière RGB, un sélecteur Couleur / Blanc change le mode. Le firmware nécessite `calaos-server` 4.10.0 ([waveshare-86-panel]({{% relref "hardware/remote_ui/waveshare_86_panel" %}}) 1.3.0 ou plus récent).
