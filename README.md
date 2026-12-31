# Suivi Colis — Traqueur multi-transporteurs pour Flipper Zero

Application native en C (`.fap`) pour **Flipper Zero + WiFi Devboard (ESP32-S2 / FlipperHTTP v2.2.0)** affichant le suivi en temps réel de tes colis (**UPS, Colissimo, Chronopost, Mondial Relay, DHL, FedEx, GLS, DPD, Cainiao…**) — **100 % autonome, sans PC**.

| Vue Résumé (Timeline 5 étapes) | Vue Historique détaillée |
| :---: | :---: |
| ![Vue Résumé](docs/preview_summary.png) | ![Vue Historique](docs/preview_history.png) |

---

## Fonctionnalités

* **Interface 128×64 native style Flipper Zero** :
  * **Barre supérieure inversée** : badge transporteur dynamique (`UPS`, `COLIS`, `CHRON`, `DHL`, `FEDEX`, `MREL`, `GLS`, `DPD`, `CAIN`, `AMZN`…), nom personnalisé du colis et icônes pixel-art (**cloche** alerte changement d'état, **WiFi**, **`!`** incident/erreur réseau).
  * **Timeline 5 étapes inspirée UPS** : `1. Étiquette créée` → `2. Pris en charge` → `3. En route` → `4. En livraison / Point relais` → `5. Livré !` — disques pleins pour les étapes franchies, **double anneau** sur l'étape active et cercles vides pour les suivantes.
  * **Dates en cartouche noir inversé** : seules les dates (`[Lun 04/01]`, `[30/12]`) sont affichées en badges sombres inversés (9 px) pour un contraste maximal sur l'écran LCD, tandis que les heures (`avant 15:15`, `12:15-15:15`, `22:48`) et les lieux restent en clair à côté.
  * **Vue Historique scrollable (`Bas` / `Haut`)** : affiche jusqu'aux **6 derniers événements** chronologiques avec date inversée, heure, ville et libellé de l'étape.
  * **Barre inférieure symétrique à 3 pilules** centrées au pixel près : **`◀Colis`**, indicateur central (**`● HH:MM`** / **`Hist X/Y`** / **`MAJ...`** / **`Cle API`** / **`! Reseau`**) et **`Opt▶`**.
* **Traduction automatique en français** :
  * Calcul embarqué du jour de la semaine (`Dim`…`Sam`, algorithme de Sakamoto) + affichage **`avant HH:MM`** lorsqu'une seule heure limite est retournée, ou plage complète **`HH:MM-HH:MM`** lorsque `from` et `to` sont fournis.
  * Traduction native des statuts anglais UPS / Ship24 / 17TRACK / DHL / FedEx (`Departed from Facility` → `Depart du centre`, `Arrived at Facility` → `Arrive au centre`, `Out for Delivery` → `En cours de livraison`, `Shipper created a label` → `Etiquette creee`, douane, point relais, etc.) et des pays/villes (`Nurnberg, Germany` → `Nuremberg, All.`, `Czechia` → `Tchequie`, suppression du `, France` redondant).
* **Gestion multi-colis sur carte SD** : jusqu'à **10 colis** sauvegardés dans `/ext/apps_data/colis_tracker/parcels.cfg` — **ajouter**, **renommer** (mise à jour instantanée), **modifier le numéro**, **supprimer** ou basculer rapidement d'un colis à l'autre. Nettoyage automatique des numéros (espaces supprimés, passage en majuscules).
* **Écran de premier lancement guidé** : si aucun colis n'est encore enregistré, l'app guide directement vers **`Opt▶`** (WiFi & clé API) puis **`OK` / `◀Colis`** (ajouter un premier colis).
* **5 fournisseurs temps réel (HTTPS via FlipperHTTP)** :
  * **Ship24 (recommandé)** : 1 seul appel `POST`, auto-détection de 1 500+ transporteurs (**UPS**, Colissimo, Chronopost, Mondial Relay, DHL, FedEx…), **plan gratuit *Per-shipment* sans CB** (10 colis/mois, rafraîchissements illimités sur un même colis).
  * **17TRACK** : 100 colis gratuits, enregistrement automatique (`/register` + `/gettrackinfo`).
  * **La Poste (Okapi)** : API officielle gratuite pour Colissimo, Chronopost et Lettres suivies.
  * **Cainiao (zéro clé API)** : fonctionne sans clé pour les colis AliExpress / Cainiao.
  * **Proxy HTTP perso** : interroge n'importe quel endpoint `GET <url><numero>` renvoyant un JSON plat.
* **Auto-MAJ, cache hors-ligne & alertes** :
  * Rafraîchissement automatique toutes les **15 minutes** (activable/désactivable), au lancement, au changement de colis et à la demande avec **`OK`**.
  * Cache persistant (`cache.cfg`) pour un affichage immédiat hors-ligne et la détection de changement d'état : **double vibration + flash LED** (bleu sur nouvelle étape, vert quand livré) + **sonnerie arpège** (`Do5 → Mi5 → Sol5 → Do6`).
  * **Préférences sauvegardées** (`settings.cfg`) : les réglages Vibreur, Sonnerie, Auto-MAJ et Écran allumé sont mémorisés sur carte SD.
  * **Rétroéclairage permanent** tant que l'app est ouverte (`Ecran allume: ON/OFF`), rétabli automatiquement à la fermeture.
* **Configuration WiFi zéro-effort** : reprend automatiquement `/ext/apps_data/tram_t3a/wifi.cfg` si tu as déjà configuré `flipper-tram-t3a`, sinon scanner 2,4 GHz + saisie SSID/mot de passe intégrés.

---

## Prérequis matériels & logiciels

* **Flipper Zero** : compilé et testé en **Target `7`, API `88.2`** (compatible avec tout firmware API `88.x` : Officiel 1.5+, Unleashed, Momentum).
* **Module WiFi Devboard (ESP32-S2)** flashé avec **[FlipperHTTP v2.2.0](https://github.com/jblanked/FlipperHTTP)** (broches GPIO UART `TX=13`, `RX=14`, `3V3=9`, `GND=11`).
* **Réseau WiFi 2,4 GHz** (box ou partage de connexion smartphone — l'ESP32-S2 ne supporte pas le 5 GHz).

---

## Contrôles

### Écran principal

| Bouton | Action |
| :--- | :--- |
| **`OK` (appui court)** | Force une mise à jour immédiate via WiFi |
| **`OK` (appui long)** | Passe rapidement au colis suivant (ou teste la sonnerie s'il n'y a qu'un colis) |
| **`Bas`** | Ouvre la vue **Historique détaillé** et fait défiler les événements |
| **`Haut`** | Remonte dans l'historique puis revient à la vue **Résumé (5 étapes)** |
| **`Gauche` (`◀Colis`)** | Ouvre la liste de tes colis (`+ Ajouter un colis...`, `Renommer actif...`, `Modifier numero...`, `- Supprimer actif`) |
| **`Droite` (`Opt▶`)** | Ouvre le menu **Options, API & WiFi** |
| **`Retour`** | Quitte la vue Historique (ou quitte proprement l'application depuis la vue Résumé) |

### Menu `Options & WiFi` (`Opt▶`)

* **`API: Auto / Ship24 / 17TRACK / La Poste / Cainiao / Proxy URL`** : choisit le fournisseur actif.
* **`Cle API: [OK] Modifier`** / **`Saisir Cle API...`** : saisit la clé API (ou l'URL du proxy perso) et sauvegarde sur SD.
* **`Vibreur MAJ: ON/OFF`** : active/coupe l'alerte vibreur + LED sur changement d'étape.
* **`Sonnerie MAJ: ON/OFF`** : active/coupe l'arpège sonore sur changement d'étape.
* **`Auto-MAJ 15m: ON/OFF`** : active/coupe le rafraîchissement automatique toutes les 15 minutes.
* **`Ecran allume: ON/OFF`** : active/coupe le rétroéclairage permanent.
* **`Tester Sonnerie`** : joue la sonnerie de notification sur le haut-parleur.
* **`Scanner les WiFi`** / **`Saisir SSID`** / **`Saisir Mot de passe`** / **`Connecter & Sauver`**.

---

## Configuration des APIs de suivi

### Recommandé : Ship24 (gratuit sans CB, UPS + 1 500 transporteurs)

1. Créer un compte gratuit sur [dashboard.ship24.com](https://dashboard.ship24.com/).
2. Dans **Organization → Subscriptions**, choisir **`Tracking API & Webhook (Per-shipment plans)` → Free** *(10 colis/mois gratuits ; les rafraîchissements répétés sur un même colis ne consomment pas de quota)*.
3. Dans **`</> Developers` → API Keys**, copier la clé (`apik_...`).
4. L'enregistrer soit via **`Opt▶ → Saisir Cle API...`**, soit en créant `/ext/apps_data/colis_tracker/api.cfg` sur la carte SD :
   ```text
   ship24
   apik_TA_CLE_ICI
   ```
   *(En mode `auto`, toute clé commençant par `apik_` est reconnue automatiquement comme Ship24.)*

### Tous les fournisseurs supportés (`api.cfg`)

| Fournisseur | Ligne 1 (`api.cfg`) | Ligne 2 (`api.cfg`) | Remarques |
| :--- | :--- | :--- | :--- |
| **Ship24** | `ship24` | `apik_...` | 1 seul `POST`, 1 500+ transporteurs (UPS, Colissimo, DHL, Mondial Relay…) |
| **17TRACK** | `17track` | `ton_17token` | 100 colis gratuits, auto-enregistrement si colis inconnu |
| **La Poste (Okapi)** | `laposte` | `ta_cle_X_Okapi_Key` | Colissimo, Chronopost, Courrier suivi (`developer.api.laposte.fr`) |
| **Cainiao** | `cainiao` | *(vide)* | Zéro clé API — AliExpress / Cainiao uniquement |
| **Proxy perso** | `custom` | `https://mon-proxy/track?num=` | Requête `GET <url><numero>` renvoyant le JSON ci-dessous |

#### Schéma JSON attendu pour le mode `Proxy URL` (`custom`)

```json
{
  "carrier": "UPS",
  "status": "En route",
  "step": 3,
  "eta": "Lun 04/01 12:15-15:15",
  "location": "Paris",
  "date": "30/12 22:48",
  "events": [
    {"date": "30/12 22:48", "loc": "Paris", "desc": "Depart du centre"}
  ]
}
```

---

## Architecture & fichiers

```text
flipper-colis/
├── application.fam          # Manifeste Flipper Zero (appid: colis_tracker, catégorie GPIO, stack 4 Ko)
├── colis_tracker.c          # Application C complète (UI 128×64, 5 parseurs JSON, traduction FR, SD, WiFi)
├── colis_10px.png           # Icône colis 10×10 affichée dans Apps → GPIO
├── flipper_http/
│   ├── flipper_http.h       # Client UART FlipperHTTP (timeout 20 s TLS, buffers 4 Ko)
│   └── flipper_http.c       # Gestion série asynchrone (115200 bauds, buffer commande 768 octets)
├── docs/
│   ├── preview_summary.png  # Capture réelle 128×64 — Vue Résumé
│   └── preview_history.png  # Capture réelle 128×64 — Vue Historique
└── dist/
    └── colis_tracker.fap    # Binaire compilé prêt à copier dans /ext/apps/GPIO/
```

### Fichiers persistants sur la carte SD du Flipper

> **Sécurité** : aucune clé API ni mot de passe WiFi n'est stocké dans le code source ; tout reste uniquement sur la carte SD du Flipper (et ces fichiers sont ignorés par `.gitignore`).

| Chemin sur la carte SD | Format | Rôle |
| :--- | :--- | :--- |
| `/ext/apps/GPIO/colis_tracker.fap` | Binaire FAP | Application installée (`Apps → GPIO → Suivi Colis`) |
| `/ext/apps_data/colis_tracker/parcels.cfg` | `Nom\|Numero` (1 par ligne, max 10) | Liste de tes colis (éditable depuis le Flipper ou un PC) |
| `/ext/apps_data/colis_tracker/api.cfg` | `provider\ncle\n` | Fournisseur et clé API (ou URL proxy) |
| `/ext/apps_data/colis_tracker/wifi.cfg` | `SSID\nMotDePasse\n` | Identifiants WiFi (hérite de `tram_t3a/wifi.cfg` si absent) |
| `/ext/apps_data/colis_tracker/cache.cfg` | Texte interne | Dernier statut connu (affichage hors-ligne + détection MAJ) |
| `/ext/apps_data/colis_tracker/settings.cfg` | 4 lignes (`0`/`1`) | Préférences sauvegardées (vibreur, sonnerie, auto-MAJ, rétroéclairage) |

### Protocole & flux réseau

1. **Flipper Zero ↔ ESP32-S2 (UART 115200 bauds)** via **FlipperHTTP v2.2.0** :
   * `[PING]` → `[PONG]`, `[WIFI/STATUS]`, `[WIFI/SAVE]`, `[WIFI/CONNECT]`, `[WIFI/SCAN]`.
   * `[POST/HTTP]` (Ship24, 17TRACK) ou `[GET/HTTP]` (La Poste, Cainiao, Proxy), TLS géré par l'ESP32-S2.
2. **Accumulateur & parseur embarqué** :
   * Buffer heap dédié de **16 Ko** (`RESP_ACCUM_SIZE`) réassemblant sans coupure les réponses JSON minifiées supérieures à 4 Ko.
   * Parseurs JSON C légers sans dépendance externe, avec décodage UTF-8 / `\u00xx` vers ASCII propre pour les polices Flipper.

---

## Installer rapidement (sans compiler)

1. Télécharger [`dist/colis_tracker.fap`](dist/colis_tracker.fap) et le copier sur la carte SD du Flipper dans `/ext/apps/GPIO/colis_tracker.fap` (via **qFlipper** ou l'application mobile Flipper).
2. Flasher le WiFi Devboard (ESP32-S2) avec **[FlipperHTTP v2.2.0](https://github.com/jblanked/FlipperHTTP)**.
3. Lancer **`Apps → GPIO → Suivi Colis`**, configurer le WiFi + la clé API dans **`Opt▶`** (ou déposer `api.cfg` sur la SD), puis ajouter un colis avec **`OK`** ou **`◀Colis`**.

---

## Compiler depuis les sources

Fermer **qFlipper** (pour libérer le port COM du Flipper Zero), brancher le Flipper en USB-C et exécuter :

```powershell
python -m pip install ufbt
cd flipper-colis
ufbt           # Compile dist/colis_tracker.fap
ufbt launch    # Copie dans /ext/apps/GPIO/colis_tracker.fap et lance l'app
```

---

## Dépannage rapide

* **`Module WiFi non detecte`** : vérifier que le WiFi Devboard est bien clipsé sur les pins GPIO et flashé avec FlipperHTTP v2.x (appuyer sur `RESET` sur la carte WiFi si besoin).
* **`WiFi non connecte`** : l'ESP32-S2 ne fonctionne qu'en **2,4 GHz** (sur iPhone en partage de connexion, activer *Maximiser la compatibilité*).
* **`Cle API` affiché en bas** : aucune clé API n'est configurée pour ce transporteur (seul Cainiao fonctionne sans clé) — renseigner une clé Ship24 / 17TRACK / La Poste via `Opt▶` ou `api.cfg`.
* **`! Reseau`** : perte temporaire de WiFi, clé invalide ou numéro non trouvé — appuyer sur `OK` pour relancer.
* **Port COM inaccessible lors de `ufbt launch`** : fermer **qFlipper** qui verrouille le port série.
