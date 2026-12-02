# Liste de souhaits — capteurs et pièces pour faire tourner la Civic correctement

Créée le 2 décembre 2026. D16Y3 sous Speeduino v0.4 (firmware 202402). Règle du projet : **Bosch d'abord**. Les références et les sources détaillées sont dans `fiches-techniques/README.md` ; ce qui reste à faire est dans `A-FAIRE.md`.

Statut : 🛒 à acheter · 🔎 à vérifier avant d'acheter · ✅ en place / rien à acheter.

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
| 6 | **Température d'air** | Figée à 15 °C dans tous les journaux ; 2,9 kΩ vers 20 °C mesurés le 25/11 (la sonde répond) : piste du câblage ou de la calibration d'abord | Origine Honda 37880-P05-A00 | 🔎 |
| 7 | **Thermocontact de ventilateur** | Seule commande du ventilateur tant que la sortie Speeduino est en panne ; fermé au-dessus de 93 °C (manuel 23-112) : test à l'ohmmètre dans l'eau chaude | Référence d'origine à relever sur la pièce | 🔎 |
| 8 | Capteur MAP | ✅ Résolu : capteur **MPX4250AP de la carte** (1,8 V à l'arrêt, durite raccordée). Le Denso 079800-3000 de la voiture est hors service | — | ✅ |
| 9 | Sonde d'eau | ✅ Répond (3,1 kΩ vers 17 °C) ; calibration à 3 points à faire | — | ✅ |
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

1. Sonde Bosch LSU 4.9 + contrôleur 0-5 V (1, 2).
2. ULN2003 (4), et la carte (3) seulement si le plan n° 3 la condamne.
3. Manomètre, rallonge de bougie, thermomètre infrarouge (11 à 13).
