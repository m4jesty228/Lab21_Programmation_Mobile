# Lab 21 — Sensors : Exploitation des capteurs embarqués Android (Java)

**Auteur :** DOSSAH Yao Landry  
**Filière :** Génie CyberDefense et Systèmes de Télécommunications Embarquées (GCDSTE)  
**Établissement :** ENSA Marrakech

---

## Contexte pédagogique

Ce laboratoire porte sur l'exploitation des capteurs embarqués d'un smartphone Android. L'application **Sensors** liste les capteurs disponibles avec leurs caractéristiques techniques, visualise leurs mesures en temps réel via un graphe personnalisé, et implémente une logique de reconnaissance d'activité basée sur l'accéléromètre. Chaque capteur est traité dans un fragment dédié, organisé selon une architecture modulaire par package.

---

## Environnement

| Composant | Détail |
|-----------|--------|
| IDE | Android Studio |
| Langage | Java |
| Min SDK | API 24 |
| Graphe | `LineChartView` custom (Canvas/Path, sans bibliothèque externe) |
| Permission | `ACTIVITY_RECOGNITION` (compteur de pas, Android 10+) |
| Tests émulateur | Virtual Sensors (Extended Controls) |

---

## Architecture du projet

```
app/src/main/java/com/example/sensors/
│
├── MainActivity.java
│
├── fragments/
│   ├── SensorsListFragment.java        ← liste tous les capteurs disponibles
│   ├── SensorGraphFragment.java        ← fragment générique (température, humidité, proximité, magnétique)
│   ├── MotionSensorFragment.java       ← accéléromètre, gravité, gyroscope (x, y, z + norme)
│   ├── StepCounterFragment.java        ← compteur de pas (session + depuis boot)
│   ├── CompassFragment.java            ← boussole (accéléromètre + magnétomètre)
│   └── ActivityRecognitionFragment.java ← reconnaissance d'activité (filtre passe-bas)
│
├── utils/
│   └── SensorFormatter.java           ← formatage des propriétés d'un Sensor en texte
│
└── views/
    └── LineChartView.java             ← composant graphique personnalisé (Canvas)
```

---

## Vue d'ensemble des fragments

| Fragment | Capteur(s) | Mode |
|----------|-----------|------|
| `SensorsListFragment` | `TYPE_ALL` | Listing statique |
| `SensorGraphFragment` | Température, Humidité, Proximité, Magnétique | `FIRST_VALUE` ou `MAGNITUDE` |
| `MotionSensorFragment` | Accéléromètre, Gravité, Gyroscope | x, y, z + norme |
| `StepCounterFragment` | `TYPE_STEP_COUNTER` | Pas session / depuis boot |
| `CompassFragment` | Accéléromètre + Magnétomètre | Azimut en degrés |
| `ActivityRecognitionFragment` | Accéléromètre | Filtre passe-bas + classification |

---

## Partie 1 — Liste des capteurs (`SensorsListFragment`)

`SensorManager.getSensorList(Sensor.TYPE_ALL)` retourne l'ensemble des capteurs disponibles sur le dispositif. `SensorFormatter` formate chaque capteur en texte lisible avec les propriétés techniques demandées :

```
Name / Vendor / Version / Type / Int Type
Resolution / Power (mA) / Maximum Range / Min Delay (µs)
```

`getMinDelay()` retourne le délai minimal entre deux acquisitions en microsecondes — inverse de la fréquence maximale d'acquisition. Un séparateur visuel est ajouté entre chaque capteur pour la lisibilité.

**Résultat observé :** sur émulateur Pixel 6 API 37, une vingtaine de capteurs sont listés incluant accéléromètre, gyroscope, magnétomètre, proximité, lumière ambiante et baromètre virtuel.

---

## Partie 2 — Graphe personnalisé (`LineChartView`)

`LineChartView` est un composant `View` custom qui dessine une courbe temps réel via `Canvas` et `Path` — sans dépendance externe.

Fonctionnement interne :
- `addValue(float)` ajoute une mesure, supprime la plus ancienne si la fenêtre de 80 points est pleine, puis appelle `invalidate()` pour forcer le redessinage.
- `onDraw()` normalise les valeurs entre `min` et `max`, trace les axes et relie les points par un `Path` continu.
- Le min et le max courants sont affichés en temps réel en haut du graphe.

---

## Partie 3 — Fragment générique (`SensorGraphFragment`)

`SensorGraphFragment` est réutilisé pour quatre capteurs via `newInstance(sensorType, title, mode)`. Le paramètre `mode` contrôle l'extraction de la valeur :

- `FIRST_VALUE` → `values[0]` (température, humidité, proximité)
- `MAGNITUDE` → `sqrt(x² + y² + z²)` (champ magnétique)

Si le capteur est absent du dispositif (fréquent sur émulateur), une **simulation** est activée automatiquement via `Handler` avec des fonctions sinusoïdales adaptées à chaque type de capteur.

Le cycle de vie respecte la règle fondamentale : `registerListener` dans `onResume()`, `unregisterListener` dans `onPause()`.

**Résultats observés :**

- **Température** — simulation autour de 24°C avec variation sinusoïdale de ±3°C.
- **Humidité** — simulation autour de 55% avec variation de ±15%.
- **Proximité** — alternance entre 0 (objet proche) et 5 cm toutes les 3 secondes.
- **Champ magnétique** — norme simulée autour de 45 µT ; sur appareil réel, la norme varie entre 25 et 65 µT selon l'orientation.

