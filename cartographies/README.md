# Cartographies Speeduino du D16Y3

| Fichier | Rôle |
|---|---|
| `2026-11-02-tune-actuel.msq` | Le tune actuel (`CurrentTune.msq` du 2 novembre 2026), copié tel quel. **Retour arrière** : recharger ce fichier. |
| `2026-11-03-test-demarrage.msq` | Carto de test du 3 novembre 2026 : démarrage, ralenti et calage, **au garage**. Ne pas rouler avec. |
| `2026-11-04-test-2-moins-riche.msq` | Carto de test 2 du 4 novembre 2026 : la même, **VE × 0,85 sauf la colonne 500 tr/min** (le lancement ne change pas). Motif : essence dans l'échappement après l'essai de 16 h 02, sans lambda pour mesurer. Au ralenti après l'enrichissement de démarrage : 8,5 ms au lieu de 9,7. Ne pas rouler avec. |
| `2026-11-04-test-3-avance-table.msq` | Carto de test 3 du 4 novembre 2026 : la carto 2 avec **Fixed Angle sur Off** (avance de la table : environ 17° au ralenti, au lieu de 10° fixes) et **seuil de lancement (`crankRPM`) à 300 tr/min** au lieu de 400. Motif : journal de 19 h 29. Ne pas rouler avec. |
| `2026-11-05-test-4-tout-en-un.msq` | Carto de test 4 du 5 novembre 2026 : la carto 3 avec **dwell réduit**, **ralenti en PWM Open loop** et **axes des tables jusqu'à 100 % de papillon**. Détail ci-dessous (« Carto 4 »). À charger seulement après la vérification au multimètre de l'électrovanne (`HISTORIQUE-DIAGNOSTIC.md` § 1). Ne pas rouler avec. |
| `2026-11-15-test-5-ralenti-chaud.msq` | Carto de test 5 du 15 novembre 2026 : la carto 4 avec la **courbe de l'électrovanne abaissée** et le **creux d'avance lissé**. Détail ci-dessous (« Carto 5 »). Ne pas rouler avec. |
| `2026-11-15-test-6-ralenti-chaud-plus.msq` | Carto de test 6 du 15 novembre 2026 : la carto 5 avec la courbe de l'électrovanne **remontée de 3 points à partir de 53 °C** (53 / 66 / 79 / 94 / 107 / 117 °C : 43 / 42 / 39 / 38 / 36 / 36 %). Motif : ralenti chaud trop bas avec la carto 5 (journal du 15/11, 19 h 24). Ne pas rouler avec. |

## Ce que change la carto de test

| Réglage | Avant | Test | Pourquoi | Source |
|---|---|---|---|---|
| Injector Staging (`alternate`) | Simultaneous | **Alternating** | En séquentiel : 2 squirts + Alternating | Wiki *Engine Constants* ; aide du réglage dans `speeduino.ini` 202402 (« it will still affect the req_fuel value ») |
| Required Fuel (`reqFuel`) | 5,6 ms | **11,1 ms** | En séquentiel, le firmware injecte reqFuel × VE une fois par cycle ; 5,6 ms ne fait que la moitié du besoin | `init.cpp` 202402, l. 438-441 et 611 ; calcul ci-dessous |
| Injector Open Time (`injOpen`) | 5,0 ms | **1,0 ms** | 5,0 ms est hors de la plage habituelle (0,9-1,5 ms) ; valeur Honda non trouvée | Wiki *Injector Characteristics* |
| Table VE | 34-91 | **53-82** | Recalculée pour injecter **la même chose qu'avant une fois chaud** : VE' = (5,6 × VE + 400) ÷ 11,1 | calcul ci-dessous |
| Fixed Angle | Off | **On, 10°** | Calage au stroboscope ; au lancement, c'est toujours Cranking Advance (5°) | Wiki *Spark Settings* |
| Lambda (`egoType`) | Narrow Band | **Disabled** | La lambda reste figée à 25,5 dans le journal : pas de correction sur une fausse valeur | journal du 3/11, 15 h 28 |
| Limiteurs | 6 000 / 7 000 tr/min | **3 500 / 4 000** | Sécurité pendant les essais (choix, pas une règle) | — |

Rien d'autre ne change (vérifié par comparaison des deux fichiers).

### Calcul du Required Fuel

