# Faisceau moteur neuf — tableau de câblage

Créé le 23 décembre 2026 pour la carte Speeduino n° 2 (v0.4.3d) et le nouvel adaptateur. **35 voies**, dont 4 de réserve. Les broches de la carte viennent du schéma v0.4 (`speeduino/speeduino-v0-4-3d-tht-schema.pdf`, feuille 5) et ont été comparées une à une, sans doublon. Les colonnes vides se remplissent pendant le câblage.

## Connecteur proposé : TE AMPSEAL 35 voies

| Pièce | Référence | Prix relevé (recherche du 23/12) |
|---|---|---|
| Embase coudée pour circuit imprimé | **776163-1** | [RS](https://ie.rs-online.com/web/p/products/7181462) 13,37 € HT · 16,45 € TTC |
| Fiche femelle étanche (côté faisceau) | **776164-1** | [RS](https://befr.rs-online.com/web/p/products/6809437) 17,24 € HT · 20,26 € TTC, contacts non compris |
| Contacts à sertir | **770854-1** × 40 | Kit fiche + contacts [eBay](https://www.ebay.co.uk/itm/132180933878) 17,35 £ |

- Fil accepté : **0,5 à 1,5 mm²**, isolant de 1,7 à 2,7 mm. 8 A par contact étamé, 17 A doré.
- Embase et fiche doivent avoir **le même détrompeur** (-1 avec -1, noir).
- Empreinte KiCad : absente de la bibliothèque officielle consultée ; [SnapMagic](https://www.snapeda.com/parts/1-776180-1/TE%20Connectivity/view-part/) en propose pour la 1-776180-1. À comparer au plan TE avant toute commande.

## Voies de l'adaptateur

| Repère | Fonction | Broche carte | Destination | 1er démarrage | Voie du connecteur | Couleur du fil | Bip OK |
|---|---|---|---|---|---|---|---|
| **INJ1** | Injecteur 1 (commande) | 1 + 40 | Injecteur 1, fil côté carte | Oui | | | ☐ |
| **INJ2** | Injecteur 2 (commande) | 2 + 39 | Injecteur 2, fil côté carte | Oui | | | ☐ |
| **INJ3** | Injecteur 3 (commande) | 3 + 4 | Injecteur 3, fil côté carte | Oui | | | ☐ |
| **INJ4** | Injecteur 4 (commande) | 5 + 6 | Injecteur 4, fil côté carte | Oui | | | ☐ |
| **BOB1** | Bobine 1 (signal 5 V) | 7 | Bobine cylindre 1, broche signal | Oui | | | ☐ |
| **BOB2** | Bobine 2 (signal 5 V) | 34 | Bobine cylindre 2, broche signal | Oui | | | ☐ |
| **BOB3** | Bobine 3 (signal 5 V) | 33 | Bobine cylindre 3, broche signal | Oui | | | ☐ |
| **BOB4** | Bobine 4 (signal 5 V) | 8 | Bobine cylindre 4, broche signal | Oui | | | ☐ |
| **RAL** | Électrovanne de ralenti | 37 | Électrovanne ; l’autre fil au 12 V après contact | Oui | | | ☐ |
| **VENT** | Ventilateur | 15 | Fil GRN du relais de ventilateur (thermocontact gardé) | Oui | | | ☐ |
| **POMPE** | Relais de pompe | 16 | Bobine du relais de pompe, côté masse | Oui | | | ☐ |
| **CT** | Compte-tours | 17 | Fil BLU du combiné, borne C9 | Facultatif | | | ☐ |
| **MAP** | Pression d’admission | 11 | PST 1, signal pression | Fil posé, bout isolé | | | ☐ |
| **EAU** | Température d’eau | 19 | Bosch NTC M12 | Oui | | | ☐ |
| **AIR** | Température d’air | 20 | Sonde Honda, puis PST 1 | Oui | | | ☐ |
| **O2** | Lambda 0-5 V | 21 | Sortie du contrôleur large bande | Fil posé, bout isolé | | | ☐ |
| **TPS** | Papillon | 22 | Capteur de papillon, curseur | Oui | | | ☐ |
| **CAM** | Came | 24 | Capteur Hall, broche 1 | Oui | | | ☐ |
| **VILO** | Vilebrequin (2e capteur Hall du kit) | 25 | Capteur Hall, broche 1 | Oui | | | ☐ |
| **5V-1** | 5 V capteurs | 13 | Papillon, PST 1 | Oui | | | ☐ |
| **5V-2** | 5 V capteurs | 28 | 2 × PST-F 1 | Fil posé, bout isolé | | | ☐ |
| **M-1** | Masse capteurs | 12 | Papillon, eau, air, PST 1 | Oui | | | ☐ |
| **M-2** | Masse capteurs | 23 | 2 capteurs Hall, broche 2 | Oui | | | ☐ |
| **M-3** | Masse capteurs | 9 ou 10 | 2 × PST-F 1, contrôleur lambda (masse analogique) | Fil posé, bout isolé | | | ☐ |
| **ESS** | Pression d’essence | A9, connecteur J5 | PST-F 1 essence, broche 2 | Fil posé, bout isolé | | | ☐ |
| **HUI** | Pression d’huile | A10, connecteur J5 | PST-F 1 huile, broche 2 | Fil posé, bout isolé | | | ☐ |
| **VSS** | Vitesse | VSS, connecteur J5 | Capteur de la boîte, fil BLU/WHT | Facultatif | | | ☐ |
| **12V** | Alimentation de la carte (2 voies) | Bornier 12V | Relais principal, fusible 3 A | Oui | | | ☐ |
| **GND** | Masse de la carte (2 voies) | Bornier GND | Point de masse unique du bloc | Oui | | | ☐ |
| **RES** | Réserve (4 voies) | — | — | — | | | ☐ |

- **Broche 34 = bobine 2.** L'ancien schéma KiCad de l'adaptateur la nommait IGN4.
- Libres sur la carte : 14 (Flex), 18 (embrayage), 35, 36, 38 (sorties non utilisées). Les broches 26, 27 et 29 à 32 (capteurs inductifs, moteur pas à pas) ne servent pas ici.

## Fils qui ne passent pas par la carte

| Fil | De | À | Protection |
|---|---|---|---|
| 12 V injecteurs | Relais principal | Les 4 injecteurs, 2e fil | 10 A |
| 12 V bobines | Relais principal | Les 4 bobines | 15 A |
| **Masse des bobines** | Les 4 bobines | **Directement au bloc** | — |
| 12 V capteurs Hall | Relais principal | Broche 3 des 2 capteurs | 3 A, avec la carte |
| 12 V électrovanne | Relais principal | Électrovanne, 2e fil | 10 A, avec les injecteurs |
| 12 V pompe | Relais de pompe | Pompe | 15 A, à vérifier avec sa notice |
| Commande du relais principal | Après contact (fusible 17, à vérifier) | Bobine du relais principal | — |
| 12 V contrôleur lambda | Relais principal | Contrôleur | 5 A |

Fusibles et sections (plan n° 5) : valeurs usuelles, pas issues d'une fiche.

## Brochage des connecteurs de capteurs

| Capteur | Broches | Source |
|---|---|---|
| Capteurs Hall (kit Honed HDP40), × 2 | 1 = signal, 2 = masse du signal, **3 = 12 V** (pas 5 V) | Notice Honed du dépôt |
| Bosch PST-F 1 (0 261 544 01F), × 2 | 2 = pression, 3 = 5 V, 4 = masse, 5 = température (non utilisée) | Fiche Bosch du dépôt |
| Vitesse (VSS) | BLK/YEL = alimentation, BLK = masse, BLU/WHT = signal | Manuel Honda 23-114 |
| Bosch NTC M12 (eau) | 2 broches, sans sens | Résistance simple |
| Bosch PST 1 | **À relever** sur sa fiche | Fiche non lue |
| Bobines NGK U5014, 4 broches | **À relever** sur le faisceau actuel avant de le débrancher | Aucune source trouvée |
| Papillon Honda | **À relever** sur le faisceau actuel | — |

## Règles de masse

1. Un seul point de masse sur le bloc moteur, relié au − batterie par une tresse.
2. Masse de la carte : **2 fils de 1,5 mm²** (2 voies GND) vers ce point ; le contact AMPSEAL n'accepte pas plus gros.
3. Masse des bobines : directement au bloc, jamais par la carte.
4. Masse des capteurs : à la carte seulement (M-1, M-2, M-3).
5. Boîtier à fusibles : sa propre masse, contrôlée avant chaque mise sous tension.
6. Blindage des câbles Hall : relié à la masse côté carte seulement.
