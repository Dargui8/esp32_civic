# Fiches techniques — Honda D16Y3 sous Speeduino

Ce dossier rassemble la documentation des pièces du projet. Pour chaque pièce, on note sa source, et si elle est
**officielle** (constructeur, projet Speeduino, EFI Analytics) ou **non officielle** (forum, revendeur).

Ce qui manque est marqué **à ajouter**. Pour déposer un fichier : sur GitHub, **Add file → Upload files**.

## Matériel monté

| Pièce | Référence |
|---|---|
| Véhicule | Châssis Civic **EJ9** (habitacle et faisceau intérieur d'origine EJ9, pas encore raccordés au faisceau moteur) ; usage visé : quotidien ; carburant **SP98** (propriétaire, 5/11/2026) |
| Moteur | Honda D16Y3 (code lu sur le bloc), provenant d'une autre voiture, probablement une EJ6 (non certain). **Refait entièrement par le propriétaire** : démonté, inspecté, jeux aux soupapes réglés, distribution recalée et revérifiée début novembre 2026 (propriétaire, 5/11). Pas de calculateur ni d'essai moteur avant ce montage. Calculateur Honda d'origine de ce moteur : absent. Compressions 9 à 9,5 bar, uniformes |
| Calculateur | Speeduino, carte v0.4, firmware 202402 |
| Logiciel | TunerStudio MS Lite 3.2.03 |
| Allumage | Kit Honed Developments D & B Series (HDP40), capteurs Hall de came Honda série K |
| Bobines | NGK U5014, marquage `105N R06 02 S 003 00 0025354724`, étincelle unique |
| Injecteurs | Honda d’origine D16Y3 : ensemble **06164-P06-A02** (identification catalogue). Marquage lu : « Keihin », fabriqué au Japon, plus 4 chiffres différents sur chaque injecteur (série ou lot, pas une référence). **Résistance mesurée : 12 Ω** (propriétaire, 15/11/2026) = injecteurs haute impédance, pilotables directement par la carte v0.4. 240 cc/min : donnée du projet, pression de référence non documentée |
| Régulateur de pression d'essence | AEM 25-304BK, réglable. Vis de réglage non touchée depuis la réception (indiqué par le propriétaire le 3 novembre 2026) : réglage d'usine 40 psi (notice p. 4), **pas encore mesuré** sur la voiture |
| Capteur MAP | **Depuis le 26/11 : MPX4250AP soudé sur la carte** (JP11 ponté 2-1, durite du collecteur, 1,8 V à l'arrêt ; préréglage « MPX4250A » 10-260 kPa). Avant : Denso 079800-3000, 5 V, marquage PS-30 : **signal collé à 5 V sur alimentation externe, remplacé le 26/11** (propriétaire) par un **Denso 079800-3000 identique** (marquage « 5V PS-30 3R27 », photo du 26/11) : même calibration (préréglage « Denso 079800 » 0-173 kPa ; tune à 0-174) |
| Sonde d’eau ECU | **37870-PJ7-003**, TW5 Matsushita — référence du montage d’origine D16Y3 |
| Sonde de température d’air | **37880-P05-A00** — référence du montage d’origine D16Y3 |
| Corps de papillon / TPS | **16400-P1G-E01** (GRS3A), retenu sur correspondance visuelle signalée par le propriétaire le 3 novembre 2026 ; TPS non référencé séparément |
| Sonde lambda | **Sonde étroite à 1 fil, non chauffée** (photo du 25/11) ; remplacement futur traité à part dans la section « Lambda — évolution ultérieure » |
| Ralenti | Pas de vanne de ralenti pilotée par la carte |
| Pompe à essence | Neuve, achetée sur Autodoc d'après le numéro de châssis, caractéristiques d'origine |
| Faisceau moteur | Neuf, fait par le propriétaire ; bobines reliées directement au Speeduino, plus de distributeur |
| Carte Speeduino (photos du 25/11) | Capteur **MPX4250AP soudé sur la carte** (en plus du MAP Denso) ; cavalier JP11 = choix du capteur sur A3. Pastilles **JP6 à JP10 fermées d'origine** (Flex, ventilateur, pompe, compte-tours, launch → IDC 14 à 18 ; corrigé le 22/12, notées ouvertes par erreur) : à couper seulement pour libérer une broche. JP11 fermé en 1-2 d'origine. Un fil jaune soudé, rôle à identifier |

## Documents

| Pièce | Document | Source | Statut | Ce qu'on y trouve |
|---|---|---|---|---|
| Carte Speeduino v0.4 | [speeduino/speeduino-v0-4-4d-smd-schema.pdf](speeduino/speeduino-v0-4-4d-smd-schema.pdf) | [speeduino/Hardware](https://github.com/speeduino/Hardware/tree/master/v0.4/SMD/Latest) | officiel | Schéma complet, version CMS v0.4.4d (7 pages) |
| Carte Speeduino v0.4 | [speeduino/speeduino-v0-4-3d-tht-schema.pdf](speeduino/speeduino-v0-4-3d-tht-schema.pdf) | [speeduino/Hardware](https://github.com/speeduino/Hardware/tree/master/v0.4/THT/Latest) | officiel | Schéma complet, version traversante v0.4.3d (7 pages) |
| Carte Speeduino v0.4 | [Page wiki de la carte](https://wiki.speeduino.com/en/boards/v04) | wiki Speeduino | officiel | Contenu non relu |
| Kit Honed HDP40 | [Page produit](https://honeddevelopments.com/product/d-b-series-trigger-kit/) | Honed Developments | officiel | Capteurs Hall de came Honda série K, capteurs « Trigger » et « Home » ; un calage au strobo est nécessaire |
| Kit Honed HDP40 | [Manuel PDF](honed/HDP40-01-and-HDP40-06-DB-Series-Trigger-Kit-10APR26.pdf) | [Honed Developments](https://honeddevelopments.com/manuals/) | officiel | Montage, brochage p. 5 et configuration 8+1 sur arbre à cames p. 6 ; fichier fourni, révision interne 03 du 23DEC25 |
| Capteurs Hall du kit Honed | [Manuel Honed, p. 2 et 5](honed/HDP40-01-and-HDP40-06-DB-Series-Trigger-Kit-10APR26.pdf) | Honed Developments | officiel pour le kit | Référence 37510-PNB-003 ; broche 1 : signal, 2 : masse signal, 3 : 12 V. Respecter la vue du connecteur p. 5 ; cette alimentation ne signifie pas que l’entrée ECU accepte 12 V |
| Capteur MAP Denso 079800 | [speeduino.ini, préréglage « Denso 079800 »](https://github.com/speeduino/speeduino/blob/202402/reference/speeduino.ini#L3169) | code Speeduino 202402 | officiel | `mapMin=0, mapMax=173` (kPa) ; vise la famille 079800 en général |
| Capteur MAP Denso 079800 | [Fil de forum cité par speeduino.ini](http://speeduino.com/forum/viewtopic.php?f=18&t=510&p=7023#p7021) | forum Speeduino | non officiel | Parle du 079800-**1771**, pas du -3000 |
| Bobines NGK U5014 | [Catalogue NGK 2021](allumage/ngk-ignition-coils-leads-2021.pdf) | [NGK Part Finder](https://www.ngkpartfinder.co.uk/assets/Uploads/NGK_Ignition_coilsleads_Lowres_2021.pdf) | officiel | U5014 = stock 48041, 4 broches, 1 sortie, connecteur rouge. **À ajouter** : affectation des broches et courbe de dwell constructeur |
| Bobines (voisine U5015) | [HP Academy, Audi R8 ignition coil dwell](https://www.hpacademy.com/forum/general-tuning-discussion/show/audi-r8-ignition-coil-dwell-settings) | forum | non officiel | 1,7 ms pour la U5015, chiffre attribué à NGK ; autre référence que la U5014. Même fil, autre intervenant, pour les bobines « R8 » en général : **≈1,6 ms à 14 V ≈ 8 A ; ≈2,5 ms ≈ 16 A, saturées, ne pas aller au-delà (surchauffe)**. Chiffres de forum, pas de NGK |
| Bobines U5014 = VAG 06E905115 | [JT Products](https://en.jt-products.eu/products/ngk-ignition-coil-u5014) ; [buycarparts](https://www.buycarparts.co.uk/ngk/7015779) | revendeurs | non officiel | U5014 = NGK 48041, listée sur VAG 06E905115 (suffixes A à F selon le revendeur) ; équivalent **Bosch 0 986 221 052** cité. Les bobines « R8 » sont la même famille VAG : ce qui est dit sur elles s'applique probablement (hypothèse) |
| Injecteurs 240 cc/min (donnée du projet) | Voir les références d’origine ci-dessous | Catalogue Honda 17ST301 | constructeur reproduit | 06164-P06-A02 identifié ; **à ajouter** : impédance, temps mort et débit avec pression de référence |
| Régulateur AEM 25-304BK | [carburant/aem-25-304bk-regulateur-pression-instructions.pdf](carburant/aem-25-304bk-regulateur-pression-instructions.pdf) | [AEM, notice officielle](https://documents.aemelectronics.com/609dbef758b9e71e573f8a5a11771ed139bfd92a.pdf) | officiel | Réglable de 20 psi au maximum de la pompe ; prise de dépression 1:1 ; réglé à 40 psi en usine (p. 4) ; pression mesurée **au ralenti, durite de dépression débranchée et pincée** (p. 4) ; Civic 96-00 EX : 40-47 psi (tableau p. 6, le D16Y3 n'y figure pas) |
| Régulateur AEM 25-304BK | [Page produit](https://www.aemelectronics.com/products/fuel_delivery/adjustable_fuel_pressure_regulators/parts/25-304BK) | AEM | officiel | Donné pour B20B4, D16Y8, F22B1/B2 |
| Capteur de pression d'essence Bosch PST-F 1 (envisagé) | [carburant/bosch-pst-f-1-capteur-pression-essence.pdf](carburant/bosch-pst-f-1-capteur-pression-essence.pdf) | [Bosch Motorsport, fiche officielle](https://www.bosch-motorsport.com/content/downloads/Raceparts/Resources/pdf/Data%20sheet_70496907_Pressure_Sensor_Combined_PST-F_1.pdf) | officiel | Pression **relative** d'essence 0-10 bar et température ; alimentation 4,75-5,25 V ; sortie 0,5-4,5 V ratiométrique, 400 mV/bar, décalage 500 mV ; tolérance ±1,2 % de la pleine échelle de 0 à 100 °C ; filetage M10x1 à cône d'étanchéité, clé de 27, 24 Nm ; connecteur Bosch trapézoïdal, contre-pièce F02U.B00.751-01 (broche 2 pression, 3 alimentation, 4 masse, 5 température, résistance de rappel 4,6 kΩ) ; protégé contre surtension, inversion de polarité et court-circuit ; référence 0261.544.01F ; fiche du 27/01/2026 |
| Sondes d’eau et d’air Honda | Voir les références d’origine ci-dessous | Catalogue Honda 17ST301 | constructeur reproduit | Eau 37870-PJ7-003 ; air 37880-P05-A00 ; **à ajouter** : tables résistance/température |
| Capteur de papillon Honda | [Manuel Honda Civic 1999, connecteur ECM/PCM C, borne 27](https://content.instructables.com/FYT/UKSB/IKOAR3S2/FYTUKSBIKOAR3S2.pdf) | Manuel constructeur, copie hébergée par un tiers | référence comparative, D16Y7 | Environ 0,5 V fermé et 4,8 V ouvert ; **à confirmer sur le capteur du montage D16Y3**, pas une validation de son brochage |
| TunerStudio | [Aide en ligne](https://www.tunerstudio.com/index.php/support/manuals) | EFI Analytics | officiel | Pas de manuel utilisateur complet en PDF |

## Wiki Speeduino (officiel)

- [Injector Characteristics](https://wiki.speeduino.com/en/configuration/Injector_Characteristics) — temps d'ouverture typique : 0,9 à 1,5 ms.
- [Spark Settings](https://wiki.speeduino.com/en/configuration/Spark_Settings) — « Going Low » pour la grande majorité des montages ; Fixed Angle pour le calage.
- [Dwell](https://wiki.speeduino.com/en/configuration/Dwell)
- [Dual Wheel](https://wiki.speeduino.com/en/decoders/Dual_Wheel)
- [Trigger Setup](https://wiki.speeduino.com/en/configuration/Trigger_Setup)
- [Sensor Calibration](https://wiki.speeduino.com/en/configuration/Sensor_Calibration)
- [O2](https://wiki.speeduino.com/en/configuration/O2) — une sonde large bande est fortement recommandée pour régler.
- [Tuning](https://wiki.speeduino.com/en/tuning/Tuning)

## Code du firmware 202402 (officiel)

Le dépôt `noisymime/speeduino` redirige maintenant vers `speeduino/speeduino`.

- [init.cpp, lignes 438-441](https://github.com/speeduino/speeduino/blob/202402/speeduino/init.cpp#L438-L441) et [ligne 611](https://github.com/speeduino/speeduino/blob/202402/speeduino/init.cpp#L611) : le Required Fuel est le carburant d'un cycle complet à VE 100 %.
- [decoders.cpp, lignes 817-820](https://github.com/speeduino/speeduino/blob/202402/speeduino/decoders.cpp#L817-L820) : en Dual Wheel avec « Cam Speed », l'angle entre dents = 720° ÷ nombre de dents.

## À ajouter

- [x] Manuel Honed HDP40 (dans `honed/`)
- [x] Catalogue officiel NGK identifiant la U5014 (dans `allumage/`)
- [ ] Brochage et courbe de dwell constructeur NGK U5014
- [x] Référence catalogue de l’ensemble injecteur d’origine
- [ ] Caractéristiques électriques et hydrauliques des injecteurs d’origine
- [ ] Pression d'essence réglée sur le régulateur AEM (mesurée selon la notice, p. 4)
- [ ] Adaptateur M10x1 à cône (capteur Bosch PST-F 1) vers le raccord Honda du filtre à essence
- [ ] Tables des sondes d'eau et d'air Honda
- [x] Références d’origine des sondes eau/air intégrées au matériel du projet
- [x] Papillon 16400-P1G-E01 retenu sur correspondance visuelle du propriétaire
- [ ] Plage de tension et calibration TPS du papillon retenu : valeurs comparatives disponibles, mesures à confirmer
- [ ] Schéma de câblage de la voiture

## Résultat des recherches du 3 novembre 2026

Les documents sont distingués des valeurs réellement relevées sur la voiture. Les cases restent ouvertes lorsqu’une référence voisine ne suffit pas à valider le montage.

| Élément restant | Résultat et prochaine information nécessaire |
|---|---|
| U5014 | Catalogue constructeur ajouté. Aucune courbe de dwell constructeur ni affectation certaine des broches trouvée lors de cette recherche. Ne pas reprendre le dwell de la U5015 comme valeur validée pour la U5014. |
| Injecteurs | Référence catalogue 06164-P06-A02 identifiée ; voir les sources et limites ci-dessous. Impédance, pression de référence du débit et temps mort restent à documenter. |
| Pression AEM | La notice est déjà présente. La pression effectivement réglée doit être mesurée sur la voiture selon la p. 4 ; la valeur d’usine ne prouve pas le réglage actuel. |
| Sondes eau/air | Références d’origine identifiées : TW5 37870-PJ7-003 et IAT 37880-P05-A00 ; tables résistance/température encore à documenter. |
| TPS | Repères 0,5 V fermé / 4,8 V ouvert trouvés dans le manuel Honda cité ci-dessus, pour une autre variante. Relever les valeurs du montage et calibrer ses butées dans TunerStudio. |
| Câblage voiture | Un schéma d’origine ne documente pas les modifications EJ9 / D16Y3 / Speeduino / Honed / bobines. Il faut relever les connecteurs, broches, masses, alimentations et protections du faisceau réel. |

### Précisions sur le manuel Honed

- **Honed** : p. 6, 8 dents Trigger + 1 Home par tour d’arbre à cames, capteurs Hall, front descendant et pull-up. Tune actuel (`CurrentTune.msq`) : `TrigEdge` et `TrigEdgeSec` = FALLING, conforme à la p. 6. Les angles suggérés aux pages Haltech et Link sont propres à ces configurations : ils ne constituent pas un angle Speeduino validé. Calage à contrôler à la lampe stroboscopique. Le nom du fichier indique 10APR26, mais la page de garde porte 23DEC25, révision 03.

### Mesure de la pression d'essence

- **Outil** : un manomètre d'essence gradué jusqu'à environ 100 psi (7 bar), avec un raccord Honda. Exemple de kit vendu pour les Civic 1988-2000 : [B&M 46054](https://888murrays.com/b-m-46054-fuel-pressure-gauge) (source revendeur, non officielle).
- **Où le brancher** : à la place de la vis de service de 6 mm, sur le banjo du filtre à essence ([manuel d'atelier Civic 1995, 1.5 L](https://workshop-manuals.com/honda/civic_sedan/l4-1.5l_sohc_(16_valve)/powertrain_management/fuel_delivery_and_air_induction/fuel_pressure_release/system_information/service_and_repair/), autre moteur que le D16Y3). Sans vis de 6 mm : raccord à la place du banjo de 12 mm, M12 x 1,25 vers 1/8 NPT ([exemple d'adaptateur](https://www.vmsracing.com/products/honda-acura-fuel-pressure-gauge-adapter-banjo-bolt-fitting-12mm-bolt-kit-1-8-npt-filter), revendeur). **À vérifier sur la voiture** avant d'acheter.
- **Conditions** (notice AEM) : moteur au ralenti, durite de dépression du régulateur débranchée et pincée (p. 4) ; moteur refroidi s'il a tourné dans les deux heures, rondelle de la vis de service remplacée à chaque desserrage (p. 3).
- **Cible** : 40-47 psi pour toutes les Civic 96-00 du tableau AEM (p. 6) ; le D16Y3 n'y figure pas.
- **Capteur au lieu du manomètre** (choix du propriétaire le 3 novembre 2026 : du Bosch) : Bosch PST-F 1, voir le tableau Documents. Lecture : bar = (tension − 0,5) ÷ 0,4 ; 40-47 psi = environ 1,60 à 1,80 V. Filetage M10x1 à cône : **adaptateur vers le raccord Honda à trouver**.
- **Qui lit le capteur** : l'ESP32, avec un pont diviseur par 2 (plage précise de l'ADC : 150-2450 mV à 11 dB, [Espressif](https://docs.espressif.com/projects/esp-idf/en/v4.4/esp32/api-reference/peripherals/adc.html)) ; ou l'entrée pression d'essence du firmware Speeduino (`fuelPressureEnable`, désactivée dans le tune actuel, broche par défaut A14 ; broche libre sur la carte v0.4 non vérifiée).

## Références d’origine D16Y3 et variantes de catalogue

Recherche approfondie du 3 novembre 2026, sur la base du matériel d’origine D16Y3 indiquée par le propriétaire, sans exiger de marquage lisible. Comparaison des fiches Honda Civic 1.6 iLS **5 portes**, catalogue 17ST301 : fiche 18196 (1995, boîte automatique) et fiche 18290 (1996, boîte manuelle). Cette comparaison documente des montages précis, pas toutes les destinations commerciales ; elle ne permet pas d’attribuer chaque différence uniquement à l’année ou uniquement à la boîte.

| Pièce | Référence relevée | Variantes / portée |
|---|---|---|
| Sonde d’eau ECU, TW5 Matsushita | **37870-PJ7-003** | Identique dans les deux fiches, repère 13 du groupe pompe à eau. |
| Sonde de température d’air | **37880-P05-A00** | Identique dans les deux fiches, repère 11 du collecteur d’admission. |
| Ensemble injecteur, repère 1 | **06164-P06-A02** | Identique dans les deux fiches. Le catalogue européen le nomme « PACKING SET, INJECTOR » ; le catalogue Honda US le nomme « Fuel Injector Set ». Ne pas le confondre avec les joints séparés 16472-PD6-000 et 16473-PD6-000. |
| Corps de papillon complet | **16400-P1G-E01** (GRS3A), retenu pour le projet | Correspondance visuelle signalée par le propriétaire le 3 novembre 2026. Variante de catalogue : 16400-P1K-E51 (GR52A). Le TPS n’est pas détaillé séparément ; la ressemblance ne valide pas les caractéristiques électriques. |
| MAP d’origine | **37830-P0G-S00**, remplacement affiché **37830-PAA-S00** | Identique dans les deux listes de papillon ; cela ne démontre pas une équivalence avec le Denso -3000 conservé sur le projet. |

Les références **37750-PH2-014** (« Thermo unit », jauge) et **37760-P00-003** (« Thermo switch A-93 », thermocontact) figurent à côté de la TW5 : ce sont des composants distincts, pas deux autres calibrations de sonde ECU.

### Sources Honda des références

Catalogues constructeur reproduits par le réseau de vente de pièces Honda :

- [Admission 1995 automatique](https://www.parts-honda.uk/honda-cars/CIVIC/1995/16ILS/ENGINE/INTAKE-MANIFOLD-SOHC-16L-VTEC-95-96-/17ST301/E__0301/1/18196) ; [admission 1996 manuelle](https://www.honda-car-parts.com/honda-cars/CIVIC/1996/16ILS/ENGINE/INTAKE-MANIFOLD-SOHC-16L-VTEC-95-96-/17ST301/E__0301/1/18290).
- [Pompe à eau et sondes 1995 automatique](https://www.parts-honda.uk/honda-cars/CIVIC/1995/16ILS/ENGINE/WATER-PUMP-SOHC-/17ST301/E__1500/1/18196) ; [1996 manuelle](https://www.honda-car-parts.com/honda-cars/CIVIC/1996/16ILS/ENGINE/WATER-PUMP-SOHC-/17ST301/E__1500/1/18290).
- [Papillon 1995 automatique](https://www.parts-honda.uk/honda-cars/CIVIC/1995/16ILS/ENGINE/THROTTLE-BODY-SOHC-16L-VTEC-95-96-/17ST301/E__0101/1/18196) ; [papillon 1996 manuelle](https://www.honda-car-parts.com/honda-cars/CIVIC/1996/16ILS/ENGINE/THROTTLE-BODY-SOHC-16L-VTEC-95-96-/17ST301/E__0101/1/18290).
- [Dénomination Honda US de 06164-P06-A02](https://www.hondapartsnow.com/genuine/honda~injector~set~fuel~06164-p06-a02.html).

### Ce que l’identification résout et ce qui reste à documenter

- Les références des sondes eau/air et de l’ensemble injecteur sont désormais identifiées par catalogue ; leur recherche ne dépend plus de marquages sur les pièces.
- Les courbes résistance/température des sondes, l’impédance documentée et le temps mort des injecteurs restent à trouver dans une source technique applicable. La référence commerciale seule ne fournit pas ces paramètres.
- Le débit **240 cc/min** reste une donnée du projet, non confirmé par les catalogues consultés avec sa pression différentielle de référence.
- Le papillon 16400-P1G-E01 est retenu sur correspondance visuelle du propriétaire. La recherche d’identification de l’ancienne lambda est mise de côté, son remplacement étant prévu.


## Lambda — évolution ultérieure

Le propriétaire prévoit d’installer plus tard une sonde plus récente. La lambda est traitée séparément du matériel d’origine retenu pour le projet ; aucune référence de remplacement n’est choisie à ce stade. Les recherches sur l’ancienne sonde sont conservées ci-dessous à titre documentaire, sans tâche active pour identifier sa variante.

- [ ] Choisir ultérieurement la sonde et, si nécessaire, son contrôleur compatible.
- [ ] Documenter alors le câblage et la calibration correspondants dans Speeduino.

### Documentation disponible

| Pièce | Document | Source | Statut | Ce qu’on y trouve |
|---|---|---|---|---|
| Sonde large bande Bosch LSU ADV / ADV pre Turbo | [Fiche PDF fournie](lambda/adv_pre_turbo.pdf) | Bosch Motorsport | document constructeur fourni | Sonde large bande nécessitant un contrôleur compatible LSU ADV ; document conservé pour étude, ne constitue pas le choix de la future sonde |

- **Bosch LSU ADV** : la fiche fournie indique un fonctionnement avec une unité d’évaluation adaptée (LT4 ADV citée). La sonde seule ne fournit pas directement un signal large bande 0–5 V exploitable par Speeduino. [Fiche actuellement publiée par Bosch](https://www.bosch-motorsport.com/content/downloads/Raceparts/Resources/pdf/Data%20Sheet_69086859_Lambda_Sensor_LSU_ADV/ADV_pre_Turbo.pdf) : lien de provenance complémentaire, sans affirmer que cette édition est identique au fichier fourni.

### Anciennes références d’origine — pour mémoire

| Pièce | Référence relevée | Portée |
|---|---|---|
| Lambda | **36531-P1K-E01** | Fiche 1995 automatique consultée. |
| Lambda avant | **36531-P1K-E11**, remplacement affiché **36531-P2R-A01** | Fiche 1996 manuelle consultée. Il existe donc plusieurs références de catalogue ; ne pas présenter une seule comme universelle au D16Y3. |

- [Lambda 1995 automatique](https://www.parts-honda.uk/honda-cars/CIVIC/1995/16ILS/ENGINE/EXHAUST-MANIFOLD-SOHC-/17ST301/E__0400/1/18196) ; [lambda 1996 manuelle](https://www.honda-car-parts.com/honda-cars/CIVIC/1996/16ILS/ENGINE/EXHAUST-MANIFOLD-SOHC-/17ST301/E__0400/1/18290).

### Large bande : choix proposé (2/12/2026)

| Élément | Choix | Source | Fiabilité |
|---|---|---|---|
| Sonde | **Bosch LSU 4.9, réf. 0 258 017 025** (5 fils), filetage M18×1,5 comme la sonde actuelle → se visse dans le trou existant | [Amazon.fr, sonde Bosch](https://www.amazon.fr/Bosch-0258017025-258017025-Sonde-doxygne/dp/B00BL6M5T6) | revendeur |
| Contrôleur | **AEM 30-0300 X-Series** (jauge 52 mm + contrôleur), livré avec une LSU 4.9 ; sorties **0-5 V**, RS232, CAN | [Amazon.com](https://www.amazon.com/AEM-30-0300-X-Series-Wideband-Controller/dp/B0184TSI84) ; [Wiring Specialties](https://www.wiringspecialties.com/aem-x-series-wideband-afr-sensor-controller/) | revendeurs |
| Échelle 0-5 V essence | 8,5:1 à 18,0:1 AFR (à confirmer dans la notice AEM) | [Vivid Racing](https://www.vividracing.com/-p-152718974.html) | revendeur |
| Branchement | 12 V après contact avec fusible ; masse au même point que la carte ; sortie 0-5 V → entrée O2 de la carte (IDC 21, Arduino A8) ; masse analogique → masse capteurs de la carte | — | règle générale |
| TunerStudio | `egoType` = Wide Band ; Tools → Calibrate AFR Sensor : préréglage AEM ou « linéaire » avec les deux points de la notice | `speeduino.ini` 202402 (`egoType`, `std_ms2geno2`) | code officiel |
| Prudence | Contrefaçons signalées sur des kits AEM vendus en ligne : acheter chez un vendeur reconnu, vérifier la marque Bosch gravée sur la sonde | avis eBay cité par la recherche | témoignage isolé |

#### Autres contrôleurs possibles (2/12/2026)

| Contrôleur | Ce qui est sourcé | Source |
|---|---|---|
| **Zada Tech**, contrôleur seul (sans jauge) + LSU 4.9 | Sortie analogique **linéaire 0 V = 7,4 AFR → 5 V = 22,39 AFR** ; 1,8 m de câble | [turbozentrum.de](https://www.turbozentrum.de/Wideband-AFR-controller-74-224-and-Bosch-LSU-49-sensor-Zada-Tech) (revendeur) |
| **Bosch Motorsport Lambdatronic LT4** | Jusqu'à 4 sondes LSU 4.2 / 4.9 / Mini-LSU 4.9 ; **4 sorties 0-5 V** configurables (logiciel RaceCon / Modas Sport) ; plage lambda 0,75-10,12 ; matériel de compétition | [Bosch Motorsport, fiche LT4](https://www.bosch-motorsport.com/content/downloads/raceparts/Resources/pdf/Data%20Sheet_75422859_Lambdatronic_LT4.pdf) (officiel) |
| **Lecteur maison** (branche `Lamdba` du dépôt) | Pico, sonde LSU ADV pilotée directement, schéma provisoire du 4/11, jamais essayé | `lecteur-lambda/` sur la branche `Lamdba` |

### Variantes lambda explicitement listées par Denso

Le [catalogue officiel Denso 2024, page imprimée 66](https://assets.denso-am.eu/production/attachments/DENSO-Lambda-Sensors-Product-Catalogue-2024.pdf) comporte les lignes suivantes pour le **D16Y3**. Ce sont des références de remplacement Denso, pas des numéros de pièces Honda d’origine.

| Période / condition imprimée | Montage direct avant catalyseur | Universelle avant catalyseur |
|---|---|---|
| 01/1995–06/1996, sans condition de boîte sur cette ligne | — | DOX-0125 |
| 07/1996–01/1997, ATM (automatique) | — | DOX-0109 |
| 07/1995–06/1996, M (manuelle) | DOX-1409 | DOX-0109 |

Les périodes se chevauchent : conserver les conditions de boîte et vérifier le connecteur/nombre de fils pour choisir la variante. Ce tableau prouve plusieurs possibilités et ne constitue pas une correspondance univoque de chaque numéro Honda ci-dessus.

## Recherche du 5 novembre 2026 — données pour la prochaine carto

Hôtes non joignables depuis la session cloud : wiki.speeduino.com, speeduino.com, efianalytics.com, manuals.autorepairshq.com, hondabook.ru. Les pages du wiki ont été lues dans leur source GitHub (`speeduino/wiki.js`). « Résumé de recherche » = valeur vue dans un moteur de recherche, page non ouverte.

### Allumage (dwell)

| Donnée | Valeur | Source | Fiabilité |
|---|---|---|---|
| Tension nominale des dwells Speeduino | 12 V ; courbe de correction à 100 % à 12 V | [wiki *Dwell*](https://github.com/speeduino/wiki.js/blob/master/configuration/Dwell.md) | officiel |
| Protection de sur-dwell | au moins 3 ms au-dessus des dwells nominaux | même page | officiel |
| Bobines « R8 » (famille VAG 06E905115) | ≈1,6 ms à 14 V ≈ 8 A ; ≈2,5 ms ≈ 16 A = saturées | [HP Academy](https://www.hpacademy.com/forum/general-tuning-discussion/show/audi-r8-ignition-coil-dwell-settings) | forum |
| Cible déduite pour Speeduino | ≈1,9 ms à 12 V (1,6 × 14 ÷ 12, calcul) | — | calcul |

### Ralenti

| Donnée | Valeur | Source | Fiabilité |
|---|---|---|---|
| Électrovanne Civic 1996-2000 | Honda **36450-P2J-J01** | [hondapartsconnection](https://www.hondapartsconnection.com/oem-parts/honda-1996-2000-honda-valve-assembly-electronic-air-control-36450p2jj01) | catalogue revendeur |
| Résistance mesurée | **11,3 Ω** (≈1,2 A à 14 V, calcul) | propriétaire, 15/11/2026 | mesure |
| Fréquence d'origine, sens | **non trouvés** | — | — |
| Mode conseillé | Open+Closed loop pour un nouveau montage ; régler d'abord la courbe en boucle ouverte, gains PID à 0 | [wiki *Idle*](https://github.com/speeduino/wiki.js/blob/master/configuration/Idle.md) | officiel |
| Vanne à 0 % | certaines restent entrouvertes, se ferment puis se rouvrent quand le % monte : à tester | même page | officiel |

### Injection et essence

| Donnée | Valeur | Source | Fiabilité |
|---|---|---|---|
| Injecteurs D16Y3 (référence, débit, temps d'ouverture) | **non trouvés** | — | — |
| Injecteur Keihin 06164-P8A-A00 (D16Y8, autre moteur) | 11,7 Ω ; 300 cc/min à 3 bar | annonce revendeur (URL non retenue) | revendeur, autre moteur |
| Pression d'essence D16Y5-Y8 (pas Y3) | 265-314 kPa dépression débranchée ; ≈196-245 kPa branchée | [manualslib, manuel Civic p. 502](https://www.manualslib.com/manual/464698/Honda-Civic.html?page=502) | manuel Honda, résumé de recherche |

### Sondes

| Donnée | Valeur | Source | Fiabilité |
|---|---|---|---|
| Préréglage Honda dans TunerStudio | **aucun** (GM, Chrysler, Ford, Saab, Mazda, Mitsu, Toyota, RX-7, VW, BMW) | `speeduino.ini` 202402, l. 5733-5765 | code officiel |
| Méthode | 3 points mesurés (résistance à 3 températures) dans « Calibrate Thermistor Tables » | même fichier | code officiel |
| Courbes 37870-PJ7-003 et 37880-P05-A00 | **non trouvées** | — | — |
| MAP Denso 079800 (préréglage) | 0-173 kPa | `speeduino.ini` 202402, l. 3169 | code officiel, sans suffixe -3000 |
| MAP 079800-3000 | 0,40 V à 10 kPa ; 4,77 V à 170 kPa (≈2,9 V à 101 kPa par calcul) | [Speed Science NZ](https://www.speedscience.co.nz/collections/all-products/products/honda-oem-knock-sensor-b-dh-series) | revendeur, page non ouverte |

### Moteur

| Donnée | Valeur | Source | Fiabilité |
|---|---|---|---|
| Alésage × course | 75 × 90 mm, 1 590 cm³ | [drifted.com](https://www.drifted.com/d16-engine/) | blog |
| Taux de compression D16Y3 | 9,4:1 | [dailydriven.ro](https://dailydriven.ro/fr/sur-le-moteur-d16-de-honda-1579807) | blog |
| Compressions D16Y3 (nominal, minimum, écart) | **non trouvées** ; pour mémoire D16 VTEC Del Sol 1996 : 1 700 kPa nominal, 950 kPa minimum | autorepairshq, résumé de recherche | autre moteur |
| Ordre d'allumage, calage de base, régime de ralenti | **non trouvés** en source ouverte | — | — |

### TunerStudio

- **VE Analyze Live** (réglage automatique de la VE) : réservé à la version enregistrée (79,95 $ affichés), pas dans MS Lite. [efianalytics](https://www.efianalytics.com/register/viewProduct.jsp?productCode=TunerStudioMS), résumé de recherche.

## Schémas Honda fournis par le propriétaire (25/11/2026) — manuel d'atelier Civic, pages 23-112 à 23-115

| Circuit | Ce que montre le schéma |
|---|---|
| Ventilateur de radiateur (23-112) | Relais dans la boîte sous le capot. **Bobine** : alimentée par le fusible **n° 17 (7,5 A)** de la boîte sous le tableau de bord (après contact), retour par le fil **GRN** vers le **thermocontact ECT, fermé au-dessus de 93 °C (199 °F)**, à la masse G101 ; le fil GRN part aussi vers l'ECM/PCM. **Moteur** : fusible n° 57 (20 A), fil BLK/RED, masse G201. → La sortie ventilateur du Speeduino se branche sur le **fil GRN** (elle met à la masse, comme le thermocontact). |
| Compte-tours (23-114, 23-115) | Signal sur le fil **BLU** venant du **module d'allumage (ICM)**, borne C9 du combiné. « 100 tr/min pour 200 impulsions par minute » = **2 impulsions par tour** (une par étincelle sur un 4 cylindres). → Sortie TACHO-OUT du Speeduino sur ce fil BLU ; réglage `tachoDiv` = Normal attendu (une impulsion par allumage, à confirmer à l'essai). Si l'aiguille ne bouge pas : résistance de rappel au 12 V à essayer (hypothèse). |
| Compteur de vitesse (23-114, 23-115) | Capteur VSS **à 3 fils** sur la boîte : BLK/YEL (alimentation), BLK (masse G101), BLU/WHT (signal) ; 60 km/h = 637 tr/min du VSS. |
| Après contact | Fusibles **n° 15 et n° 25 (7,5 A)** (combiné) et **n° 17 (7,5 A)** (relais ventilateur), boîte sous le tableau de bord. |

### Adaptateur du propriétaire (schéma KiCad J2 24 voies → J1 40 voies de la carte)

- J1 reprend la numérotation de l'IDC : 11 MAP, **14 Flex (proto 1), 15 FAN (proto 2), 16 Fuel (proto 3), 17 TACH (proto 4), 18 Clutch (proto 5)**, 19 CLT, 20 IAT, 21 O2, 22 TPS, 23 GND, 24 CAM, 25 CRANK, 37 PWM_IDLE.
- Les pastilles JP6 à JP10 relient les sorties Flex, ventilateur, pompe, compte-tours et embrayage à ces broches proto 1 à 5 (schéma v0.4).
- Circuit imprimé de l'adaptateur (capture du 25/11) : sur J1, les broches **14 à 18 (proto 1 à 5) et 37 (PWM_IDLE) ne sont pas routées** ; sur J2, les voies 9, 12 et 13 sont marquées « x » (libres).
- Hypothèse renforcée : le fil jaune soudé sur la carte est celui de l'électrovanne de ralenti sur la broche 37, que l'adaptateur ne fait pas passer.

### Autres pièces vues (photos du 25/11)

- **Antidémarrage Honda** : boîtier Honda Lock **HLI 502**, transpondeur 125 kHz. Sur l'origine, il dialogue avec le calculateur Honda ; le Speeduino ne l'utilise pas (hypothèse : sans effet sur le démarrage, sauf s'il coupe un circuit dans le faisceau EJ9, à vérifier au raccordement). La voiture n'a donc plus d'antidémarrage actif.
- **Combiné d'instruments** : le manuel distingue les versions avec et sans compte-tours (pages des ampoules) ; vérifier que celui de la voiture en a un avant de câbler JP9.
