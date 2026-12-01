# Analisis Kausal Churn Pelanggan Telekomunikasi: Perluasan Causal-Nest dengan Structural Causal Model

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

## Isi repositori

| Berkas | Isi |
| --- | --- |
| `Notebook_Kelompok13_CausalNest_SCM.ipynb` | Notebook lengkap beserta output eksekusi |
| `requirements.txt` | Paket Python yang dipakai |

## Data

Dataset Iranian Churn (UCI Machine Learning Repository, https://doi.org/10.24432/C5JW3Z, lisensi CC BY 4.0). Notebook mengunduh otomatis berkas `baseline.csv` dari repositori benchmark penulis paper (https://github.com/gfviegas/itcp-causal-benchmark) ke folder `data/`.

## Cara menjalankan

Cara paling mudah adalah Google Colab: buka notebook, lalu jalankan semua sel. Di Colab, paket Python dan paket R (untuk PC, GS, IAMB, dan CCDr) dipasang otomatis.

Di komputer sendiri: pasang R, lalu ubah `INSTALL_PACKAGES` dan `INSTALL_R_PACKAGES` menjadi `True` pada sel instalasi, atau pasang paket dari `requirements.txt` secara manual. Causal-Nest dipasang dengan `pip install --no-deps git+https://github.com/gfviegas/causal-nest.git`.

Eksekusi penuh memerlukan sekitar 45 menit pada dua CPU tanpa GPU, 30 menit di antaranya untuk menunggu SAM dan CGNN mencapai batas waktu. Benih acak tetap (42), dan semua tabel, gambar, serta graf (GML) disimpan ke folder `hasil/`.

## Referensi utama

- de Oliveira, G. F. V., Silva, F. A., & Mendes, M. H. S. (2026). Causal-Nest: A framework for automated causal discovery and inference. *Knowledge-Based Systems, 343*, 116005.
- Blöbaum, P., dkk. (2024). DoWhy-GCM: An extension of DoWhy for causal inference in graphical causal models. *Journal of Machine Learning Research, 25*(147), 1–7.
