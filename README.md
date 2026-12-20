# Step Counter ParaLabel (PSD)

**Deteksi dan Penghitungan Langkah Kaki Menggunakan Sinyal Akselerometer dengan Low-Pass Filter dan Peak Detection**

Proyek mata kuliah **Pengolahan Sinyal Digital**, Program Studi S1 Sains Data, FMIPA, Universitas Negeri Surabaya, 2026.

Proyek ini mereplikasi gagasan **ParaLabel** (Alinia dkk., IEEE Sensors Journal, 2020) pada dataset akselerometer PSD: penghitung langkah berbasis *low-pass filter* (LPF) Butterworth dan *peak detection*, dengan frekuensi cut-off yang dipilih otomatis lewat *frequency-bank* dan k-nearest neighbor (kNN).

## Tim

| Nama | NIM |
| --- | --- |
| Icha Meisya Kurnia | 25031554047 |
| Putri Najwa Zuleyka Al Hasni | 25031554076 |

Dosen pengampu: Dr. Atik Wintarti, M.Kom.

## Latar Belakang

Akurasi penghitung langkah berbasis akselerometer turun ketika pola jalan tidak teratur (jalan lambat, memakai alat bantu). Satu nilai cut-off yang sama tidak cocok untuk semua rekaman. Pada rekaman P001 SemiRegular Sensor 1 (ground-truth 703 langkah), cut-off 6 Hz menghasilkan 980 puncak (over-count), 2,5 Hz menghasilkan 772 puncak, dan 1 Hz menghasilkan 520 puncak (under-count). ParaLabel menjawab masalah ini dengan memilih cut-off dari rekaman latih yang fiturnya mirip.

## Dataset

- 30 responden pada dataset asli, tetapi **hanya 5 yang diproses (P001 sampai P005)**.
- 3 kondisi jalan: `Regular`, `SemiRegular`, `Irregular`.
- 3 sensor, masing-masing 3 sumbu (x, y, z). Kolom 0-2 untuk Sensor 1, 3-5 untuk Sensor 2, 6-8 untuk Sensor 3.
- Total 15 rekaman (45 rekaman-sensor) dengan 9.792 langkah ground-truth.
- Semua label di `steps.txt` (`left`, `right`, `leftshift`, `rightshift`) dihitung sebagai satu langkah.
- **Sampling rate (FS) diasumsikan 16 Hz** karena tidak tertulis di dataset, sehingga seluruh nilai Hz bersifat perkiraan.

Struktur folder yang diharapkan di dalam `Data.zip`:

```
<folder induk>/
├── P001/
│   ├── Regular/
│   │   ├── P001_<kondisi>.txt    # matriks N x 9
│   │   └── steps.txt             # indeks sampel dan label langkah
│   ├── SemiRegular/
│   └── Irregular/
├── P002/
└── ...
```

Data tidak disertakan di repositori ini. Siapkan sendiri `Data.zip`.

## Metode

### Pipeline penghitung langkah

1. Magnitude per sensor: `|a| = sqrt(x² + y² + z²)`.
2. Pemusatan: kurangi median.
3. Buang komponen lambat (gravitasi/drift): kurangi versi low-pass 0,3 Hz.
4. Low-pass Butterworth orde 2 *zero-phase* (`filtfilt`) dengan `Wn = 2f / Fs`.
5. `find_peaks` dengan prominence = 0,3 x persentil-90 `|sinyal terfilter|` dan jarak minimum 0,25 detik. Satu puncak dihitung sebagai satu langkah.
6. *Gating* segmen diam: puncak dibuang jika envelope RMS lokal (jendela 2 detik) kurang dari `g` x persentil-90 envelope. `g = 0` berarti tanpa gating.

Metrik:

- Akurasi = `max(0, 1 - |estimasi - GT| / GT) x 100%`
- Galat absolut = `|estimasi - GT|` (jumlah langkah)

Metrik hanya menilai **jumlah** langkah, bukan ketepatan posisi tiap langkah.

### Tiga metode pemilihan cut-off

Ketiganya memakai pipeline yang sama, sehingga perbedaan hasil hanya berasal dari cara memilih `(cut-off, gating)`.

