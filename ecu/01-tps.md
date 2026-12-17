# 01 · Première entrée analogique dans KiCad

[Retour au plan](README.md) · **Objectif** — Vérifier la tension envoyée vers le futur convertisseur analogique-numérique (ADC) lorsque le signal de position du papillon (TPS) varie.

**Simulation uniquement.** La source idéale de 0 à 5 V représente un signal de test. La plage réelle du TPS reste à mesurer. Aucun raccordement à la Civic ou à l’ESP32 à cette étape.

## 1. Dessiner le circuit

Créer le projet KiCad `ecu/kicad/01-tps/01-tps.kicad_pro`. Dans l’éditeur de schéma, placer une source de tension continue SPICE, deux résistances, un condensateur et la masse de simulation (nœud 0). Donner aux deux fils de signal les étiquettes ci-dessous.

| Élément | Départ | Arrivée | Valeur |
|---|---|---|---|
| V1 | TPS_IN (+) | 0 (−) | 0 à 5 V |
| R1 | TPS_IN | ADC_TPS | 10 kΩ |
| R2 | ADC_TPS | 0 | 12 kΩ |
| C1 | ADC_TPS | 0 | 100 nF |

R2 et C1 sont en parallèle. L’entrée ADC est supposée idéale, sans courant absorbé. Vérifier les jonctions et examiner les alertes du contrôle électrique (ERC).

## 2. Vérifier le gain

Dans le simulateur KiCad, lancer un balayage continu (DC) de V1 de 0 à 5 V par pas de 0,5 V. Tracer `V(ADC_TPS)`. Vérifier les cinq points ci-dessous avec le curseur. La valeur théorique est égale à la tension d’entrée multipliée par 12/22.

| Entrée | Calcul | Simulation | Écart absolu |
|---:|---:|---:|---:|
| 0 V | 0,000 V | — | — |
| 0,5 V | 0,273 V | — | — |
| 2,5 V | 1,364 V | — | — |
| 4,5 V | 2,455 V | — | — |
| 5 V | 2,727 V | — | — |

Si la sortie atteint environ 2,27 V à 5 V, vérifier si R1 et R2 ont été inversées. Si la sortie vaut toujours zéro, vérifier la référence de masse et la source balayée.

## 3. Vérifier la réponse à une ouverture rapide

Le balayage continu ne vérifie pas le condensateur. Passer V1 en source impulsionnelle avec le profil SPICE `PULSE(0 5 1m 1u 1u 5m 10m)`. Lancer une analyse transitoire de 0 à 8 ms avec un pas maximal de 10 µs. Tracer les deux tensions.

- Le front commence à 1 ms. La constante de temps théorique vaut (R1 en parallèle avec R2) × C1, soit 0,545 ms.
- À 1,545 ms, la sortie doit atteindre environ 1,72 V, soit 63 % de sa valeur finale.
- À 4 ms, elle doit approcher 2,72 V. Si les deux courbes montent instantanément, vérifier C1 et l’échelle de temps.

## 4. Conserver le résultat

- [ ] Les cinq points concordent à 5 mV près dans cette simulation idéale.
- [ ] À 1,545 ms, la sortie est comprise entre 1,69 et 1,75 V.
- [ ] Le schéma, les paramètres et les captures des deux courbes sont enregistrés dans le dossier du projet.
- [ ] La ligne 01 du [plan](README.md) contient un lien vers les résultats.

Ces tolérances servent à vérifier le modèle. Pour le montage physique, établir un budget d’erreur propre aux résistances, à l’instrument et à l’ADC. Vérifier sa plage utile, son impédance d’entrée, les protections et l’effet sur le capteur avant de dessiner le PCB.
