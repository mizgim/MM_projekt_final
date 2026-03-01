# Analiza podobieństwa profili pacjentów na podstawie agregacji pomiarów w czasie (DB3)

## Cel
Projekt buduje odtwarzalny pipeline przetwarzania danych:
1) generuje relacyjną bazę SQLite pacjentów z wielokrotnymi pomiarami,
2) agreguje pomiary do macierzy cech pacjentów,
3) porównuje pacjentów w przestrzeni cech (odległości/podobieństwo),
4) bada wpływ decyzji technicznych (agregacja, normalizacja, metryka) na strukturę podobieństw.

Projekt ma charakter inżynierski: liczy się pipeline, parametry i stabilność wyników – bez interpretacji klinicznej.

## Dane
- `data/raw/pacjenci_seed.csv` – plik referencyjny (rozkłady wieku/BMI/ciśnienia itp.)
- `data/processed/patients.db` – wygenerowana baza SQLite z tabelami:
  - `patients(patient_id, sex, birth_year, diagnosis, comorbidity, drug)`
  - `visits(visit_id, patient_id, visit_date)`
  - `measurements(measurement_id, visit_id, patient_id, kind, value, measured_at)`

`kind` (domyślnie): `BP_SYS, BP_DIA, HR, TEMP, BMI`

## Pipeline (main.py)
1. Generacja bazy (`src/generate_db.py`)
2. Wczytanie danych (`src/load_data.py`)
3. Statystyki wejścia (`src/stats.py`) → `results/tables/input_stats.csv`
4. Agregacja do macierzy cech (`src/build_features.py`) → `data/processed/features_matrix.tsv`
5. Dla wariantów parametrów:
   - agregacja: mean vs median
   - normalizacja: minmax vs zscore
   - metryka: euclidean vs cosine
   wykonywane są: odległości, PCA 2D, stabilność sąsiadów (Jaccard top-10)
6. Wyniki: CSV + wykresy w `results/`

## Uruchomienie
```bash
pip install -r requirements.txt
python main.py
```

## Artefakty
- `results/tables/input_stats.csv`
- `results/tables/feature_stats_*.csv`
- `results/tables/stability_jaccard.csv`
- `results/plots/pca_*.png`
- `results/plots/stability_bar.png`