| Metode | Cara memilih parameter |
| --- | --- |
| **Fixed** | Satu pasangan `(cut-off, gating)` tetap per sensor dengan akurasi rata-rata terbaik pada responden latih. |
| **Frequency-based** | Cut-off = frekuensi dominan FFT sinyal uji itu sendiri (rentang 0,8-5 Hz). Gating terbaik dipilih dari responden latih. |
| **ParaLabel** | Cut-off dan gating = median dari k = 5 tetangga terdekat di frequency-bank latih. Fitur distandardisasi (z-score) dengan rata-rata dan simpangan baku bank latih, lalu dibulatkan ke nilai grid terdekat. |

### Frequency-bank

Dibentuk untuk tiap rekaman-sensor (5 x 3 x 3 = 45 entri):

1. Grid search 63 kombinasi (21 cut-off x 3 gating).
2. Pasangan dengan akurasi tertinggi disimpan sebagai label optimal. Bila seri, dipilih cut-off terdekat dengan median cut-off pasangan seri, lalu gating yang lebih kecil.
3. Enam fitur per jendela 2 detik (overlap 50%), dirata-ratakan sepanjang rekaman: `AMP`, `MED`, `MEAN`, `VAR`, `FRQ` (FFT 256 titik), `ENG`.

### Evaluasi

*Leave-one-subject-out* (LOSO), 5 putaran. Pada tiap putaran satu responden menjadi data uji dan empat lainnya data latih. Parameter Fixed, gating Frequency-based, standardisasi fitur, dan frequency-bank hanya dibangun dari data latih (dijaga dengan `assert`). Jumlah baris hasil harus 5 x 3 x 3 x 3 = **135**.

### Parameter utama

| Parameter | Nilai |
| --- | --- |
| Sampling rate (FS) | 16 Hz (perkiraan) |
| Orde filter Butterworth | 2 |
| Cut-off high-pass pembuang drift | 0,3 Hz |
| Faktor prominence | 0,3 |
| Jarak minimum antarpuncak | 0,25 detik |
| Jendela envelope gating | 2 detik |
| Grid cut-off | 1,0-5,0 Hz, langkah 0,2 Hz (21 nilai) |
| Grid gating | {0; 0,3; 0,5} |
| k (kNN) | 5 |

## Hasil Utama

Batas atas pipeline dengan parameter optimal per rekaman: **96,24-99,94%**. Artinya selisih antarmetode berasal dari cara memilih parameter, bukan dari keterbatasan pipeline.

Hasil LOSO (45 pengujian per metode):

| Metode | Akurasi rata-rata (%) | Galat absolut rata-rata (langkah) | Galat absolut median (langkah) |
| --- | --- | --- | --- |
| Fixed | 87,11 | 62,07 | 23 |
| Frequency-based | 83,60 | 95,13 | 35 |
| **ParaLabel** | **92,36** | **31,38** | **15** |

Temuan penting:

- ParaLabel punya rata-rata tertinggi pada kelima responden dan paling stabil antar-responden (90,4-95,1%, simpangan baku 2,1), dibanding Fixed (82,1-91,2%) dan Frequency-based (71,0-90,9%). Pada P005 ketiga metode nyaris setara (91,4 / 91,1 / 90,9).
- Akurasi ParaLabel menurun dari Regular (98,3%) ke SemiRegular (93,5%) dan Irregular (85,3%). Irregular paling sulit bagi semua metode karena sinyal berupa semburan langkah pendek yang diselingi diam.
- Keunggulan ParaLabel terbesar pada **Sensor 1** (Fixed 72,1% vs ParaLabel 87,0%). Sensor 3 paling mudah (sekitar 98%). Pada Sensor 2 dan 3 selisihnya kecil dan ParaLabel tidak selalu tertinggi.
- Kegagalan Frequency-based: bila frekuensi dominan jatuh sekitar setengah frekuensi langkah (sekitar 1 Hz, periode stride satu kaki), cut-off turun dan langkah menyatu (under-count).
- Kegagalan Fixed: over-count besar pada Sensor 1 kondisi Irregular karena getaran sensor saat responden diam lolos sebagai puncak.
- Arah galat: Fixed dan Frequency-based cenderung under-count (30 dan 40 dari 45), ParaLabel lebih seimbang (26 over, 17 under, bias rata-rata +6,5 langkah).
- Prediksi cut-off ParaLabel masih kasar: galat mutlak 0,71 Hz, korelasi 0,62, hanya 5 dari 45 tepat sama dengan cut-off optimal. Akurasi tetap naik karena banyak cut-off berdekatan menghasilkan hitungan langkah serupa.
- Uji k = 3: akurasi ParaLabel 91,3% (vs 92,4% pada k = 5), cukup stabil terhadap k.

