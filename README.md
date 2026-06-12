# Analiza statystyczna danych VR oraz Heart Failure



Projekt obejmuje analizę statystyczną na dwóch niezależnych zbiorach danych: pomiarach płynności ruchu w VR (LDLJ, SPARC) oraz rekordach klinicznych pacjentów z niewydolnością serca (Heart Failure, Kaggle). Wyniki opisane są w pliku `sprawozdanie.tex`; obliczenia wykonano w notebooku `analiza_statystyczna.ipynb`.

Poziom istotności we wszystkich testach: **α = 0,05**.

---

## Cele analizy

| Źródło | Zakres |
| --- | --- |
| **Dane VR** | Statystyka opisowa, testy parametryczne i nieparametryczne, Friedman + post-hoc Nemenyiego (SPARC) |
| **Heart Failure** | Krzywe Kaplana–Meiera, regresja logistyczna, krzywa ROC / AUC |

### Miary VR

- **LDLJ** (Log Dimensionless Jerk) i **SPARC** (Spectral Arc Length) — im **niższe** (bardziej ujemne) wartości, tym **gorsza** płynność ruchu.
- Kohorty: Młodzi, Starsi, Parkinson.
- Testy 1–4 (warunki widoczności celu i palca):

| Test | Cel | Palec | Opis |
| --- | --- | --- | --- |
| 1 | widoczny | widoczny | Sprawdzenie — pełna informacja wzrokowa |
| 2 | ukryty | ukryty | Integracja — brak wzroku |
| 3 | ukryty | widoczny | Pamięć — zapamiętane położenie celu |
| 4 | widoczny | ukryty | Propriocepcja — widoczny cel, niewidoczna ręka |

---

## Struktura repozytorium

```
analiza_statystyczna/
├── analiza_statystyczna.ipynb   # główna analiza (Python)
├── requirements.txt             # zależności Python
├── heart_failure_clinical_records_dataset.csv
├── procesed_data/               # uśrednione dane VR
├── results/                     # tabele CSV i wykresy wynikowe
├── plots/                       # wykresy opisowe (boxploty, histogramy)
└── README.md
```

Plik **`dane_vr_analiza.csv`** nie jest częścią repozytorium (dane badawcze). Przed uruchomieniem notebooka należy go przygotować lokalnie — patrz sekcja [Dane](#dane).



## Dane

| Plik | Źródło | Uwagi |
| --- | --- | --- |
| `dane_vr_analiza.csv` | dane z projektu VR (praca magisterska) | **Nie w repo**  |
| `heart_failure_clinical_records_dataset.csv` | [Kaggle — Heart Failure Clinical Records](https://www.kaggle.com/datasets/andrewmvd/heart-failure-clinical-data) | |

Agregacja danych VR przed analizą:

- średnia na osobę — porównania między kohortami,
- średnia na osobę i test — porównania testów 1–4.

Wyniki agregacji zapisywane są w `procesed_data/`.

---

## Uruchomienie analizy

### Notebook (cała analiza)

```powershell
jupyter notebook analiza_statystyczna.ipynb
```

Uruchom wszystkie komórki od początku do końca. Notebook zapisuje m.in.:

- tabele do `results/` (testy t, ANOVA, Friedman, Shapiro, Levene itd.),
- wykresy opisowe do `plots/person_stats/` i `plots/test_stats/`,
- krzywe KM, ROC i OR do `results/`.