- Hypothèses : 1 590 cm³ (75 × 90 mm, à confirmer dans le manuel Honda), 4 cylindres, 240 cc/min (donnée du projet), essence 14,7:1, air à 100 kPa et 21 °C.
- Air par cylindre : 397,5 cm³ × 1,184 g/L = 0,471 g ; essence : 0,471 ÷ 14,7 = 0,032 g.
- Injecteur : 240 cc/min = 22,9 lb/h = 2,88 g/s ; temps : 0,032 ÷ 2,88 = **11,1 ms**.
- Le calculateur de TunerStudio, réglé sur Alternating, doit donner à peu près la même valeur : **la sienne prime**.

### Effet sur l'injection (formule du firmware, contrôlée sur le journal du 3/11)

Formule : PW = reqFuel × VE × corrections + temps d'ouverture × correction batterie. Elle redonne les 8,59 ms et 10,88 ms du journal.

| Moment | Avant | Test |
|---|---|---|
| Moteur chaud, 14 V | 7,2 ms | 7,2 ms (écart maximal 0,05 ms sur toute la table) |
| Mise en température à 13 °C (corrections 161 %) | 8,6 ms | 11,0 ms |
| Lancement à 10,6 V (corrections plafonnées à 255 %) | 10,9 ms | 16,9 ms |

Une fois chaud, rien ne change. Au lancement et pendant la mise en température, le moteur reçoit plus d'essence : c'est le test.

## Protocole d'essai

**Avant** : batterie chargée (12,3 V moteur arrêté, 7,9-10,6 V au démarreur dans le journal).

1. **Charger** `2026-11-03-test-demarrage.msq` dans TunerStudio et l'envoyer au calculateur (Burn).
2. **Couper complètement le calculateur**, câble USB débranché, 10 s, puis le rallumer. Le firmware ne lit reqFuel qu'au démarrage du calculateur ([init.cpp l. 375](https://github.com/speeduino/speeduino/blob/202402/speeduino/init.cpp#L375)), alors que le temps d'ouverture s'applique tout de suite ([corrections.cpp l. 102](https://github.com/speeduino/speeduino/blob/202402/speeduino/corrections.cpp#L102)). **Contrôle** : au lancement, PW ≈ 17 ms. PW ≈ 9 ms = le calculateur n'a pas redémarré (cas du journal du 4/11, 13 h 31). Le rallumage déclenche aussi l'amorçage automatique (`primePulse`, environ 23 ms par injecteur à 12 °C) : il n'a lieu qu'à la mise sous tension du calculateur.
   - **Le Speeduino reste alimenté par l'USB du PC contact coupé** (indiqué par le propriétaire le 4/11). Tant que l'USB est branché, remettre le contact ne redémarre pas le calculateur : ni nouveau reqFuel, ni amorçage.
   - **Pompe** : pendant les essais, elle est alimentée à la main, en direct (indiqué par le propriétaire le 4/11). Elle doit tourner **avant** le contact : l'amorçage part 0,5 s après la mise sous tension (`primingDelay`), il lui faut la pression.
   - **Ordre à suivre à chaque essai** : USB débranché, contact coupé, 10 s → **pompe alimentée** → **contact mis** (le calculateur démarre sur le 12 V et amorce avec la pompe alimentée) → **USB rebranché**, TunerStudio connecté. Rebrancher l'USB avant le contact ferait l'amorçage sans 12 V, donc probablement sans essence (si la pompe et les injecteurs sont alimentés par le contact : montage habituel, à vérifier).
3. **Lancer l'enregistrement du journal** dès que TunerStudio est connecté.
4. **Démarrer sans toucher la pédale.** Pédale à fond = aucune injection (`tpsflood = 100 %`).
5. **Au ralenti, régler le calage au stroboscope** sur le cylindre 1 : le calculateur impose 10°. Noter l'écart lu. Moins de 20° : on corrige Trigger Angle ; plus de 20° : autre problème (wiki *Honda D17*, même méthode).
6. **Remettre Fixed Angle sur Off** (Spark Settings), Burn, puis 2 minutes de ralenti et quelques montées douces en régime.
7. **Envoyer le journal** (`.mlg`).

| Ce qui se passe | Ce que ça veut dire |
|---|---|
| Démarre et tient le ralenti | Le manque d'essence au lancement était la cause |
| Démarre, puis cale | Noter la seconde ; on regarde le journal ensemble |
| Ne démarre pas, odeur d'essence, bougies mouillées | Trop riche : on redescend la VE |
| Ne démarre pas, bougies sèches | Manque d'essence ou d'étincelle : à chercher ailleurs |

