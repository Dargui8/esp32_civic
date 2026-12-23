# Historique du diagnostic (novembre-décembre 2026)

Contenu de `A-FAIRE.md` jusqu'au 23 décembre 2026, repris tel quel. Il est clos : la carte n° 2 est validée. Le travail en cours est dans [A-FAIRE.md](A-FAIRE.md).

---

# À faire — D16Y3 / Speeduino

Pièces et capteurs à acheter : `LISTE-DE-SOUHAITS.md`.

Dernière mise à jour : 22 décembre 2026 (plan n° 4 : repartir sur la carte n° 2). Les constats et leurs sources sont dans `cartographies/README.md` (essais, journaux) et `fiches-techniques/README.md` (pièces, recherches).

## Plan n° 4 (22/12) — Repartir sur la carte Speeduino n° 2

### Contexte
- **Carte n° 1 (montée)** : abîmée depuis l'incident de masse du 25/11.
  - La sortie ventilateur de l'ULN2003 est morte.
  - Des injecteurs sont signalés « ouverts en permanence ».
  - La tension batterie lue est instable (de 1,8 à 19,9 V).
- **Carte n° 2 (en stock)** : même révision v0.4.3d, avec ses composants de commande neufs (ULN2003, TC4424, IRLD024, régulateur, protections). Il lui manque les **4 transistors d'injecteurs**, le **capteur MAP**, les **barrettes de l'Arduino** et les **cavaliers** (relevé sur les photos du 22/12).
- **Objectif** : finir la carte n° 2, la **prouver au banc sortie par sortie**, puis la monter sur la voiture avec une masse propre. La n° 1 reste en réserve.

### Étape 0 — Avant de toucher à quoi que ce soit (≈ 10 min)
| # | Action | Pourquoi |
|---|---|---|
| 1 | **Photographier la carte n° 1** dessus et dessous : JP1, JP2/JP3, JP4/JP5, JP7, JP11, le fil jaune | Reproduire les mêmes réglages sur la n° 2 |
| 2 | Noter la position de **JP1** (5 V ou 12 V vers les bobines) | C'est le réglage le plus important à recopier |
| 3 | Dans TunerStudio, **sauvegarder le tune** et noter les calibrations (eau, air, lambda, MAP) | Elles ne sont pas toutes dans le tune |

### Étape 1 — Pièces à réunir
| Pièce | Quantité | Source |
|---|---|---|
| Transistors d'injecteurs, **même marquage que la n° 1 (« P62NS04Z »)** | 4 neufs | Ne pas reprendre ceux de la n° 1 |
| Capteur MAP **MPX4250AP** | 1 | Dessoudé de la n° 1 (il fonctionne), ou neuf ; inutile si le Bosch PST 1 est monté |
| Barrettes mâles pour l'Arduino | 1 jeu | — |
| Cavaliers (2,54 mm) | 5 | JP1, JP2, JP3, JP4, JP5 |
| Pâte thermique, vis et isolants | Comme sur la n° 1 | Montage des transistors sur le boîtier |

