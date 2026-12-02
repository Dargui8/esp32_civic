# Liste de souhaits — capteurs et pièces pour faire tourner la Civic correctement

Créée le 2 décembre 2026. D16Y3 sous Speeduino v0.4 (firmware 202402). Règle du projet : **Bosch d'abord**. Les références et les sources détaillées sont dans `fiches-techniques/README.md` ; ce qui reste à faire est dans `A-FAIRE.md`.

Statut : 🛒 à acheter · 🔎 à vérifier avant d'acheter · ✅ en place / rien à acheter.

## 0. Le jeu de capteurs Bosch (courbes publiées = calibrage exact)

Demande du propriétaire (2/12/2026) : des sondes **toutes Bosch**, pour saisir dans TunerStudio les valeurs de la fiche constructeur au lieu de mesures approximatives.

| Rôle | Capteur Bosch | Ce qui est sourcé | Montage sur le D16Y3 | Réglage Speeduino |
|---|---|---|---|---|
| **Mélange** | **LSU 4.9**, 0 258 017 025 | Large bande 5 fils, M18×1,5 ([fiche Bosch Motorsport LSU 4.9](https://www.bosch-motorsport.com/content/downloads/Raceparts/Resources/pdf/Data%20Sheet_69034379_Lambda_Sensor_LSU_4.9.pdf)) | Trou actuel de la sonde (M18×1,5) | Via un contrôleur 0-5 V ; tout Bosch : **Lambdatronic LT4** |
| **Eau** | **NTC M12**, 0 280 130 026 | M12×1,5, clé de 19, −40 à 130 °C, **2,5 kΩ ±5 % à 20 °C** ([fiche Bosch Motorsport NTC M12](https://www.bosch-motorsport.com/content/downloads/Raceparts/Resources/pdf/Data%20Sheet_70101387_Temperature_Sensor_NTC_M12.pdf)) | **Même filetage que la sonde Honda 37870-PJ7-003 (M12×1,5)** selon des revendeurs ([NRF](https://webshop.nrf.eu/honda-9103-7947-11557-10729.html)) : remplacement direct ; connecteur Bosch 2 voies à prévoir | 3 points pris dans la fiche Bosch (le préréglage « Saab (Bosch) » de Speeduino est proche, hypothèse) |
| **Pression d'admission + air** | **PST 1** (capteur combiné pression + température, « TMAP »), 0 261 230 333 | 0,1 à 1,15 bar, −40 à 130 °C ([fiche Bosch Motorsport PST 1 / PST 3](https://www.bosch-motorsport.com/content/downloads/Raceparts/Resources/pdf/Data%20Sheet_70513419_Pressure_Sensor_Combined_PST_1/PST_3.pdf)) | Sur le collecteur d'admission : **embase ou adaptateur à prévoir** (fixation à bride) | MAP : `mapMin`/`mapMax` d'après la fiche ; air : 3 points de la fiche. Remplace le MPX4250 de la carte **et** la sonde d'air figée à 15 °C |
| **Pression d'essence** (plus tard) | **PST-F 1** | Fiche dans `fiches-techniques/carburant/` | Sur la rampe | Entrée analogique libre à trouver |

**Restent d'origine** (pas besoin de Bosch, ils se calibrent par mesure ou ne demandent pas de courbe) : capteur de papillon Honda (calibré par TunerStudio), capteurs Hall de came du kit Honed, électrovanne et injecteurs Honda.

**À vérifier avant d'acheter**
- Le connecteur et la rondelle d'étanchéité de la NTC M12 ; la longueur de la tige dans le boîtier de thermostat.
- L'emplacement et l'adaptateur du PST 1 sur le collecteur ; si ce n'est pas possible, garder le MPX4250 de la carte pour la pression et chercher une sonde d'air Bosch filetée.
- Les numéros relevés sur les pièces reçues (des variantes 0 281 / 0 261 existent pour les capteurs combinés).

### Autres MAP Bosch envisagés, et le MAF (2/12/2026)

| Pièce | Ce qui est sourcé | Verdict pour un D16Y3 atmosphérique |
|---|---|---|
| **0 261 230 302** (TMAP pression + air) | 0,2-2,5 bar (20-250 kPa), sortie 5 V ratiométrique, −40 à 130 °C ; 0,4 V à 20 kPa, 4,65 V à 250 kPa (un seul revendeur) ([Xtra Motorsport](https://xtramotorsport.com/product/bosch-combined-pressure-sensor-250kpa/)) | Même plage que le MPX4250 de la carte : pas de gain sur la pression, seulement la sonde d'air en plus. Intéressant **si un turbo est prévu** (le revendeur le donne jusqu'à ≈ 1,5 bar de pression de suralimentation). Calcul pour TunerStudio (hypothèse, d'après ces 2 points) : ≈ −2 kPa à 0 V, ≈ 269 kPa à 5 V |
| **0 261 230 247** | Revendeurs : capteur de pression d'admission Porsche (911, Boxster, Cayenne…). **Plage et courbe non trouvées** ([stockwiseauto](https://stockwiseauto.com/bosch-0261230247-manifold-absolute-pressure-sensor)) | Écarté : sans courbe publiée, on perd l'intérêt du calibrage exact |
| **PST 1, 0 261 230 333** | 0,1-1,15 bar (fiche Bosch Motorsport) | **Le meilleur pour un atmosphérique** : toute la plage utile, deux fois plus fine que 20-250 kPa |
| **MAF (débitmètre)** | `speeduino.ini` 202402 : sources de charge possibles **MAP, TPS, IMAP/EMAP** seulement ; aucun réglage MAF | **Inutilisable** pour doser avec ce firmware |

## 0 bis. Capteurs en plus que la carte sait lire (firmware 202402)

Entrées déjà prises sur la v0.4 : A0 air, A1 eau, A2 papillon, A3 MAP, A4 batterie, A5 baromètre (par JP11), A8 lambda. Libres sur l'Arduino Mega : A6, A7, A9 à A15 (A9 et A10 sortis sur le petit connecteur de la carte, à côté de « VSS » et « D21 », photo du 26/11). Réglages vérifiés dans `speeduino.ini` 202402.

| Priorité | Capteur | Ce qu'il apporte | Réglage Speeduino | Pièce |
|---|---|---|---|---|
| 1 | **Pression d'huile** | Coupure moteur automatique si la pression tombe (protection) + journal | `oilPressureEnable`, `oilPressurePin` (ex. A10), `oilPressureProtEnbl`, `oilPressureProtTime`, `engineProtectType` | Capteur de pression Bosch 0-5 V (type PST-F 1, à choisir pour l'huile) + raccord sur le bloc |
| 2 | **Pression d'essence** | Vérifie le régulateur en continu, explique un mélange pauvre | `fuelPressureEnable`, `fuelPressurePin` (ex. A9) | Bosch **PST-F 1** (fiche dans le dépôt) + raccord sur la rampe |
| 3 | **Vitesse du véhicule** | Vitesse et rapport engagé dans les journaux ; utile pour le ralenti en roulant | `vssMode` (impulsions par km), `vssPin` (entrée « VSS » de la carte) | **Déjà sur la voiture** : capteur VSS 3 fils de la boîte (manuel 23-114) — seulement le câblage |
| 4 | **Baromètre en continu** | Correction de l'altitude et de la météo pendant la marche, pas seulement au démarrage | `useExtBaro`, `baroPin` A5 | **Gratuit si le MAP passe au Bosch PST 1** : le MPX4250 de la carte devient baromètre (JP11 ponté 2-3) |
| 5 | **Contacteur de direction assistée / climatisation** | Monte le ralenti quand la direction ou la clim force | `idleUpEnabled`, `idleUpPin` | Contacteur d'origine de la Civic s'il existe — seulement le câblage |
| plus tard | Contacteur d'embrayage | Launch control, passage à la volée (piste) | `launchPin` (JP10) | Contacteur de pédale |
| non | Cliquetis, éthanol (flex) | La v0.4 n'a pas d'étage cliquetis ; SP98 sans éthanol | `knock_mode`, `flexEnabled` | — |

## 1. Indispensables pour régler

| # | Pièce | Pourquoi | Référence proposée | Lien / source | Statut |
|---|---|---|---|---|---|
| 1 | **Sonde lambda large bande** | Sans mesure du mélange, la VE se règle à l'aveugle ; la sonde actuelle est une étroite à 1 fil, non chauffée | **Bosch LSU 4.9, 0 258 017 025** (5 fils, M18×1,5 : se visse dans le trou actuel) | [Amazon.fr](https://www.amazon.fr/Bosch-0258017025-258017025-Sonde-doxygne/dp/B00BL6M5T6) | 🛒 |
| 2 | **Contrôleur large bande, sortie 0-5 V** | La sonde ne se lit pas directement : le contrôleur la chauffe et sort 0-5 V vers l'entrée O2 (IDC 21) | Au choix : **Zada Tech** (sans jauge, 0 V = 7,4 → 5 V = 22,39 AFR, sonde incluse) ; **AEM 30-0300** (avec jauge, sonde incluse) ; **Bosch Lambdatronic LT4** (compétition) | [Zada Tech](https://www.turbozentrum.de/Wideband-AFR-controller-74-224-and-Bosch-LSU-49-sensor-Zada-Tech) · [AEM 30-0300](https://www.amazon.com/AEM-30-0300-X-Series-Wideband-Controller/dp/B0184TSI84) · [Bosch LT4](https://www.bosch-motorsport.com/content/downloads/raceparts/Resources/pdf/Data%20Sheet_75422859_Lambdatronic_LT4.pdf) | 🛒 |

> Contrefaçons signalées sur des kits vendus en ligne : vérifier le marquage Bosch gravé sur la sonde.

## 2. Électronique de la carte (après l'incident de masse du 25/11)

| # | Pièce | Pourquoi | Référence | Statut |
|---|---|---|---|---|
| 3 | **Carte Speeduino v0.4** de remplacement | Seulement si le plan n° 3 (`A-FAIRE.md`) la met en cause : sortie d'injecteur en court-circuit, tension lue instable malgré une bonne masse | Speeduino v0.4 (avec capteur MAP MPX4250 intégré, comme l'actuelle) | 🔎 |
| 4 | **ULN2003** (DIP-16) | Sortie ventilateur (O5) morte ; à garder en réserve même si la carte est changée | ULN2003A, boîtier DIP-16 | 🛒 |
| 5 | Arduino Mega 2560 de réserve | L'ancien a perdu sa sortie 47 ; un de rechange évite d'être bloqué | Arduino Mega 2560 | 🔎 (déjà remplacé une fois) |

## 3. Capteurs à contrôler avant d'acheter

| # | Capteur | État connu | Si à remplacer | Statut |
|---|---|---|---|---|
| 6 | **Température d'air** | Figée à 15 °C dans tous les journaux ; 2,9 kΩ vers 20 °C mesurés le 25/11 (la sonde répond) : piste du câblage ou de la calibration d'abord | Bosch **PST 1** (section 0) ; origine Honda 37880-P05-A00 | 🔎 |
| 7 | **Thermocontact de ventilateur** | Seule commande du ventilateur tant que la sortie Speeduino est en panne ; fermé au-dessus de 93 °C (manuel 23-112) : test à l'ohmmètre dans l'eau chaude | Référence d'origine à relever sur la pièce | 🔎 |
| 8 | Capteur MAP | ✅ Résolu : capteur **MPX4250AP de la carte** (1,8 V à l'arrêt, durite raccordée). Le Denso 079800-3000 de la voiture est hors service | — | ✅ |
| 9 | Sonde d'eau | Répond (3,1 kΩ vers 17 °C), mais courbe Honda non publiée | Bosch **NTC M12** 0 280 130 026 (section 0) | 🛒 |
| 10 | Injecteurs, électrovanne de ralenti | ✅ 12 Ω et 11,3 Ω, fonctionnent | — | ✅ |

## 4. Outils de mesure

| # | Outil | Pour quoi | Statut |
|---|---|---|---|
| 11 | **Manomètre de pression d'essence** (raccord sur la rampe) | Pression jamais mesurée ; régulateur AEM réglé d'usine à 40 psi (≈ 276 kPa) | 🛒 |
| 12 | **Rallonge haute tension de bougie** (ex. Lisle 20580) + stroboscope inductif simple | Lire le calage réel avec des bobines crayon | 🛒 |
| 13 | **Thermomètre infrarouge** | 2ᵉ et 3ᵉ points de calibration des sondes ; surveiller l'eau sans ventilateur | 🛒 |
| 14 | « Add-a-fuse » (prise de fusible) | Prendre un après-contact propre (fusible n° 17, 7,5 A) pour le contrôleur lambda | 🛒 |

## 5. Plus tard, utile mais pas indispensable

| # | Pièce | Pourquoi | Source | Statut |
|---|---|---|---|---|
| 15 | Capteur de pression d'essence **Bosch PST-F 1** | Enregistrer la pression d'essence dans les journaux au lieu d'un manomètre ponctuel | `fiches-techniques/carburant/bosch-pst-f-1-capteur-pression-essence.pdf` | 🔎 (entrée analogique libre à trouver) |
| 16 | Lecteur lambda maison (Pico, Bosch LSU ADV) | Projet de la branche `Lamdba`, schéma provisoire jamais essayé ; à valider contre un contrôleur du commerce | branche `Lamdba` | 🔎 |

## Ordre d'achat conseillé

1. Sonde Bosch LSU 4.9 + contrôleur 0-5 V (1, 2), et la sonde d'eau Bosch NTC M12 (remplacement direct).
2. ULN2003 (4), et la carte (3) seulement si le plan n° 3 la condamne.
3. Manomètre, rallonge de bougie, thermomètre infrarouge (11 à 13).
4. Bosch PST 1 une fois son montage sur le collecteur trouvé.
