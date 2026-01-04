# Data Contract – sensor_readings

## Objectif
Ce document définit la structure et les règles des données utilisées dans le projet afin de garantir leur cohérence et leur qualité.

---

## Table : sensor_readings

| Champ | Type | Description |
|------|------|-------------|
| timestamp | datetime (UTC) | Date et heure de mesure |
| parcelle_id | string | Identifiant de la parcelle |
| culture | string | Type de culture (cacao, mais, manioc) |
| temperature_c | float | Température en °C |
| humidity_pct | float | Humidité de l’air (%) |
| soil_moisture_pct | float | Humidité du sol (%) |
| rainfall_mm | float | Pluie (mm) |
| lat | float | Latitude |
| lon | float | Longitude |

---

## Règles de standardisation

- Toutes les dates/heures sont en **UTC**
- Unités fixes :
  - Température : °C
  - Humidité : %
  - Pluie : mm
- Valeurs autorisées pour `culture` :
  - cacao
  - mais
  - manioc
- Noms des champs strictement respectés

---

## Impact
Le respect de ce Data Contract garantit la compatibilité entre les étapes d’ingestion, de traitement, d’analyse et de visualisation.