### Étape 2 — Assemblage
1. Souder les **4 transistors**, dans le même sens que sur la n° 1 ; les fixer au boîtier comme sur la n° 1.
2. Souder les **barrettes de l'Arduino**.
3. **MPX4250** soudé (méplat vers le haut, comme marqué sur la carte), **JP11 est déjà fermé en 1-2 d'origine** (MAP intégré → A3) : pas d'étain. Si le PST 1 est monté un jour avec le MPX4250 en place, **couper** JP11 entre 1 et 2, sinon les deux capteurs sont reliés ensemble.
4. **JP12 (« RESET DSBL »)** : souder une barrette 2 broches. Cavalier **retiré** pour charger le firmware et pendant les essais au banc ; cavalier **posé** une fois la carte dans la voiture (évite que l'Arduino redémarre à la connexion USB ou sur un parasite ; schéma v0.4, feuille 4, « Reset Protection »).
4. **JP6 à JP10 : ne rien souder.** Ils sont déjà fermés d'origine (continuité mesurée par le propriétaire le 22/12, symbole « ponté » du schéma v0.4, feuille 5).
5. Cavaliers **JP1, JP2/JP3, JP4/JP5** comme sur les photos de la n° 1.
6. **Fil de l'électrovanne** jusqu'à la broche 37, comme le fil jaune de la n° 1.

### Étape 3 — Essais au banc, carte hors voiture
| # | Essai | Attendu | Sinon |
|---|---|---|---|
| 1 | Hors tension, ohmmètre : 12 V ↔ masse, 5 V ↔ masse | Pas de court-circuit | Chercher la soudure en cause avant d'alimenter |
| 2 | 12 V d'une alimentation **limitée à ≈ 0,5 A**, sans Arduino : sortie du régulateur | ≈ 5,0 V | Régulateur ou soudure |
| 3 | Arduino en place, USB : TunerStudio se connecte, firmware 202402 | Connexion | Recharger le firmware |
| 4 | Charger le tune, réécrire les calibrations (eau, air, lambda), MAP « MPX4250A », `fanSP` 90 °C, Burn | Valeurs lues cohérentes | — |
| 5 | **Entrées** : potentiomètre sur le papillon, résistance ≈ 2,5 kΩ sur eau et air, MAP à l'air libre, tension batterie | Papillon 0 → 100 %, ≈ 20 °C, ≈ 100 kPa, tension = celle du multimètre | Noter l'entrée fausse |
| 6 | **Sorties** : lampe témoin 12 V (ou LED + résistance) sur chacune, commande par le mode test de TunerStudio | Chaque lampe s'allume **seulement** quand on la commande | Une lampe allumée en permanence = transistor ou soudure |
|   | → injecteurs 1, 2, 3, 4 | | |
|   | → bobines 1, 2, 3, 4 | | |
|   | → électrovanne (37), ventilateur (15) | | |
| 7 | **Régime** : capteurs Hall branchés (ou simulateur de signaux sur un second Arduino), moteur tourné à la main | Régime affiché, synchro | Vérifier JP2/JP3 et JP4/JP5 |

#### Relevé au banc (23/12, sans Arduino, JP1 sur 5 V)

- Les 4 transistors d'injecteurs sont neufs et soudés. Q3 : commande ↔ masse 101 kΩ, milieu ↔ masse 3,5 MΩ : bon. D7 luit faiblement au branchement, puis s'éteint.
- [x] **Commande de la bobine 2 coupée** (R7 et R3 isolées de l'Arduino 38 et de U2.2) : l'entrée flottait, D1 restait allumée 1 à 10 s au branchement. **Réparé le 23/12** : 38 ↔ U2.2 = 1 kΩ, U2.2 ↔ masse = 100 kΩ. Le « 0 Ω » noté d'abord était un « 0L » (circuit ouvert) du multimètre.
- [ ] U2 (TC4424) retirée pendant la recherche, probablement bonne : souder un support DIP-8 et monter une TC4424A neuve, encoche vers le bas ; D1 et D2 doivent rester éteintes au branchement.
- [x] Les 8 commandes contrôlées sans Arduino (23/12) : 8, 9, 10, 11, 38, 40, 50, 52 ↔ masse = 100 kΩ ; broche ↔ composant = 1 kΩ partout.
- [ ] **Aucune bobine branchée** avant que les 4 voyants IGN restent éteints au branchement.
- [ ] Pas encore relevé : 5 V entre J1 et J6, tenue 2 minutes sous tension.

### Étape 4 — Montage sur la voiture
1. **Masse** : fil court et épais de la borne GND de la carte au bloc moteur, plus le bloc au − batterie. Bobines, électrovanne et boîtier à fusibles à la masse **directement au bloc**.
2. Moteur arrêté, **pompe coupée**, contact mis :
   - fil de commande de chaque injecteur ≈ 12 V ;
   - voyants INJECTORS éteints ;
   - tension lue = multimètre.
3. **Bougies** contrôlées ; si l'huile sent l'essence, la vidanger avant de démarrer.
4. **Démarrage** avec la carto 6 et un journal :
   - tension stable 13,5 à 14,5 V ;
   - MAP qui baisse au ralenti ;
   - aucun calage.
5. M'envoyer le journal → reprise de la **séance 2** (calibrations à chaud, calage au stroboscope, lambda), puis la **carto 7**.

## Plan n° 3 (26/11) — Carte Speeduino : la changer ou pas, et repartir propre

### Contexte

**Ce qui est déjà prouvé abîmé ou anormal depuis l'incident de masse du 25/11**
- La sortie **47 de l'ancien Arduino** ne commandait plus : l'Arduino a été remplacé, et la commande arrive maintenant.
- La **sortie 5 de la puce ULN2003 (U6)** ne met plus le fil à la masse, alors que la commande lui arrive (5 V à l'entrée, 12 V qui restent à la sortie).
- **Journal du 26/11, 16 h 54** :
  - la tension batterie lue varie de 1,8 à 19,9 V moteur tournant ;
  - le ralenti est très bas, avec 6 calages ;
  - le calculateur commande pourtant une injection normale (8 à 15 ms).
- Le propriétaire décrit des **injecteurs qui semblent ouverts en permanence**.

**Ce qu'on cherche** : en environ 20 minutes de mesures, savoir s'il est **quasi sûr que la carte est en cause**. Si oui, le propriétaire la change. Dans tous les cas, on refait ensuite la **masse** pour que ça ne recommence pas.

### Étape 1 — Diagnostic, moteur arrêté, pompe coupée (≈ 20 min)

| # | Mesure | Bon | Carte en cause |
|---|---|---|---|
| 1 | Contact mis : tension sur le **fil de commande (−) de chaque injecteur**, au connecteur de l'injecteur | ≈ 12 V sur les 4 | **≈ 0 V sur au moins un** = transistor de la carte en court-circuit |
| 2 | Voyants **INJECTORS** (D3, D7, D8, D4) de la carte, contact mis, moteur arrêté | Éteints | Allumés fixe |
| 3 | Débrancher un injecteur dont le fil est à 0 V : la tension revient-elle sur la broche de la carte, broche à vide ? | — | La broche reste à la masse = sortie de la carte en court-circuit |
| 4 | Contact coupé : résistance **masse de la carte ↔ − batterie**, cordons du multimètre retirés de la mesure | < 0,1 Ω | — (c'est le câblage, pas la carte) |
| 5 | Contact mis : la tension batterie dans TunerStudio est-elle stable, et égale à celle du multimètre aux bornes de la batterie ? | Stable, ± 0,3 V | Elle saute alors que la batterie est stable et la masse bonne |

#### Décision
- **Le point 1 ou 3 donne « carte en cause »** → **changer la carte**. Avec l'ULN2003 déjà morte, il y aurait plusieurs composants de puissance touchés : une carte neuve est plus sûre qu'une réparation pièce par pièce.
- **Les 4 fils d'injecteurs à 12 V** :
  1. Refaire la masse (étape 2).
  2. Faire un court ralenti avec un journal.
  3. Si la tension lue saute toujours, ou si un injecteur coule encore, **changer la carte**.
  4. Sinon, la garder, et seulement remplacer l'ULN2003 ou passer par la voie 7 pour le ventilateur.

### Étape 2 — Masse, dans tous les cas

- Un fil **court et épais** de la borne GND de la carte jusqu'au bloc moteur, plus un fil du bloc au − batterie.
- Les **masses des bobines, de l'électrovanne et du boîtier à fusibles** vont **directement au bloc**, pas à travers la carte.
- La masse du boîtier à fusibles est vérifiée **avant chaque mise sous tension**.
- **Contrôle** : la tension lue dans TunerStudio reste stable, vers 13,5 à 14,5 V, moteur tournant.

### Étape 3 — Avant de redémarrer

- **Bougies** : si elles sont mouillées, les sécher. Faire tourner au démarreur bougies démontées, injecteurs débranchés, pour vider les cylindres.
- **Huile** : si elle sent l'essence, la vidanger.

### Étape 4 — Si la carte est changée : la remonter

| À reprendre sur la nouvelle carte | Comment |
|---|---|
| Arduino | Le nouveau, firmware 202402 déjà dessus |
| Capteur MAP intégré | **JP11** déjà fermé en 1-2 d'origine, durite du collecteur, préréglage « MPX4250A » |
| Ventilateur | **JP7** déjà fermé d'origine, fil vert sur la broche 15 → fil GRN |
| Électrovanne de ralenti | Fil jaune sur la broche **37**, que l'adaptateur ne fait pas passer |
| Cavaliers de conditionnement | **JP4, JP5** (Primary / Secondary, réglage des pull-ups) dans la même position que sur l'ancienne carte : photo de l'ancienne avant le démontage |
| Masse | Celle de l'étape 2 |

### Étape 5 — Remise en route, avec la carto 6 et un journal

1. Charger le tune, puis refaire ce qui n'est pas dans le tune :
   - sondes eau et air (GM provisoire) et lambda (Narrowband), par **Write to Controller** ;
   - MAP sur **« MPX4250A »** et `fanSP` à **90 °C**, puis Burn.
2. Contact mis, sans démarrer :
   - fils d'injecteurs à 12 V ;
   - environ 100 kPa ;
   - eau et air à la température ambiante ;
   - tension stable.
3. Démarrer : la tension doit rester stable, le MAP baisser au ralenti, sans aucun calage.
4. M'envoyer le journal. Ensuite, on reprend la séance 2 (calibrations à chaud, calage, lambda), puis la carto 7.

## Méthode

- **Un seul changement par essai**, et **toujours un journal** (`.mlg`) dès que le moteur tourne.
- Chaque mesure est notée tout de suite, au format du bas de page.
- Une étape qui échoue n'arrête pas la séance : on la note et on passe à la suivante.
- L'électrique d'abord, le moteur tournant ensuite, la carto en dernier (une seule **carto 7** avec tous les résultats).

## Matériel à préparer

- Multimètre, thermomètre infrarouge.
- Stroboscope + **rallonge haute tension** de bougie (maison ou Lisle 20580).
- Chargeur : **batterie chargée la veille**.
- Fil, cosses, un « add-a-fuse ».
- PC avec TunerStudio et la **carto 6** (`cartographies/2026-11-15-test-6-ralenti-chaud-plus.msq`).

## Séance 1 — moteur arrêté (≈ 1 h)

| # | Action | Attendu | Sinon |
|---|---|---|---|
| 1 | **Masse du boîtier à fusibles** : cosse refaite, sur métal nu, serrée (incident du 25/11) | Aucun jeu | — |
| 2 | Batterie chargée : tension au repos | ≥ 12,4 V | Batterie à tester ou remplacer |
| 3 | Contact mis : **5 V de la carte** au multimètre | ≈ 5,0 V | Régulateur LM2940 : on s'arrête et on regarde ensemble |
| 4 | Contact mis, TunerStudio : papillon 0 → 100 %, eau et air ≈ ambiante, batterie ≈ 12 V | Cohérent | Noter la valeur fausse |
| 5 | **Masse carte ↔ − batterie** à l'ohmmètre, contact coupé | ≈ 0 Ω | Masse de la carte à refaire |
| 6 | **2ᵉ fil de la sonde d'eau** : masse capteurs de la carte, ou bloc moteur ? | Masse capteurs de la carte | Noter (piste des sauts de température) |
| 7 | **Électrovanne** (IDC 37) : l'autre fil a-t-il le 12 V **après contact** ? | 12 V contact mis, 0 V coupé | Le passer sur un après-contact (fusible 17 à vérifier) |
| 8 | **Ventilateur** : ponter les 2 bornes du connecteur du thermocontact | Il tourne | Autre relais, puis fusibles 17 (7,5 A, sous le tableau de bord) et 57 (sous le capot) — numéros US à vérifier |
| 9 | **Cavaliers JP7 (ventilateur) et JP9 (compte-tours)** sur la carte v0.4 : posés ? reliés à quoi ? | Notés | Câblage à part (« Plus tard ») |
| 10 | **MAP** : tension sur l'Arduino **A3**, contact mis | ≈ 2,9 V | ≈ 0,75 V = le signal se perd sur la carte |
| 11 | **Lambda** : repérer les 4 fils (paire de faible résistance = chauffage) ; 12 V sur le chauffage contact mis | Paire trouvée, 12 V | Noter |
| 12 | **Sondes eau et air à froid** : résistance de chacune + température ambiante au thermomètre | 2 chiffres par sonde | — |

### Résultats de la séance 1 (25/11, propriétaire)

| # | Mesure | Lecture |
|---|---|---|
| 1 | Masse du boîtier à fusibles refaite | OK |
| 2 | Batterie au repos | 12,6 V : bonne |
| 3 | 5 V de la carte | 5,1 V : bon |
| 4 | TunerStudio contact mis | Papillon OK (eau et air affichés : à noter) |
| 5 | Masse carte ↔ − batterie | 0,4 Ω : à recontrôler (cordons du multimètre à soustraire ; la chute de tension moteur tournant, étape 15, tranchera) |
| 6 | 2ᵉ fil de la sonde d'eau | **Va au boîtier à fusibles**, pas à la masse capteurs de la carte : **cause probable des sauts de température** (hypothèse forte) |
| 7 | Électrovanne, autre fil | 12,49 V contact mis (0 V contact coupé : à confirmer) |
| 8 | Ventilateur ponté | Tourne : relais, fusibles et moteur bons ; reste le thermocontact ou la commande Speeduino |
| 9 | Cavaliers JP7 / JP9 | Photo annoncée, pas reçue |
| 10 | MAP sur l'Arduino A3 | **0,77 V** (noté « ohm », lu comme volts) = les 26 kPa affichés : le signal du capteur n'arrive pas à A3. Piste : **cavalier JP11** (choix capteur MAP intégré / externe, schéma v0.4) et continuité broche MAP-EXT de l'IDC → A3 |
| 11 | Lambda | **Un seul fil branché** : ni chauffage, ni masse du signal. Explique l'absence de signal |
| 12 | Sondes à froid | Eau **3,1 kΩ** (bloc 17,2 °C, radiateur 14,7 °C) ; air **2,9 kΩ** (≈20 °C) |

### Ce que montrent les photos (25/11)

- **Pastilles JP6 à JP10** (dessous de la carte) : **fermées d'origine**. *Corrigé le 22/12 : elles avaient été notées « ouvertes » par erreur.* Le ventilateur ne démarrait pas parce que la broche 15 n'était pas câblée, puis à cause de la sortie 47 de l'Arduino et de la sortie O5 de l'ULN2003.
- **Capteur MAP MPX4250AP soudé sur la carte**, en plus du Denso de la voiture. A3 lit 0,77 V moteur arrêté : ni ≈ 2,9 V (Denso), ni ≈ 1,8 V (MPX4250A, formule NXP citée dans `speeduino.ini`). Le **cavalier JP11** choisit le capteur qui va sur A3.
- **Lambda à 1 fil**, non chauffée : signal seulement très chaude, masse par l'échappement.
- Un **fil jaune** soudé sur la carte : rôle à identifier.
- Masses des sondes refaites (propriétaire, 25/11).

## Séance 1 bis — moteur arrêté (≈ 45 min)

| # | Action | Attendu | Sinon |
|---|---|---|---|
| A | Lister les sondes sur la masse de la carte (eau, air, papillon, MAP, capteurs Hall) | Toutes | Finir avant la séance 2 |
| B | **MAP** : position de **JP11** (3 broches près du MPX4250) ; tension sur A3, contact mis, masses refaites | Le capteur voulu sur A3 | — |
| C | **MAP Denso** : tension au connecteur du capteur, puis sur A3 | ≈ 2,9 V aux deux | Bon au capteur, faux sur A3 = JP11 ou piste |
| D | **Ventilateur** : IDC 15 (FAN, proto 2, reliée à JP7) est **libre et non routée** sur l'adaptateur (circuit imprimé du propriétaire, 25/11). Pour sortir : fil volant comme le fil jaune, ou fil vers une voie libre de J2 (9, 12 ou 13 marquées « x », à confirmer) | Voie choisie | — |
| E | **Ponter JP7 à l'étain**, relier IDC 15 au **fil GRN** du thermocontact (côté relais, manuel Honda 23-112) | — | — |
| F | Test : `fanSP` à 20 °C → Burn → contact mis | Le ventilateur tourne | Revoir E |
| G | Remettre `fanSP` à 90 °C → Burn | — | — |
| H | **Fil jaune** : ses deux bouts (photo) | Noté | — |
| I | **Lambda** : le fil va-t-il à l'entrée O2 (Arduino A8) ? | Oui | Le raccorder |

*Compte-tours : JP9 → IDC 17 (TACH, proto 4) → fil **BLU** de l'ancien module d'allumage, au combiné borne C9 (manuel 23-114). Plus tard.*

### Résultats de la séance 1 bis (26/11, propriétaire)

| # | Lecture | Interprétation |
|---|---|---|
| A | Toutes les sondes sur la masse de la carte | Fait |
| B | A3 = 0,72 V ; JP11 : position non relevée | Toujours ≈ 26 kPa |
| C | Au connecteur du capteur MAP : 5,01 V, signal **1,75 V**, masse OK | Le signal se perd entre le capteur (1,75 V) et A3 (0,72 V). Et 1,75 V est bas pour un capteur Honda à l'arrêt (≈ 2,9 V attendus, données revendeur) : la carte tire peut-être le signal vers le bas |
| D-E | IDC 15 libre ; JP7 ponté ; relié au fil GRN | Fait |
| F | `fanSP` = 0 °C, Burn : **le ventilateur ne s'enclenche pas** ; mis à la masse à la main, il tourne | Le relais et le fil GRN sont bons ; la commande de la carte n'arrive pas |
| H | Fil jaune = électrovanne de ralenti (IDC 37) | Confirmé |
| I | Lambda sur IDC 21 ; « pas de continuité » entre 21 et A8 | Normal en mode bip : une résistance de **470 Ω** (R31) est en série sur la carte. À mesurer en ohms |

### Contrôles suivants (moteur arrêté)

- [x] **MAP, capteur seul sur une alimentation 5 V externe** (propriétaire, 26/11) : **signal = 5 V**, collé à l'alimentation. Capteur probablement hors service (hypothèse), ou broches signal/5 V confondues. Vérifier : dépression sur l'embout (seringue, bouche) → le signal bouge-t-il ? Sinon : passer au **MPX4250AP de la carte** (plan B) ou remplacer le capteur.
- [x] **Nouveau capteur MAP monté** (propriétaire, 26/11) : **Denso 079800-3000 identique**, calibration inchangée ; contrôles : signal au capteur et sur A3 moteur arrêté, valeur dans TunerStudio (≈ 100 kPa attendus), dépression → la valeur baisse ; calibration du tune (`mapMin`/`mapMax`) à adapter au nouveau capteur.
- [x] Nouveau capteur : **A3 toujours 0,78 V** ; **470 Ω** entre IDC 11 et A3 : la résistance série est bonne (propriétaire, 26/11). Hypothèse : quelque chose tire A3 vers la masse sur la carte (cavalier JP11, protection « ADC-Clamp-2 » ou condensateur de l'entrée, ou broche A3 de l'Arduino abîmée lors de l'incident du 25/11).
- [x] **Capteur neuf seul, sans la carte, 5 V et masse appliqués : ≈ 0,7 V** (propriétaire, 26/11) = ce que lit A3 : **pas de fuite sur la carte** (hypothèse précédente écartée). Ancien capteur au même test : 5 V. Deux capteurs « faux » dans deux sens opposés = **brochage probablement mal identifié** (hypothèse). Piste non officielle pour un 079800-4250 : rouge/vert = +5 V, jaune/rouge = signal, vert/blanc = masse ([Scribd](https://www.scribd.com/document/651664678/MAP-Sensor-Data)) — à vérifier.
- [x] Autres branchements du capteur neuf sur le banc : aucun ne donne de signal (propriétaire, 26/11).
- [ ] Capteur neuf, branchement qui donne 0,7 V : **aspirer sur l'embout** — la tension bouge-t-elle ? Brochage et tension contact mis à lire dans le **manuel d'atelier Honda** (section PGM-FI, test du capteur MAP).
- [x] Précision (propriétaire, 26/11) : les **1,7 V** relevés venaient du **fil signal côté carte, capteur débranché**. Lecture : ≈ 1,82 V attendus pour le **MPX4250A de la carte à la pression atmosphérique** (formule NXP) → le capteur intégré vit et arrive déjà sur le fil MAP (JP11 probablement ponté 2-1). Capteur Denso branché, ses 0,7 V l'emportent → A3 0,78 V. La calibration du tune ne fait que convertir la tension : pour garder le Denso il faudrait sa vraie courbe (2ᵉ point avec un vacuomètre).
- JP7 ponté et fil vert soudé (photos du 26/11).
- [x] **Plan B en place** (propriétaire, 26/11) : Denso débranché, **1,8 V sur A3**, durite raccordée au capteur de la carte. Reste : préréglage « MPX4250A » (`mapMin` 10, `mapMax` 260) dans TunerStudio → ≈ 100 kPa à l'arrêt (10 + 1,8 / 5 × 250), baisse au ralenti. À reporter dans la carto 7.
- [ ] **Plan B recommandé** : capteur **MPX4250AP de la carte** — JP11 déjà ponté 2-1 selon toute vraisemblance (à confirmer : ≈ 1,8 V sur A3 capteur Denso débranché), **Denso débranché**, durite de dépression du collecteur vers l'embout de la carte, préréglage « MPX4250A » 10-260 kPa ; contrôle ≈ 1,8 V sur A3 à l'arrêt.
- [ ] **Brochage** : capteur débranché, contact mis, côté faisceau : quel fil a 5 V, quel fil est à la masse, quel fil va à l'IDC 11 ? Puis capteur branché, signal mesuré en piquant le bon fil ; aspirer sur l'embout → la tension doit baisser.
- [ ] Tension au connecteur du capteur, carte branchée (≈ 2,9 V attendus) ; **résistance A3 ↔ masse, tout hors tension** (attendu : élevée, des dizaines de kΩ ou plus) ; photo de JP11 ; puis même mesure Arduino Mega retiré du shield pour savoir si c'est le shield ou l'Arduino.
- [ ] **MAP** : tension sur l'IDC 11 côté carte ; résistance IDC 11 ↔ A3 (≈ 470 Ω attendus) ; **photo de JP11**.
- [ ] **Plan B MAP** : utiliser le **MPX4250AP de la carte** (JP11 sur le capteur intégré, durite de dépression du collecteur vers l'embout de la carte, préréglage « MPX4250A » 10-260 kPa ; ≈ 1,8 V sur A3 à l'arrêt).
- [x] Calibration MPX4250A faite ; `fanSP` = 0 : **indicateur Fan allumé dans TunerStudio**, ventilateur arrêté (propriétaire, 26/11) → la commande logicielle part, la panne est entre l'Arduino et le fil GRN.
- [x] Fan ON dans TunerStudio : **0 V relevé sur l'Arduino 47** (propriétaire, 26/11). Or le firmware met la broche à l'état haut en même temps qu'il allume l'indicateur (`auxiliaries.cpp` 202402, `fanControl` : `FAN_ON()` puis le bit Fan ; `fanInv` = No). Donc : point de mesure à confirmer, ou broche tirée à la masse.
- [x] U6 ULN2003, Fan ON (propriétaire, 26/11) : broche 9 = 10,3 V, **broche 5 = 0 V, broche 12 = 0 V**, broche 8 = 0 V. Lecture : (1) la commande de l'Arduino 47 n'arrive pas (Arduino ou entrée de U6 en cause) ; (2) sortie au repos à 0 V alors que la bobine du relais devrait la tirer à 12 V : **le chemin U6 broche 12 → JP7 → IDC 15 → fil GRN est coupé**.
- [x] Continuité U6 broche 12 ↔ JP7 ↔ IDC 15 : **oui** (propriétaire, 26/11 ; première mesure sur une broche mal comptée). Le chemin vers le fil GRN est bon. Les tensions des broches 5 et 12 sont à **remesurer** avec le bon comptage.
- [x] U6 broche 5 ↔ masse, hors tension : **8,9 kΩ** = entrée de l'ULN2003 normale (ordre de grandeur des résistances internes de la puce). → **L'Arduino 47 ne sort pas sa commande** (hypothèse : sortie abîmée lors de l'incident du 25/11).
- [x] **Arduino Mega remplacé** (propriétaire, 26/11), tune rechargé : eau et air affichent **215** (valeur maximale). Cause : les tables des sondes ne sont **pas dans le tune** ; elles s'écrivent par Tools → Calibrate Thermistor Tables → **Write to Controller** ([wiki *Sensor Calibration*](https://github.com/speeduino/wiki.js/blob/master/configuration/Sensor_Calibration.md)). Idem pour la lambda (Calibrate AFR Table).
- [x] Nouvel Arduino, Fan ON : **U6 broche 5 = 5 V** (la commande arrive : l'ancien Arduino 47 était bien en cause), **broche 12 = 0 V**, ventilateur arrêté (propriétaire, 26/11).
- [x] Fan OFF : **U6 broche 12 = 12,89 V** (propriétaire, 26/11) : le fil vert va bien jusqu'à la bobine du relais.
- [x] Fan ON : broche 5 = 5 V, **broche 12 reste à 12 V** (propriétaire, 26/11) → **sortie O5 de l'ULN2003 (U6) hors service** (hypothèse : abîmée lors de l'incident du 25/11, comme la sortie 47 de l'ancien Arduino).
- [ ] **Reporté par le propriétaire (26/11)** ; en attendant, le ventilateur dépend du **thermocontact d'origine** (fermé au-dessus de 93 °C) : le garder branché. Au choix plus tard : **remplacer U6** (ULN2003, DIP-16 ; vérifier ensuite les autres voies : compte-tours, pompe, boost, ralenti 2) ou **voie 7** (« Fan output pin » = 49, pont JP9, fil vert de l'IDC 15 vers l'IDC 17). Avant de souder JP9 : Fan ON, broche 10 de U6 doit tomber à ≈ 0-1 V (avec une charge, sinon test de la broche 7 à 5 V).
- [ ] Fan OFF (`fanSP` 90) : broche 12 ≈ 12 V ? Si 0 V aussi : rien ne tire la sortie, donc le fil vert n'atteint pas le fil GRN sous tension (continuité IDC 15 ↔ fil GRN au thermocontact ; 12 V sur le fil GRN thermocontact débranché, contact mis).
- [ ] Recalibrer eau et air (provisoire : préréglage GM, résistance de rappel 2490 Ω ; définitif : 3 points mesurés), lambda (Narrowband), puis retester le ventilateur avec le nouvel Arduino (broches 5 et 12 de U6).
- [ ] **Test sans soudure** : « Fan output pin » = 49, Burn, `fanSP` = 0 : **U6 broche 7 ≈ 5 V** ? Puis continuité U6 broche 10 ↔ pastille JP9 ; si oui : ponter JP9, relier IDC 17 au fil GRN.
- [ ] Une pointe sur JP7, l'autre sur chaque broche de U6 côté sorties (10 à 16) : laquelle bipe ? Aucune = piste coupée → fil de réparation U6 broche 12 → JP7.
- [ ] Hors tension : continuité U6 broche 12 ↔ IDC 15 (à travers JP7) ↔ bout du fil vert côté thermocontact ; résistance U6 broche 5 ↔ masse (quasi nulle = U6 ou Arduino abîmé).
- Contournement si l'Arduino 47 est mort : « Fan output pin » = 49 (voie compte-tours de U6, broche 7 → 10, pont JP9 → IDC 17), tant que le compte-tours n'est pas câblé.
- [ ] Mesurer sur la puce **U6 ULN2003** (schéma v0.4) : **broche 5** = entrée I5 (Arduino 47) → ≈ 5 V si Fan ON ; **broche 12** = sortie O5 (FAN) → ≈ 0-1 V si Fan ON ; broche 8 = masse, broche 9 = 12 V. Basculer `fanSP` 0 ↔ 90 et voir si la broche 5 change. Si broche 5 reste à 0 V : hors tension, résistance broche 5 ↔ masse (quasi nulle = ULN2003 ou Arduino abîmé).
- [ ] Fan ON : tension **Arduino 47** (≈ 5 V attendus = entrée du ULN2003) ; tension **IDC 15 ↔ masse**, fil GRN branché (≈ 0-1 V = sortie active ; ≈ 12 V = ULN2003 ou pont JP7 en cause) ; continuité **IDC 15 → fil GRN** au thermocontact.
- [ ] **Ventilateur** : `fanSP` = 0, Burn, contact mis ; dans TunerStudio, l'indicateur « Fan » est-il allumé ? Tension IDC 15 ↔ masse : ≈ 12 V = sortie inactive ; ≈ 0-1 V = active. Continuité des deux pastilles de JP7.
- [ ] **Lambda** : résistance IDC 21 ↔ A8 en ohms (≈ 470 Ω).

## Séance 2 — moteur tournant, carto 6, journal lancé (≈ 30 min)

| # | Action | Attendu |
|---|---|---|
| 13 | Tension **au démarreur** (au plus bas) | Le chiffre |
| 14 | Ralenti jusqu'au ventilateur : régime à 40, 60, 80 °C ; eau surveillée au thermomètre infrarouge | ≈ 800-950 tr/min chaud ; ventilateur vers 90 °C lus |
| 15 | **Sauts de température disparus ?** Sinon : tension aux bornes de la batterie et masse carte ↔ − batterie | Plus de sauts |
| 16 | **Sonde d'eau à chaud** : résistance + température au thermomètre infrarouge | 2ᵉ point |
| 17 | **Sonde d'air** démontée, sèche-cheveux + thermomètre : résistance | 2ᵉ point |
| 18 | **Lambda** : 2-3 min vers 2 500 tr/min, signal fil ↔ bloc moteur, puis sur A8 | Bascule 0,1 ↔ 0,9 V |
| 19 | **Calage** : Fixed Angle 10° → stroboscope (rallonge, cylindre 1) → angle lu → Fixed Angle Off | Écart en degrés |
| 20 | Tension vers 2 000 tr/min ; couper ; **envoyer journal et mesures** | 13,5-14,5 V |

## Ensuite — sans la voiture : carto 7

- Eau et air calibrées (points mesurés, « Calibrate Thermistor Tables »).
- MAP : préréglage du capteur retenu (« Denso 079800 » 0-173 kPa ou « MPX4250A » 10-260 kPa).
- Lambda : `egoType` Narrow Band si le signal bascule.
- Trigger Angle corrigé d'après le stroboscope ; courbe d'électrovanne ajustée à chaud.

## Plus tard

- Pression d'essence au manomètre (régulateur AEM, usine 40 psi = 276 kPa, jamais mesurée).
- Lambda large bande (Bosch LSU 4.9 + contrôleur) ; sonde Denso 065500-2730 gardée en secours.
- Réglage de la VE à partir des journaux (VE Analyze Live absent de MS Lite).
- Compte-tours du tableau de bord (JP9).
- Fréquence de l'électrovanne (160 Hz dans le tune, valeur Honda non trouvée).
- Temps d'ouverture réel des injecteurs (1,0 ms dans le tune, valeur Honda non trouvée).
- Étincelle à la mise sous tension : essai USB branché d'abord, puis contact.
- Compressions : confirmer l'unité (bar ?) et les conditions de mesure.

## Déjà fait

- Injecteurs 12 Ω ; électrovanne 11,3 Ω, clic en 12 V direct, raccordée à IDC 37 ; papillon calibré.
- Cartos 4 à 6 : dwell 1,8 ms, ralenti PWM qui tient, axes des tables jusqu'à 100 %.
- Incident du 25/11 (boîtier à fusibles sans masse, bruit de la carte) : tout est revenu sans intervention ; les étapes 1 à 5 servent aussi de contrôle.

## Format pour renvoyer les mesures

```
1 ok / 2 12,5 V / 3 4,98 V / 4 ok / 5 0,2 Ω / 6 bloc moteur / 7 12 V après contact / 8 tourne / 9 JP7 non, JP9 non / 10 2,9 V / 11 chauffage = fils blancs, 12 V ok / 12 eau 2,4 kΩ à 18 °C, air 2,3 kΩ à 18 °C
```
