# Forecasting Suhu Harian Delhi: Model Klasik vs Deep Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MufidJK/uas-sequential-climate/blob/main/notebook/UAS_Sequential_Climate.ipynb)

UAS Capstone Project mata kuliah **AID01 – Sequential Data Analytics and Modeling**, Program Studi Artificial Intelligence, Universitas Bunda Mulia.

Proyek ini memprediksi suhu rata-rata harian (`meantemp`) kota Delhi satu hari ke depan, lalu membandingkan model statistik klasik (ARIMA, Holt-Winters) dengan model deep learning sekuensial (RNN, LSTM, GRU).

## Dataset

**Daily Climate Time Series Data** – Kaggle: <https://www.kaggle.com/datasets/sumanthvrao/daily-climate-time-series-data>

| File | Periode | Baris |
|---|---|---|
| `data/DailyDelhiClimateTrain.csv` | 2013-01-01 s/d 2017-01-01 | 1.462 |
| `data/DailyDelhiClimateTest.csv` | 2017-01-01 s/d 2017-04-24 | 114 |

Kolom: `date`, `meantemp`, `humidity`, `wind_speed`, `meanpressure`.

## Isi Notebook

| Bagian | Isi |
|---|---|
| A | Preprocessing & Feature Engineering: cleaning outlier sensor, dekomposisi, ADF/KPSS, smoothing, differencing, scaling, sliding window |
| B | Pemodelan klasik: ARIMA & Holt-Winters |
| C | Deep learning: RNN vs LSTM vs GRU |
| D | Evaluasi komparatif & kesiapan produksi |

## Cara Menjalankan

**Colab (disarankan):** klik badge *Open in Colab* di atas, lalu *Runtime → Run all*. Data dibaca langsung dari repository ini.

**Lokal:**
```bash
pip install -r requirements.txt
jupyter notebook notebook/UAS_Sequential_Climate.ipynb
```

## Struktur

```
├── data/                # dataset asli dari Kaggle
├── notebook/            # notebook utama
├── requirements.txt
└── README.md
```

## Kelompok 2:

- Mufid Refaya
- Harun Bless Kanaan Simamora
