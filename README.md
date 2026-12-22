# Step Counter ParaLabel (PSD)

**Deteksi dan Penghitungan Langkah Kaki Menggunakan Sinyal Akselerometer dengan Low-Pass Filter dan Peak Detection**

Proyek mata kuliah **Pengolahan Sinyal Digital** (Kelompok 7): menghitung langkah kaki dari sinyal akselerometer memakai low-pass filter Butterworth dan peak detection, dengan acuan metode ParaLabel (Alinia dkk., 2020).

## Anggota
- Icha Meisya Kurnia (25031554047)
- Putri Najwa Zuleyka Al Hasni (25031554076)

Dosen pengampu: Dr. Atik Wintarti, M.Kom.  
S1 Sains Data, FMIPA, Universitas Negeri Surabaya

## Alur
1. Hitung magnitude √(x² + y² + z²) per sensor
2. Kurangi median dan buang komponen lambat (0,3 Hz)
3. Low-pass Butterworth orde 2 zero-phase
4. Peak detection dan gating segmen diam
5. Evaluasi leave-one-subject-out (LOSO)

## Metode yang Dibandingkan
| Metode | Cara memilih cut-off |
|---|---|
| Fixed | Satu nilai tetap per sensor dari data latih |
| Frequency-based | Frekuensi dominan FFT sinyal uji |
| ParaLabel | kNN (k = 5) pada frequency-bank |

## Dataset
Responden P001–P005, tiga kondisi jalan (Regular, SemiRegular, Irregular), dan tiga sensor. Sampling rate diasumsikan 16 Hz. Dataset tidak disertakan di repository ini.

```
Data.zip
└── P001/
    └── Regular/
        ├── P001_*.txt   # N x 9 (3 sensor x sumbu x, y, z)
        └── steps.txt    # indeks sampel dan label langkah
```

## Cara Menjalankan
1. Buka notebook di Google Colab.
2. Pilih **Runtime > Run all**.
3. Unggah `Data.zip` saat diminta.
4. Tunggu sampai selesai; hasil terunduh sebagai `hasil.zip` dan `out_tahap3.zip`.

Library: `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`.

## Hasil
| Metode | Akurasi rata-rata | Galat absolut rata-rata |
|---|---|---|
| Fixed | 87,11% | 62,07 langkah |
| Frequency-based | 83,60% | 95,13 langkah |
| **ParaLabel** | **92,36%** | **31,38 langkah** |

## Keterbatasan
Hanya 5 dari 30 responden, sampling rate berupa perkiraan, dan posisi sensor tidak diketahui. Hasil bersifat awal dan belum dapat digeneralisasi.
