# À faire — D16Y3 / Speeduino

Dernière mise à jour : 23 décembre 2026 (carte n° 2 validée, plan n° 5).

- Câblage voie par voie : [fiches-techniques/faisceau.md](fiches-techniques/faisceau.md)
- Pièces à acheter : [LISTE-DE-SOUHAITS.md](LISTE-DE-SOUHAITS.md)
- Essais et cartographies : [cartographies/README.md](cartographies/README.md)
- Diagnostic terminé (plans 1 à 4) : [HISTORIQUE-DIAGNOSTIC.md](HISTORIQUE-DIAGNOSTIC.md)

# Plan n° 5 — Nouvel adaptateur, faisceau neuf, capteurs Bosch

## Contexte
- **La carte n° 2 est validée** (décision du propriétaire, 23/12). Mesuré au banc : 5,01 V, 0,006 A, rien ne chauffe, les 8 commandes bonnes, U2 remontée, sorties injecteurs et bobines commandées depuis TunerStudio, batterie lue stable (11,6 V pour 12,0 V affichés).
- Les essais en charge, du ventilateur et des entrées sont **considérés comme bons**. Ils seront confirmés sans travail en plus à l'étape 5, contact mis.
- **Le diagnostic est terminé, on construit.** Choix du propriétaire : adaptateur redessiné, faisceau moteur neuf, premier démarrage sans MAP, puis Bosch PST 1.
- **Objectif** : un faisceau propre et documenté, avec des masses justes, où chaque capteur Bosch a déjà sa place.

## Étape 1 — Figer le brochage (papier, avant tout achat)
Broches de la carte vérifiées sur le schéma v0.4 (numérotation 1-20 / 21-40 du propriétaire).

| Groupe | Fonction → broche carte | Voies |
|---|---|---|
| Injecteurs | 1 → **1+40**, 2 → **2+39**, 3 → **3+4**, 4 → **5+6** | 4 |
| Bobines | 1 → **7**, 2 → **34**, 3 → **33**, 4 → **8** | 4 |
| Commandes | Électrovanne **37**, ventilateur **15**, pompe **16**, compte-tours **17** | 4 |
| Capteurs | MAP **11**, eau **19**, air **20**, lambda **21**, papillon **22**, came **24**, vilebrequin **25** | 7 |
| Capteurs ajoutés | Essence **A9**, huile **A10**, vitesse **VSS** (petit connecteur **J5**, pas le gros) | 3 |
| Alimentation des capteurs | 5 V **13, 28** | 2 |
| Masse des capteurs | **12, 23** | 3 |
| Alimentation de la carte | 12 V et masse, 2 voies chacun, vers le bornier | 4 |
| Réserve | | 4 |
| **Total** | | **35** |

- À corriger par rapport à l'ancien schéma KiCad : la broche **34 est la bobine 2** (elle y est notée IGN4).
- Repartir du faisceau actuel pour relever ce qui marche : **les 4 fils de chaque bobine** (brochage NGK non trouvé en source) et les capteurs Hall. Photo et étiquette avant de débrancher.

## Étape 2 — Adaptateur v2 dans KiCad
1. **Proposé : TE AMPSEAL 35 voies**, embase 776163-1 et fiche 776164-1 (détail dans [faisceau.md](fiches-techniques/faisceau.md)). Critère : un connecteur étanche d'**au moins 35 voies**, embase coudée pour circuit imprimé, avec sa fiche, ses contacts et la pince adaptée. **C'est lui qui fixe le coût** : on compare les prix avant de dessiner.
2. Un petit connecteur de l'adaptateur vers **J5** pour A9, A10 et VSS.
3. Pistes larges pour injecteurs et 12 V, plan de masse, nom de chaque voie sérigraphié.
4. **Imprimer à l'échelle 1:1** et poser le papier sur la carte et le connecteur avant de commander.
5. À réception, sans courant : chaque voie testée au bip, et aucune liaison avec sa voisine.

## Étape 3 — Faisceau neuf
**Les masses, d'abord** : un seul point sur le bloc moteur.
- Masses des bobines : **directement au bloc**, jamais par la carte.
- Masse de la carte : fil court et épais vers ce même point. Bloc → − batterie : tresse.
- Masses des capteurs : **à la carte seulement**, jamais au bloc ni au boîtier à fusibles.
- Boîtier à fusibles : sa propre masse, contrôlée avant chaque mise sous tension.

