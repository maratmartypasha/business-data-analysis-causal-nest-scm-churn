# Analisis Kausal Churn Pelanggan Telekomunikasi: Perluasan Causal-Nest dengan Structural Causal Model

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/maratmartypasha/business-data-analysis-causal-nest-scm-churn/blob/main/Notebook_Kelompok13_CausalNest_SCM.ipynb)

Proyek UAS mata kuliah Analisis Data Bisnis (S1 Sistem Informasi, Fakultas Sains dan Teknologi, Universitas Airlangga, 2026), Kelompok 13.

Anggota:
- Muhammad Hildan Afri Zakaria (187231039)
- Marat Martypasha (187231096)
- Fikri Rizany Sahdana Putra (187231106)
- Birra Sodaq Muttaqi Devari (187231114)

## Ringkasan

Notebook ini memperluas studi kasus churn pada paper Causal-Nest (de Oliveira dkk., 2026, *Knowledge-Based Systems*, https://doi.org/10.1016/j.knosys.2026.116005) tanpa mengubah algoritmanya:

1. Causal discovery dengan Causal-Nest pada dataset Iranian Churn, ditambah pengetahuan domain (tier waktu dan 55 sisi terlarang).
2. Pemilihan dan validasi graf: koreksi orientasi, Knowledge Integrity Score, `falsify_graph`, dan kriteria kesesuaian SCM.
3. Structural Causal Model dengan DoWhy 0.14 (modul GCM).
4. Causal task 1: simulasi intervensi retensi (perbaikan jaringan, cegah keluhan, migrasi ke paket kontrak, gabungan).
5. Causal task 2: analisis mediasi gagal panggilan → keluhan → churn.
6. Validasi: refuter DoWhy, bootstrap, uji ketahanan, dan kepekaan terhadap pilihan graf.

## Temuan utama

Tingkat churn pada data adalah 15,71%. Pelanggan yang pernah mengeluh churn jauh lebih sering (83,0%) dibanding yang tidak (10,1%).

![Tingkat churn menurut keluhan, status, paket, dan jumlah gagal panggilan](figures/eda_churn.png)

Graf kausal final dipilih dari hasil Causal-Nest (algoritma GS) setelah dikoreksi dengan pengetahuan domain. Pada graf ini, gagal panggilan memengaruhi churn melalui keluhan.

![Graf kausal final](figures/graf_kausal_final.png)

**Temuan yang kokoh.** Hasil berikut sama pada SCM, pada estimator backdoor linear, dan pada graf kandidat lain yang layak:

1. Keluhan adalah penyebab churn paling kuat. Mengeluh menaikkan peluang churn sekitar 60–65 pp (ACE +62,9 pp menurut SCM dan +65,5 pp menurut estimator linear).
2. Mencegah keluhan menurunkan churn sekitar 5 pp, dari 15,7% menjadi sekitar 10,7%.
3. Sekitar setengah (46–56%) dampak gagal panggilan terhadap churn berjalan melalui keluhan. Karena itu, penanganan keluhan dan perbaikan jaringan sama-sama diperlukan.
4. Paket kontrak menurunkan churn.

**Simulasi intervensi pada SCM:**

| Skenario | Churn | Perubahan (CI 95%) |
| --- | --- | --- |
| S0: Tanpa intervensi | 15,71% | – |
| S1: Perbaikan jaringan (gagal panggilan × 0,5) | 14,28% | −1,44 pp (−1,71 s.d. −1,32) |
| S2: Cegah keluhan | 10,68% | −5,03 pp (−5,43 s.d. −4,76) |
| S3: Migrasi ke paket kontrak | 9,19% | −6,52 pp (−6,67 s.d. −5,67) |
| S4: Gabungan S1 + S2 | 10,64% | −5,07 pp (−5,49 s.d. −4,80) |

![Simulasi intervensi pada SCM](figures/simulasi_intervensi.png)

Urutan S1 dan S3 bergantung pada bentuk model. Menurut SCM, migrasi ke kontrak (S3) memberi penurunan terbesar. Menurut estimator linear, urutannya terbalik: S1 −8,0 pp dan S3 −2,1 pp. Hanya S2 yang konsisten pada kedua estimator, yaitu sekitar −5 pp.

**Validasi.** SCM meniru tingkat churn data dengan baik (15,10% dibanding 15,71%), dan ke-12 uji refutasi DoWhy lolos.

## Isi repositori

| Berkas | Isi |
| --- | --- |
| `Notebook_Kelompok13_CausalNest_SCM.ipynb` | Notebook lengkap beserta output eksekusi |
| `requirements.txt` | Paket Python yang dipakai |
| `figures/` | Gambar utama dari output notebook yang dipakai di README |

## Data

Dataset Iranian Churn (UCI Machine Learning Repository, https://doi.org/10.24432/C5JW3Z, lisensi CC BY 4.0). Notebook mengunduh otomatis berkas `baseline.csv` dari repositori benchmark penulis paper (https://github.com/gfviegas/itcp-causal-benchmark) ke folder `data/`.

## Cara menjalankan

Cara paling mudah adalah Google Colab: klik tombol **Open In Colab** di atas, lalu jalankan semua sel. Di Colab, paket Python dan paket R (untuk PC, GS, IAMB, dan CCDr) dipasang otomatis.

Di komputer sendiri: pasang R, lalu ubah `INSTALL_PACKAGES` dan `INSTALL_R_PACKAGES` menjadi `True` pada sel instalasi, atau pasang paket dari `requirements.txt` secara manual. Causal-Nest dipasang dengan `pip install --no-deps git+https://github.com/gfviegas/causal-nest.git`.

Eksekusi penuh memerlukan sekitar 45 menit pada dua CPU tanpa GPU, 30 menit di antaranya untuk menunggu SAM dan CGNN mencapai batas waktu. Benih acak tetap (42), dan semua tabel, gambar, serta graf (GML) disimpan ke folder `hasil/`.

## Referensi utama

- de Oliveira, G. F. V., Silva, F. A., & Mendes, M. H. S. (2026). Causal-Nest: A framework for automated causal discovery and inference. *Knowledge-Based Systems, 343*, 116005.
- Blöbaum, P., dkk. (2024). DoWhy-GCM: An extension of DoWhy for causal inference in graphical causal models. *Journal of Machine Learning Research, 25*(147), 1–7.
