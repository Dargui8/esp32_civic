# ECU · Honda D16Y3 puis J32A3

Concevoir un calculateur autonome pour le D16Y3 de la Civic EJ9, extensible au V6 J32A3. La compatibilité avec le J32A3 reste à valider. Valider ses mesures avec des instruments indépendants et son logiciel avec des signaux simulés dont on connaît les résultats attendus. Le premier résultat attendu est une courbe de tension vérifiable sur ordinateur.

**Commencer ici → [01 · Simuler le capteur de papillon dans KiCad](01-tps.md)**

[![Plan du projet ECU. Après le TPS, avancer en parallèle sur les capteurs et la synchronisation, puis valider les calculs, les sorties et le système complet.](plan.svg)](plan.svg)

## Deux moteurs, un logiciel commun

| Profil | Étape | Injection séquentielle envisagée | Allumage individuel envisagé |
|---|---|---|---|
| D16Y3 | Premier prototype | 4 voies | 4 commandes |
| J32A3 | Extension future | 6 voies | 6 commandes |

**Avant de choisir le microcontrôleur et de router la carte**, réserver les ressources pour six injecteurs et six commandes d’allumage. Vérifier les broches, les temporisateurs, les interfaces de diagnostic, les connecteurs et la dissipation. Les voies supplémentaires peuvent rester non équipées sur le premier prototype.

Le [MC33810 de NXP](https://www.nxp.com/products/MC33810) offre quatre sorties d’injection et quatre prédrivers. Pour le V6, comparer deux circuits avec sélections SPI distinctes à une extension dédiée aux deux cylindres supplémentaires. Le choix dépend notamment de l’interface des bobines.

- [ ] **Logiciel** — Définir pour chaque moteur le nombre de cylindres, l’ordre d’allumage, les repères vilebrequin et arbres à cames, les affectations des sorties et les calibrations. Inhiber les sorties si le profil est invalide.
- [ ] **Essai commun** — Simuler un cycle de 720° avec une injection et un allumage par cylindre. Vérifier 4 puis 6 événements de chaque type, leurs angles et l’absence d’impulsions sur les voies inutilisées. Rejouer le test D16Y3 après chaque évolution du profil V6.
- [ ] **Avant le montage J32A3** — Identifier l’année et le véhicule donneur. Confirmer le faisceau, les capteurs de position, les bobines, les injecteurs et les commandes VTEC. Si le papillon motorisé est conservé, prévoir une étude de sécurité et une validation spécifiques. La simulation TPS de l’étape 01 couvre uniquement la mesure de position.

## Suivi du projet

Les colonnes A et B du dessin peuvent avancer en parallèle. Terminer les deux avant l’étape 04. Pour chaque ligne validée, cocher la case en modifiant ce fichier et ajouter le lien vers la mesure, la capture ou le journal correspondant.

- [ ] **01 · Entrée TPS** — Archiver les cinq points de tension et la réponse à un échelon de la [fiche KiCad](01-tps.md).
- [ ] **02A · Acquisition sur table** — Sur alimentation de laboratoire limitée en courant, vérifier la plage de l’ADC et les protections. Comparer les relevés ESP32 au multimètre sur cinq points. Documenter l’écart maximal et la tolérance retenue.
- [ ] **02B · Simulateur moteur** — Identifier les capteurs de position retenus et le motif des roues cibles. Documenter les fronts, niveaux et rapports de phase. Reproduire sur banc les signaux de position au démarrage, au ralenti et en accélération. Conserver une capture de référence.
- [ ] **03A · Alimentation et capteurs** — Vérifier sur banc le comportement à la mise sous tension, en sous-tension et au redémarrage. Étalonner MAP, CLT et IAT. Vérifier la détection d’une entrée débranchée. Vérifier les masses et les tensions au multimètre sous charge.
- [ ] **03B · Synchronisation** — Comparer régime et phase calculés à ceux du simulateur. Supprimer un front puis le signal complet. Vérifier que les commandes simulées s’arrêtent et restent inhibées jusqu’au retour d’une synchronisation valide.
- [ ] **04 · Calcul moteur en simulation** — Construire des cas de test sur 720° avec régime, phase et charge connus. Calculer à la main les instants et durées attendus à partir de consignes fictives, puis comparer au journal du firmware. Vérifier l’ordre des événements, le passage de 720° à 0° et l’absence de commande sans synchronisation.
- [ ] **05 · Sorties sur banc** — Tester le SPI du MC33810 avec OUTEN maintenu haut, puis les impulsions sur charges fictives. Vérifier séparément l’interface des bobines retenues pour chaque moteur avant de choisir l’étage d’allumage. Capturer les coupures lors d’un blocage logiciel, d’une perte de synchronisation et d’une remise sous tension. Vérifier la coupure matérielle indépendante.
- [ ] **06 · Intégration et essais moteur** — Rejouer les scénarios avec le calculateur complet sur simulateur et charges fictives. Comparer les sorties à l’oscilloscope aux prévisions de l’étape 04. Documenter les anomalies, les critères d’arrêt et la coupure d’urgence. Valider ces protections avant tout essai sur banc moteur.

## Choix techniques à confirmer

| Élément | Décision à documenter |
|---|---|
| ESP32 | Utilisé pour le prototype d’acquisition. Choisir le processeur final selon les besoins en entrées, en temporisateurs et en précision. |
| Capteurs moteur | Relever pour chaque moteur les références, les plages utiles et le brochage. Prévoir une mesure MAP propre au calculateur. |
| Injection et allumage | Vérifier les injecteurs et le type de commande des bobines avant de retenir le [MC33810](https://www.nxp.com/docs/en/data-sheet/MC33810.pdf) et ses étages externes. |

Le PDM et le contrôleur lambda maison restent des projets distincts. Pour reprendre après une pause, ouvrir la première étape non cochée et relire le dernier résultat archivé.