## Cara Menjalankan

Notebook dirancang untuk **Google Colab**.

1. Buka `PSD (code).ipynb` di Google Colab.
2. Unggah `Data.zip` saat diminta, atau taruh di panel Files lalu ubah `ZIP_PATH`.
3. Jalankan seluruh sel berurutan (Tahap 1 sampai Tahap 9).

Untuk menjalankan lokal:

```bash
pip install numpy pandas matplotlib scipy scikit-learn jupyter
jupyter notebook "PSD (code).ipynb"
```

Library yang dipakai: `numpy`, `pandas`, `matplotlib`, `scipy` (`signal`, `fft`, `ndimage`), `scikit-learn` (`NearestNeighbors`).

## Struktur Notebook

| Tahap | Isi |
| --- | --- |
| 1 | Persiapan lingkungan, ekstraksi dataset, konfigurasi |
| 2 | Pemeriksaan struktur dan ringkasan data |
| 3 | Eksplorasi sinyal (EDA): magnitude, FFT, laju langkah |
| 4 | Pipeline LPF + peak detection, uji pengaruh cut-off |
| 5 | Penetapan tiga metode pemilihan cut-off |
| 6 | Pembentukan frequency-bank |
| 7 | Evaluasi leave-one-subject-out |
| 8 | Analisis hasil per responden, sensor, kondisi |
| 9 | Kesimpulan dan keterbatasan |

## Keluaran

Disimpan di folder `hasil/`:

| Berkas | Isi |
| --- | --- |
| `ringkasan_data.csv` | Ringkasan data per responden dan kondisi |
| `grid_search.csv` | Akurasi seluruh 63 kombinasi per rekaman-sensor |
| `frequency_bank.csv` | Fitur, label optimal, dan cut-off berbasis frekuensi dominan |
| `hasil_loso.csv` | 135 baris hasil evaluasi LOSO |
| `hasil_paralabel_k3.csv` | Uji tambahan ParaLabel dengan k = 3 |

## Keterbatasan

- Hanya 5 dari 30 responden (45 pengujian per metode). Pengujian dari responden yang sama saling berkaitan, sehingga informasi independennya lebih sedikit dari 45. Hasil bersifat awal dan **belum dapat digeneralisasi**.
- FS = 16 Hz hanya perkiraan, sehingga semua nilai Hz ikut menjadi perkiraan.
- Posisi fisik Sensor 1-3 tidak diketahui.
- Grid terbatas: cut-off 1-5 Hz (langkah 0,2 Hz) dan gating {0; 0,3; 0,5}.
- Bank latih kecil: 12 rekaman per sensor, padahal k = 5 memakai hampir separuhnya.
- Ground-truth dipakai untuk memilih parameter (data latih) dan menilai (data uji). Semua label, termasuk `leftshift` dan `rightshift`, dihitung sebagai langkah.
- Penilaian hanya dari jumlah langkah, dan galat absolut bergantung pada panjang rekaman.
- Angka tidak dapat dibandingkan langsung dengan jurnal acuan (15 subjek, smartphone 100 Hz, aktivitas treadmill/kereta belanja/walker). Yang sebanding hanya pola: ParaLabel lebih konsisten antar-subjek.

## Referensi

1. P. Alinia, R. Fallahzadeh, C. P. Connolly, dan H. Ghasemzadeh, "ParaLabel: Autonomous Parameter Learning for Cross-Domain Step Counting in Wearable Sensors," *IEEE Sensors Journal*, vol. 20, no. 23, hlm. 13867-13879, Des. 2020.
2. B. Yu, D. Gabriel, L. Noble, dan K.-N. An, "Estimate of the optimum cutoff frequency for the Butterworth low-pass digital filter," *Journal of Applied Biomechanics*, vol. 15, no. 3, hlm. 318-329, 1999.
3. P. Virtanen dkk., "SciPy 1.0: fundamental algorithms for scientific computing in Python," *Nature Methods*, vol. 17, hlm. 261-272, 2020.
4. F. Pedregosa dkk., "Scikit-learn: Machine learning in Python," *JMLR*, vol. 12, hlm. 2825-2830, 2011.
5. C. R. Harris dkk., "Array programming with NumPy," *Nature*, vol. 585, hlm. 357-362, 2020.
