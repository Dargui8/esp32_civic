# ECU · Honda Civic EJ9 / D16Y3

Développer un calculateur par étapes en gardant la possibilité de revenir au montage précédent. Le premier résultat attendu est une courbe de tension vérifiable sur ordinateur.

**Commencer ici → [01 · Simuler le capteur de papillon dans KiCad](01-tps.md)**

[![Plan du projet ECU. Après le TPS, avancer en parallèle sur les capteurs et la synchronisation, puis comparer, tester et transférer les fonctions.](plan.svg)](plan.svg)

## Suivi du projet

Les colonnes A et B du dessin peuvent avancer en parallèle. Terminer les deux avant l’étape 04. Pour chaque ligne validée, cocher la case en modifiant ce fichier et ajouter le lien vers la mesure, la capture ou le journal correspondant.

- [ ] **01 · Entrée TPS** — Archiver les cinq points de tension et la réponse à un échelon de la [fiche KiCad](01-tps.md).
- [ ] **02A · Acquisition sur table** — Sur alimentation de laboratoire limitée en courant, vérifier la plage de l’ADC et les protections. Comparer les relevés ESP32 au multimètre sur cinq points. Documenter l’écart maximal et la tolérance retenue.
- [ ] **02B · Simulateur moteur** — Identifier le montage Honed HDP40 effectivement installé. Documenter les fronts, niveaux et rapports de phase. Reproduire sur banc les signaux de position au démarrage, au ralenti et en accélération. Conserver une capture de référence.
- [ ] **03A · Alimentation et capteurs** — Vérifier sur banc le comportement à la mise sous tension, en sous-tension et au redémarrage. Étalonner MAP, CLT et IAT. Vérifier la détection d’une entrée débranchée. Avant tout essai véhicule, résoudre les écarts de masse et de tension décrits dans le [diagnostic Speeduino](../A-FAIRE.md).
- [ ] **03B · Synchronisation** — Comparer régime et phase calculés à ceux du simulateur. Supprimer un front puis le signal complet. Vérifier que les commandes simulées s’arrêtent et restent inhibées jusqu’au retour d’une synchronisation valide.
- [ ] **04 · Observation seule** — Une fois le véhicule apte aux essais, enregistrer les mêmes événements sur les deux calculateurs. Vérifier que les entrées de mesure ne perturbent pas le Speeduino. Comparer régime, phase, TPS, MAP et durée d’injection. Expliquer les écarts avant de poursuivre. Laisser les sorties du prototype physiquement déconnectées du faisceau.
- [ ] **05 · Sorties sur banc** — Tester le SPI du MC33810 avec OUTEN maintenu haut, puis les impulsions sur charges fictives. Vérifier séparément l’interface des bobines NGK U5014 avant de choisir l’étage d’allumage. Capturer les coupures lors d’un blocage logiciel, d’une perte de synchronisation et d’une remise sous tension. Vérifier la coupure matérielle indépendante.
- [ ] **06 · Transfert progressif** — Commencer par un auxiliaire non critique. Pour chaque fonction, documenter son essai, son critère d’arrêt et la procédure de retour arrière. Avant injection ou allumage, faire valider les protections et le comportement sur banc moteur. Un seul calculateur commande chaque actionneur à la fois.

## Repères du montage

Le dépôt indique un Speeduino v0.4, firmware 202402, des injecteurs mesurés à 12 Ω et un capteur MAP MPX4250AP sur la carte. Confirmer le montage avant de figer les connecteurs. Les valeurs du Speeduino servent de comparaison et doivent être recoupées avec un instrument indépendant en cas de doute.

| Besoin | Document |
|---|---|
| Vérifier le matériel installé | [Fiches techniques](../fiches-techniques/README.md) |
| Retrouver les essais et cartographies | [Historique moteur](../cartographies/README.md) |
| Distinguer les achats envisagés du matériel monté | [Liste de souhaits](../LISTE-DE-SOUHAITS.md) |
| Étudier la future commande des injecteurs | [Fiche NXP MC33810](https://www.nxp.com/docs/en/data-sheet/MC33810.pdf) |

Le PDM, le contrôleur lambda maison et le choix définitif du microcontrôleur peuvent attendre. Pour reprendre après une pause, ouvrir la première étape non cochée et relire le dernier résultat archivé.