## Carto 5 (15 novembre 2026) : ce qui change par rapport à la carto 4

| Réglage | Carto 4 | Carto 5 | Pourquoi | Source |
|---|---|---|---|---|
| Courbe « Idle - PWM Duty Cycle » (`iacOLPWMVal`), −26 / 2 / 22 / 39 / 53 / 66 / 79 / 94 / 107 / 117 °C | 65 / 59 / 51 / 48 / 45 / 44 / 41 / 40 / 38 / 38 % | **65 / 55 / 46 / 43 / 40 / 39 / 36 / 35 / 33 / 33 %** | Ralenti trop haut le 15/11 : 1 450-1 530 tr/min à froid, 1 210-1 300 à 35-39 °C. −4 points à 2 °C, −5 points à partir de 22 °C : premier pas, valeur de départ et non règle | journal du 15/11, 18 h 11 |
| Avance, colonnes 500 / 1 000 / 1 500 tr/min, lignes 5 / 6,5 / 7,5 % de papillon | 14 / 14 / 14° | **17 / 18 / 20°, 16 / 18 / 20°, 16 / 19 / 21°** | Creux à 14° à chaque ouverture des gaz (journal du 15/11) ; valeurs interpolées entre la ligne 4 % et la ligne 10 % | journal du 15/11, 18 h 11 |

- Rien d'autre ne change (comparaison des deux fichiers). Généré par script depuis la carto 4, même encodage et mêmes fins de ligne.

### Protocole propre à la carto 5

1. Charger, Burn, couper complètement le calculateur (USB débranché, 10 s), ordre de démarrage habituel, journal lancé.
2. **Laisser tourner pédale relâchée jusqu'au déclenchement du ventilateur** (thermostat ouvert), en surveillant la température d'eau.
3. **Si le ralenti descend sous ~700 tr/min ou cale** : remonter de 2-3 points la case de la courbe à la température du moment, Burn.
4. **Si le ralenti chaud reste au-dessus de ~950 tr/min** : baisser encore de 2-3 points la case à la température du moment.
5. Quelques coups de gaz comme le 15/11 (moins de 25 % de papillon).
6. Envoyer le journal.

## Carto 4 (5 novembre 2026) : ce qui change par rapport à la carto 3

| Réglage | Carto 3 | Carto 4 | Pourquoi | Source |
|---|---|---|---|---|
| Dwell en marche (`dwellrun`) | 2,5 ms | **1,8 ms** | 2,5 ms = saturation des bobines de la famille R8 (≈16 A) ; ≈1,6 ms à 14 V suffisent (≈8 A). La correction du tune est à 100 % jusqu'à 14,8 V : 1,8 ms garde une marge | [HP Academy](https://www.hpacademy.com/forum/general-tuning-discussion/show/audi-r8-ignition-coil-dwell-settings) (forum) ; [wiki *Dwell*](https://github.com/speeduino/wiki.js/blob/master/configuration/Dwell.md) |
| Dwell au démarreur (`dwellcrank`) | 4,5 ms | **2,5 ms** | 4,5 ms dépasse la saturation ; au démarreur la tension est plus basse, le courant monte moins vite (hypothèse, à confirmer à la pince) | mêmes sources |
| Ralenti (`iacAlgorithm`) | None | **PWM Open loop** | Pédale relâchée, le moteur cale une fois chaud faute d'air (journal du 4/11, 19 h 54). Courbes déjà présentes : 160 Hz, sens Normal | [wiki *Idle*](https://github.com/speeduino/wiki.js/blob/master/configuration/Idle.md) |
| Axe de la table VE (`fuelLoadBins`) | 0 → 25 % | **0, 1, 2, 3, 4, 5, 7, 10, 13, 17, 21, 25, 35, 50, 70, 100 %** | Au-delà de 25 %, le calculateur prenait déjà la ligne de 25 % : les lignes 35-100 % la recopient (même comportement), mais deviennent réglables | — |
| Axe de la table d'avance (`mapBins1`) | 2,5 → 25 % | **0, 2,5, 4, 5, 6,5, 7,5, 10, 12,5, 15, 18,5, 22, 25, 35, 50, 70, 100 %** | Idem ; lignes 35, 50, 70 et 100 % = ligne de 25 % **moins 2, 4, 5 et 6°** | choix de prudence, pas une règle : pas de mesure de cliquetis |