---

## Partie 4 — Capteurs de mouvement (`MotionSensorFragment`)

`MotionSensorFragment` lit les capteurs retournant trois axes (x, y, z) et calcule la norme globale envoyée au graphe :

```
norme = sqrt(x² + y² + z²)
```

| Capteur | Unité | Valeur typique au repos |
|---------|-------|------------------------|
| Accéléromètre | m/s² | ~9,81 (gravité terrestre sur l'axe z) |
| Gravité | m/s² | ~9,81 (composante gravitationnelle uniquement) |
| Gyroscope | rad/s | ~0 (téléphone immobile) |

**Résultats observés :** téléphone posé à plat, l'accéléromètre affiche `Z ≈ 9.81`. En inclinant le téléphone, la gravité se redistribue sur les trois axes. Le gyroscope affiche des valeurs proches de zéro au repos et monte à plusieurs rad/s en rotation rapide.

---

## Partie 5 — Compteur de pas (`StepCounterFragment`)

`TYPE_STEP_COUNTER` retourne le nombre total de pas depuis le dernier redémarrage du dispositif — valeur cumulative qui ne peut que croître. La session est calculée par différence avec la première valeur reçue :

```java
if (initialSteps < 0) initialSteps = totalStepsSinceBoot;
int sessionSteps = (int)(totalStepsSinceBoot - initialSteps);
```

Sur Android 10+, la permission `ACTIVITY_RECOGNITION` est requise au runtime. Elle est demandée via `ActivityResultLauncher` directement dans le fragment.

**Résultat observé :** en marchant avec le téléphone, le compteur de session s'incrémente correctement. Sur émulateur, le capteur est généralement absent — un message "Capteur de pas indisponible" s'affiche.

---

## Partie 6 — Boussole (`CompassFragment`)

La boussole combine deux capteurs :

```
Accéléromètre  →  vecteur gravité
Magnétomètre   →  vecteur champ magnétique terrestre
                         │
                         ▼
          SensorManager.getRotationMatrix()
                         │
                         ▼
          SensorManager.getOrientation()
                         │
                         ▼
               azimuth (radians) → degrés → direction
```

L'azimut retourné est en radians dans `[-π, π]`. La conversion en degrés positifs `[0°, 360°]` nécessite d'ajouter 360° si la valeur est négative. `getDirectionName()` découpe le cercle en 8 secteurs de 45°.

**Résultat observé :** en tournant le téléphone, la direction passe successivement par Nord, Nord-Est, Est, Sud-Est, Sud, Sud-Ouest, Ouest, Nord-Ouest avec une transition fluide grâce à `SENSOR_DELAY_UI`.

---

## Partie 7 — Reconnaissance d'activité (`ActivityRecognitionFragment`)

L'accéléromètre mesure la gravité en plus du mouvement réel. Un **filtre passe-bas** (constante `α = 0.8`) isole progressivement la composante gravitationnelle :

```
gravity[i] = α × gravity[i] + (1 - α) × rawValue[i]
linearAccel[i] = rawValue[i] - gravity[i]
```

Une fenêtre glissante de 30 valeurs calcule la moyenne et l'écart-type du mouvement linéaire. La classification repose sur des seuils :

| Condition | Activité détectée |
|-----------|------------------|
| `max > 10 m/s²` | Saut |
| `écart-type > 1.2` | Marche |
| `\|z\| > 8` | Téléphone à plat / stable |
| `\|x\| > 7` ou `\|y\| > 7` | Assis ou debout |
| Sinon | Position stable |

`SENSOR_DELAY_GAME` est utilisé pour une fréquence d'acquisition plus élevée, nécessaire pour détecter des mouvements courts comme un saut.

**Résultat observé :** téléphone posé à plat → "Stable". Marche simulée en secouant le téléphone rythmiquement → "Marche". Mouvement brusque vers le haut → "Saut". La fenêtre de 30 valeurs introduit un délai de calibration d'environ 3 secondes avant la première classification.

---

## Points clés retenus

- `SensorManager` est le point d'entrée unique pour tous les capteurs Android — `getDefaultSensor()` retourne `null` si le capteur est absent, ce qui doit toujours être vérifié avant l'enregistrement.
- `registerListener` / `unregisterListener` dans `onResume()` / `onPause()` est une règle non négociable — un listener non désenregistré consomme de la batterie en arrière-plan et peut provoquer une fuite mémoire.
- `onSensorChanged()` s'exécute sur le thread principal — aucun calcul lourd ni I/O ne doit y être effectué.
- La boussole n'utilise pas un seul capteur mais la fusion de deux : accéléromètre + magnétomètre. `getRotationMatrix()` retourne `false` si les vecteurs sont colinéaires (téléphone pointé vers le sol ou le ciel) — ce cas doit être géré.
- Le filtre passe-bas pour la reconnaissance d'activité est une approche pédagogique simple. Une application industrielle nécessiterait un modèle entraîné sur des données annotées (ML Kit, TensorFlow Lite).
- `TYPE_STEP_COUNTER` est une exception notable : Android maintient son comptage même quand l'app est fermée, ce qui le rend très économe en batterie comparé à une détection manuelle via l'accéléromètre.

---

*Lab réalisé dans le cadre du cours Développement Mobile — ENSA Marrakech, Filière GCDSTE*