**L'alimentation**

| Circuit | Protection et relais | Fil |
|---|---|---|
| Carte | Fusible 3 A, relais principal | 0,75 mm² |
| Injecteurs | Fusible 10 A, relais principal | 1 mm² |
| Bobines | Fusible 15 A, relais principal | 1,5 mm² |
| Pompe | Fusible 15 A, **relais commandé par la broche 16** | 1,5 à 2,5 mm² |
| Contrôleur lambda (plus tard) | Fusible 5 A | 1 mm² |
| Capteurs, commandes | — | 0,5 mm² |
| Masse de la carte | — | 2 × 1,5 mm² |

Fusibles et sections sont des valeurs usuelles, à vérifier avec la notice de la pompe et la longueur des fils.

- La bobine du relais principal est prise sur un **après contact** (fusible 17, à vérifier au multimètre).
- La pompe n'est plus alimentée à la main : elle s'arrête avec le moteur.
- Capteurs Hall : alimentés en **12 V** (notice Honed), câble **blindé**, blindage à la masse côté carte seulement, loin des bobines.
- Un code couleur, une étiquette à chaque bout, gaine à la fin, après les contrôles.

## Étape 4 — Les capteurs et leur adaptation

| Capteur | Au premier démarrage | À adapter |
|---|---|---|
| **Eau** : Bosch NTC M12 | **Oui**, remplace la Honda | Filetage M12×1,5 à confirmer sur la pièce, longueur de tige, joint |
| **Air** : sonde Honda | Oui, provisoire | Trouver pourquoi elle reste à 15 °C (le faisceau neuf peut régler ça) |
| **Papillon**, came, vilebrequin | Oui, inchangés | — |
| **PST 1** : pression + air | Fils posés, bout isolé | Embase sur le collecteur, connecteur |
| **LSU 4.9** : mélange | Fils posés, bout isolé | Contrôleur 0-5 V à acheter ; ne pas laisser la sonde dans l'échappement sans la chauffer |
| **PST-F 1 ×2** : essence, huile | Fils posés, bout isolé | Raccords M10×1 ; usage dans l'huile à confirmer |
| **Vitesse** : VSS d'origine | Facultatif | Impulsions par km à relever |

- PST-F 1 : 2 = signal, 3 = 5 V, 4 = masse (fiche du dépôt).
- **Un seul nouveau capteur à la fois**, avec un journal après chacun.

## Étape 5 — Contrôles sur la voiture, avant l'essence
1. Faisceau débranché de la carte : bip de chaque fil, aucun court-circuit 12 V ou 5 V ↔ masse, masse carte ↔ − batterie < 0,1 Ω.
2. **Fusibles des bobines et de la pompe retirés.** Contact mis : voyants éteints, tension stable et égale au multimètre, eau et air à la température ambiante, papillon de 0 à 100 %.
3. Test des injecteurs depuis TunerStudio : un clic par injecteur. Ventilateur avec `fanSP` à 0, puis retour à 90.
4. Fusible des bobines remis, bougies sorties et à la masse, loin de l'essence : aucune étincelle à la mise du contact, puis test de chaque bobine **sur le bon cylindre**.
5. Régime au démarreur, sans injection : synchro, 0 perte.
6. Bougies sèches, huile sans odeur d'essence.

## Étape 6 — Premier démarrage, puis réglage
1. Fusible de la pompe remis, fuites contrôlées, carto 6, journal lancé.
2. À vérifier : tension stable 13,5-14,5 V, pas de saut de température, ralenti tenu.
3. **Calage au stroboscope** avant tout réglage.
4. Puis dans l'ordre : PST 1, lambda, pression d'essence, pression d'huile avec sa protection.
5. Carto 7, puis réglage de la VE avec la lambda. MS Lite suffit, les journaux sont analysés ici.

## À reprendre plus tard

- Calibration de l'eau : 3 points de la fiche Bosch NTC M12 (préréglage « Saab (Bosch) » en attendant, hypothèse).
- Batterie : « Battery Voltage reading offset » +0,4 V si le multimètre confirme 12,0 V au bornier.
- Fréquence de l'électrovanne (160 Hz) et temps d'ouverture des injecteurs (1,0 ms) : valeurs Honda non trouvées.
- Cavalier RESET DSBL (JP12) : posé dans la voiture, retiré pour charger le firmware.
- Bluetooth HC-05 sur J2, combiné et faisceau d'habitacle EJ9.