- Les valeurs sous 25 % sont **recalculées par interpolation** de l'ancienne table, comme le fait le calculateur entre deux cases : écart d'au plus 1 à 2 points sur les cases supprimées (11,5 %, 16,5 %, 19 %…).
- Rien d'autre ne change (comparaison des deux fichiers : dwell, ralenti, deux tables et leurs axes).
- Généré par script depuis la carto 3 ; encodage ISO-8859-1 et fins de ligne identiques aux cartos précédentes.

### Protocole propre à la carto 4

1. **Avant de la charger** : multimètre sur l'électrovanne (IDC 37 et 12 V contact mis, `HISTORIQUE-DIAGNOSTIC.md` § 1). Si IDC 37 va ailleurs, ne pas charger : le PWM piloterait autre chose.
2. Même ordre de démarrage que d'habitude (USB débranché, pompe, contact, USB).
3. **Ralenti chaud, pédale relâchée** : le régime doit monter par rapport à la carto 3. S'il baisse, passer le sens de la vanne (`iacPWMdir`, Idle Control) de Normal à **Reverse**.
4. Ajuster la courbe « Idle - PWM Duty Cycle » à la température du moment pour viser ~800-900 tr/min chaud (valeur de départ, à affiner).
5. **Calage au stroboscope** avec une rallonge de bougie (voir `HISTORIQUE-DIAGNOSTIC.md`), Fixed Angle à 10° le temps de la lecture, puis Off.
6. Ne pas ouvrir en grand au-delà de 25 % de papillon sans lambda : les lignes hautes ne sont pas réglées.

## Résultats des essais

