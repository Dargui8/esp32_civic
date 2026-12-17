# ECU autonome · Honda D16Y3

Optimiser le calculateur pour un montage précis de la Civic EJ9. Une autre personne doit pouvoir reconstruire le banc, charger la même version du logiciel et retrouver les mesures dans les tolérances prévues.

**Première séance** — Identifier le TPS, documenter son connecteur et réaliser la [simulation KiCad](01-tps.md). Le modèle idéal permet de commencer avant la réception des autres capteurs.

[![Plan de validation du montage D16Y3, de la mesure des capteurs aux essais moteur puis à l’étude du J32A3.](plan.svg)](plan.svg)

## Montage de référence à établir

Ces références sont des pistes à vérifier sur les pièces. Une référence seule ne valide ni le brochage ni la calibration.

| Fonction envisagée | Référence à vérifier | Donnée à obtenir avant de figer le schéma |
|---|---|---|
| Position du papillon | Corps Honda 16400-P1G-E01 identifié visuellement | Identifier le TPS lui-même, ses bornes et sa plage réelle de butée à butée |
| Température | 0 280 130 026 | Affectation de chaque exemplaire, courbe résistance/température et dispersion entre sondes |
| Pression d’admission | 0 261 230 333 | Grandeur mesurée, plage, alimentation, loi de sortie et éventuelle deuxième fonction |
| Pression d’huile envisagée | 0 261 544 01F | Confirmer le fluide compatible, la plage et le type de pression avant de retenir cette affectation |
| Lambda | 0 258 017 025 | Référence du contrôleur compatible, interface vers l’ECU et indication de mesure valide |
| Position moteur | Montage de distribution à relever | Repère physique du PMH, cible, fronts de référence, niveaux et phase sur 720° |

## Fiche à remplir pour chaque essai

Copier ce tableau dans le dossier du montage. Joindre le schéma, les données brutes et les captures. Conserver le même stimulus et modifier un seul paramètre à la fois.

| Élément | À renseigner |
|---|---|
| Identification | Date, essai, référence gravée, exemplaire, révision du PCB, commit du logiciel et calibration |
| Montage | Photo, connecteur vu côté broches, affectations, faisceau, points de masse, alimentation réellement mesurée |
| Conditions | Instrument de référence et précision, température, stimulus, fréquence d’échantillonnage, filtre |
| Critère fixé avant essai | Plage, erreur maximale, bruit et retard acceptables, comportement attendu en défaut |
| Résultats | Valeur de référence, signal brut, mesure convertie, écart, répétition après remise sous tension puis remontage |
| Décision | Conforme ou à reprendre, lien vers les fichiers, modification à tester ensuite |

**Exemple TPS** — Comparer la tension au multimètre à la valeur reconstruite par l’ADC aux deux butées et à trois positions intermédiaires. Refaire le trajet en sens inverse. Mesurer ensuite le bruit à position fixe et le retard sur un échelon. Comparer les filtres à partir du même signal enregistré.

## Suivi du projet

Les colonnes A et B du dessin peuvent avancer en parallèle. Terminer les deux avant l’étape 04. Pour chaque ligne validée, cocher la case en modifiant ce fichier et ajouter le lien vers la mesure, la capture ou le journal correspondant.

- [ ] **01 · Montage et TPS** — Compléter la fiche du TPS. Archiver les cinq points de tension et la réponse à un échelon de la [fiche KiCad](01-tps.md).
- [ ] **02A · Acquisition sur table** — Sur alimentation de laboratoire limitée en courant, vérifier la plage de l’ADC et les protections. Comparer les relevés ESP32 au multimètre sur cinq points. Documenter l’écart maximal et la tolérance retenue.
- [ ] **02B · Simulateur moteur** — Identifier les capteurs de position retenus et le motif des roues cibles. Documenter les fronts, niveaux et rapports de phase. Reproduire sur banc les signaux de position au démarrage, au ralenti et en accélération. Conserver une capture de référence.
- [ ] **03A · Alimentation et capteurs** — Vérifier sur banc le comportement à la mise sous tension, en sous-tension et au redémarrage. Étalonner MAP, CLT et IAT. Vérifier la détection d’une entrée débranchée. Vérifier les masses et les tensions au multimètre sous charge.
- [ ] **03B · Synchronisation** — Comparer régime et phase calculés à ceux du simulateur. Supprimer un front puis le signal complet. Vérifier que les commandes simulées s’arrêtent et restent inhibées jusqu’au retour d’une synchronisation valide.
- [ ] **04 · Calcul moteur en simulation** — Construire des cas de test sur 720° avec régime, phase et charge connus. Calculer à la main les instants et durées attendus à partir de consignes fictives, puis comparer au journal du firmware. Vérifier l’ordre des événements, le passage de 720° à 0° et l’absence de commande sans synchronisation.
- [ ] **05 · Sorties sur banc** — Si le [MC33810](https://www.nxp.com/docs/en/data-sheet/MC33810.pdf) est retenu, tester son SPI avec OUTEN maintenu haut, puis les impulsions sur charges fictives. Vérifier séparément l’interface des bobines retenues pour le D16Y3 avant de choisir l’étage d’allumage. Capturer les coupures lors d’un blocage logiciel, d’une perte de synchronisation et d’une remise sous tension. Vérifier la coupure matérielle indépendante.
- [ ] **06 · Intégration et essais moteur** — Rejouer les scénarios avec le calculateur complet sur simulateur et charges fictives. Comparer les sorties à l’oscilloscope aux prévisions de l’étape 04. Documenter les anomalies, les critères d’arrêt et la coupure d’urgence. Valider ces protections avant tout essai sur banc moteur.

## Évolution vers le J32A3

Le J32A3 reste la deuxième cible. Établir sa propre nomenclature, son faisceau et ses enregistrements de référence. Réutiliser les circuits dont les mesures prouvent la compatibilité. Décider ensuite si le V6 demande une extension ou une nouvelle révision du PCB. La première carte D16Y3 ne requiert ni deuxième MC33810 ni sorties supplémentaires réservées au V6.