| Journal | Résultat |
|---|---|
| 4/11, 13 h 31 | Pas de démarrage. Calculateur non redémarré : 9,2 ms au lancement au lieu de 17 (ancien reqFuel). Essai non valable. |
| 4/11, 13 h 40 | Pas de démarrage. Commande correcte (16,9 ms × 4, étincelle 5°, synchro complète). **Réservoir vide** (indiqué par le propriétaire). Bougies mouillées et noires. |
| 4/11, 16 h 02 | **Démarre seul, sans mode test** (indiqué par le propriétaire), après environ 6 s de lancement. **Ralenti 82 s** à 700-870 tr/min, calage fixe 10°, eau de 13 à 25 °C, injection de 11,0 à 9,2 ms à mesure que l'enrichissement de mise en température baisse. Montées jusqu'à environ 3 000 tr/min. 3 pertes de synchro au moment où il prend (7,7 à 8,8 s), aucune ensuite. Contact coupé à 91 s (tension batterie à 0), pas un calage. |
| 4/11, 19 h 17 | **Carto 2** (VE 48 au ralenti dans le journal, contre 56-57 avec la carto du 3/11). Démarre après environ 2 s de lancement. **Ralenti libre stable pendant 44 s** (9,7 à 53,5 s) à 690-800 tr/min, injection de 9,5 à 8,2 ms à mesure que l'enrichissement baisse : 15 % de moins ne le déstabilise pas. Puis **3 calages** (59, 95 et 111 s) en essayant une marche arrière (indiqué par le propriétaire) : à chaque fois pédale relâchée, régime qui descend sous 500 tr/min en quelques secondes, allumage et injection normaux jusqu'au bout, aucune perte de synchro avant. Redémarre en 0,5 à 1 s. Attendu avec ce tune : pas de pilotage du ralenti (`iacAlgorithm = None`) et dosage au papillon seul (Alpha-N, MAP figé), donc rien ne compense la charge à pied levé. |
| 4/11, 19 h 29 | Carto 2. Démarre en 1,3 s. **Ralenti qui baisse tout seul**, pédale relâchée et sans charge annoncée : 650 tr/min à 10 s, 600 à 50 s, 500 à 85-113 s, pendant que l'eau passe de 21 à 31 °C. **Sous 400 tr/min, le calculateur se croit en lancement** (`crankRPM = 400`) : enrichissement de lancement (injection 14,5 ms au lieu de 8,6, soit +70 %), avance de lancement 5°, et nouvel enrichissement après démarrage à chaque remontée. Cela dure de 114 à 152 s, puis calage à 155 s en remettant du régime. Odeur forte et légère fumée blanche (indiqué par le propriétaire). Sans lambda, impossible de dire si le ralenti baisse par excès ou par manque d'essence. |
| 4/11, 19 h 54 | **Carto 3** : avance 17° pédale relâchée et 17-18° avec un peu de pédale, lue dans le journal. Le seuil de 300 tr/min est actif : à 374 tr/min, le calculateur reste en marche normale (à 19 h 29, il basculait en lancement sous 400). Démarre en 1 s.<br>**Pédale relâchée** : 515-670 tr/min à 25-26 °C, pas de différence nette avec 10° à la même température (19 h 29). Puis 410-510 tr/min à 34-37 °C.<br>**À 37-38 °C, pédale relâchée** : calage en 1 s (124 s), et 4 redémarrages qui retombent en moins de 1 s.<br>**Avec 2-4 % de pédale** : tient 930-1 300 tr/min sans à-coup, injection 7,2-7,8 ms.<br>Lecture : une fois chaud, l'air manque papillon fermé (hypothèse de la vanne à eau qui se ferme, l'électrovanne n'étant pas pilotée). |
| 15/11, 18 h 11 | **Carto 4** (dwell 1,8 ms lu dans le journal, ralenti PWM actif, vanne raccordée à IDC 37). Démarre en ≈1,5 s de lancement (batterie 12,0 V contact mis, **7,9 V au plus bas** au démarreur). **Ralenti pédale relâchée tenu pendant 172 s, sans calage**, de 15 à 39 °C d'eau : 1 450-1 530 tr/min à froid, 1 210-1 300 tr/min vers 35-39 °C (le 4/11, la carto 3 calait à 37 °C). PWM de la vanne 66 % au départ → 48 % à 39 °C, comme la courbe. Charge : **13,8-14,0 V moteur tournant** (l'alternateur charge). 5 coups de gaz jusqu'à 30 % de papillon et 3 400 tr/min : montée franche, enrichissement à l'accélération actif (114-116 %), retour au ralenti sans calage. À l'ouverture, l'avance tombe brièvement à 14° (cases 5-7,5 % de la table). Fin à 194 s : tension qui décroît de 14 à 0 V = **contact coupé**, pas un calage (1 perte de synchro à ce moment). Inchangés : MAP 26 kPa, air 15 °C, lambda désactivée. Eau maximale 39 °C : **pas encore à température de fonctionnement**. |
| 15/11, 19 h 24 | **Carto 5**, 15 min. Eau de 21 à ≈78-82 °C (thermostat atteint). **Sortie ventilateur du Speeduino active par moments de 834 à 868 s** (eau lue 90 °C, `fanSP` = 90 °C), mais ventilateur arrêté (propriétaire). Ralenti pédale relâchée : 860-970 tr/min vers 39-43 °C (1 250 avec la carto 4) ; **trop bas une fois chaud : 656 tr/min en moyenne entre 50 et 80 °C, creux à 371**, PWM 37-40 %. Environ 75 tr/min par point de PWM vers 40 °C (calcul entre cartos 4 et 5). **2 calages contact mis** : à 173 s (861 tr/min stables puis 0 en 0,4 s, sans baisse progressive) et à 871 s (retour au ralenti après coups de gaz : 2 700 → 418 → 0 en 2,5 s). **Température d'eau qui saute de 6 à 9 °C en 1 s, en même temps que la tension baisse** (13,6 → 12,8 V), puis revient : physiquement impossible pour l'eau, donc un défaut électrique (masse ou alimentation commune, hypothèse). L'électrovanne suit ces sauts (39 → 37 %). Coups de gaz jusqu'à 56 % et 3 800 tr/min sans à-coup. MAP 25-26 kPa, air 15 °C : inchangés. |
| 26/11, 16 h 54 | **Nouvel Arduino**, tune rechargé. Propriétaire : « injecteurs qui semblent allumés en permanence » et bruit particulier dans l'admission. Journal (308 s) : **commande d'injection normale** (8-15 ms, 3-16 % de rapport cyclique, cohérent avec le régime) : le calculateur ne commande pas d'injection permanente. Ralenti très bas (420-650 tr/min), **6 calages**. **Tension batterie lue de 1,8 à 19,9 V moteur tournant** (5,1-14 V à l'arrêt) : physiquement impossible, donc **masse de la carte qui « flotte » sous charge** (hypothèse forte ; 0,4 Ω mesurés le 25/11 entre masse carte et − batterie). **MAP figé à 60 kPa** : le tune rechargé a remis la calibration Denso 0-174 sur le capteur intégré (1,8 V × 174 / 5 ≈ 63) et il ne bouge pas au ralenti. **Air figé à 15 °C**. Eau 23 → 44 °C (calibrée). `fanSP` resté à 0. |

## Ce qui restera à changer (relevé dans le tune et les journaux)

- **Capteur MAP** : figé à 25 kPa. Inutilisé par le tune (Alpha-N), à regarder ensuite.
- **Lambda** : figée à 25,5. Sans elle, impossible de régler la VE.
- **Axe des tables** : VE et avance s'arrêtent à 25 % de papillon. Au-delà, c'est la dernière ligne qui sert.
- **Vanne de ralenti** : `iacAlgorithm = None`, le Speeduino ne la pilote pas.
  - Sur le papillon : une **vanne chauffée par l'eau du moteur**, qui fonctionne seule, et une **électrovanne de ralenti non raccordée** (indiqué par le propriétaire le 4/11).
  - Une vanne de ce type, à cire ou à bilame, donne de l'air moteur froid et se ferme en chauffant ; Speeduino fonctionne avec ([wiki *Idle*](https://wiki.speeduino.com/en/configuration/Idle), § *Stand-Alone (Non-Electronic)*).
  - Hypothèse : c'est elle qui fait baisser le ralenti à 19 h 29 (650 → 500 tr/min pendant que l'eau passe de 21 à 31 °C). Ni l'essence ni l'avance ne remplacent l'air qui manque.
  - L'électrovanne s'ouvre selon le pourcentage de temps où elle est alimentée (PWM). Réglage : *Idle control* en PWM, puis la courbe « Idle - PWM Duty Cycle » (pourcentage selon la température d'eau) et « PWM Cranking Duty Cycle » (wiki *Idle*, § *PWM Settings*).
  - Une vanne à 2 fils utilise une sortie, une vanne à 3 fils en utilise deux (wiki *Idle*, § *2 wire vs 3 wire valves*). Sur la carte v0.4 : Idle 1 = IDC 37 (broche Arduino 5), Idle 2 = IDC 36 (broche 6) ([wiki v0.4](https://wiki.speeduino.com/en/boards/v0.4) ; `init.cpp` 202402, `pinIdle1` et `pinIdle2`).
  - **Électrovanne à 2 fils** (propriétaire, 4/11) : une seule sortie, Idle 1. Peut-être déjà reliée au calculateur : le propriétaire n'en est pas sûr.
  - Même reliée, elle n'a jamais été pilotée : toutes les cartos ont `iacAlgorithm = None`.
  - **Avant d'activer le PWM, vérifier au multimètre** où va chaque fil (IDC 37 ? 12 V après contact ?). Si IDC 37 sert à autre chose dans le faisceau, le PWM piloterait cette autre chose.
  - Déjà dans les cartos, jamais utilisé : courbe PWM 65 % à −26 °C, 51 % à 22 °C, 48 % à 39 °C ; au lancement 63 % à 37 °C ; fréquence 160 Hz.
  - Restent à trouver : le fil qui va au 12 V et la fréquence qui convient à la vanne Honda.
  - Certaines vannes restent entrouvertes débranchées ou à 0 % : à tester (wiki *Idle*, § *PWM*).
- **Temps d'ouverture réel** des injecteurs Honda : à trouver (voir `fiches-techniques/README.md`).
- **Une étincelle à la mise sous tension** (impression du propriétaire, 4/11). Le firmware coupe toutes les bobines dès qu'il démarre, pour éviter justement ces étincelles parasites ([init.cpp l. 316](https://github.com/speeduino/speeduino/blob/202402/speeduino/init.cpp#L316)). Avant cela, au reset, les broches de l'ATmega2560 sont en haute impédance (fiche technique, *I/O-Ports*). Hypothèse : la bobine voit cette entrée flottante pendant l'amorçage de la carte. Essai pour trancher : USB branché d'abord (calculateur déjà démarré), puis contact. Étincelle quand même = côté bobines ; plus d'étincelle = démarrage du calculateur.

## Sources

- Wiki Speeduino : [Engine Constants](https://wiki.speeduino.com/en/configuration/Engine_Constants), [Injector Characteristics](https://wiki.speeduino.com/en/configuration/Injector_Characteristics), [Spark Settings](https://wiki.speeduino.com/en/configuration/Spark_Settings), [Honda D17](https://wiki.speeduino.com/en/decoders/Honda_D17)
- Firmware 202402 : [init.cpp](https://github.com/speeduino/speeduino/blob/202402/speeduino/init.cpp), [speeduino.ini](https://github.com/speeduino/speeduino/blob/202402/reference/speeduino.ini)
- Journal du 3 novembre 2026, 15 h 28 (`2026-11-03_15.27.59.mlg`)
