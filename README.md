# Analisis Sinyal Akustik Kutu Beras

**Sinyal dan Sistem · Kelompok 3 · Universitas Sriwijaya**

Kami menguji apakah *spectral subtraction* dapat memperbaiki rasio sinyal terhadap derau (SNR) sambil mempertahankan deteksi event akustik. Analisis memakai rekaman USDA Bug Bytes dan dataset getaran USDA untuk pertanyaan terpisah tentang kepadatan.

## Tiga notebook dan metodologi

| Urutan | Notebook | Metodologi yang diterapkan |
| --- | --- | --- |
| 1 | [Kesiapan Data dan Praproses](Colab/Minggu1_Kesiapan_Data_dan_Praproses.ipynb) | Pemeriksaan WAV dan inventaris, normalisasi, resampling ke 16 kHz, filter Butterworth lolos tinggi 200 Hz, deteksi event berbasis RMS, dan ekstraksi fitur spektral. |
| 2 | [Eksperimen dan Uji Statistik](Colab/Minggu2_Eksperimen_dan_Uji_Statistik.ipynb) | Campuran berpasangan pada SNR −5, 0, 5, dan 10 dB. Empat metode dibandingkan pada 20 campuran per level. Uji H1–H3 mencakup Kruskal–Wallis dan Dunn–Holm, Wilcoxon dan Friedman, serta korelasi Spearman. |
| 3 | [Analisis, Laporan, dan Presentasi](Colab/Minggu3_Analisis_Laporan_dan_Presentasi.ipynb) | Membaca keluaran Minggu 1–2 untuk merangkum hipotesis, menampilkan grafik, dan menghasilkan laporan Word. |

RMS dihitung pada frame 10 ms dengan hop 5 ms. Ambang deteksi mengikuti median dan MAD berskala. Pada eksperimen, baseline adalah filter *highpass*. Tiga konfigurasi *spectral subtraction* memakai α 1, 1,5, dan 2 dengan *spectral floor* 0,01. Event acuan berasal dari detektor pada sinyal bersih. Parameter, versi pustaka, dan seed tersimpan di [metadata eksperimen](outputs/01_validasi/parameter_dan_versi.json).

## Cara menjalankan

**Google Colab.** Buka notebook dari [folder Drive proyek](https://drive.google.com/drive/folders/1_6DkM6ktDnaLi70yG2EX8kMhnQQ71XEt). Jalankan **Runtime → Run all** pada Minggu 1, kemudian Minggu 2, lalu Minggu 3. Izinkan *mount* Drive ketika diminta. Di Drive, masukan dan keluaran ada di `DATA DAN HASIL/data/` dan `DATA DAN HASIL/outputs/`. Salinan lokal GitHub juga mendukung subfolder `data/` dan `outputs/` di akar proyek. Jika lokasi Drive berbeda, sesuaikan `DEFAULT_DIR` pada cell **Lokasi proyek dan ekstraksi data**.

**Jupyter lokal.** Dari direktori repositori, instal dependensi dan buka JupyterLab.

```bash
python -m pip install jupyterlab numpy scipy pandas matplotlib python-docx
python -m jupyterlab .
```

Buka ketiga notebook di `Colab/` dan jalankan sesuai urutan. Minggu 1 akan mengekstrak ZIP WAV. Minggu 2 menyimpan CSV serta grafik pengujian. Minggu 3 membuat ulang laporan di `outputs/09_laporan/`. Hasil yang disertakan telah diperiksa melalui eksekusi Jupyter lokal dari folder kosong.

## Ringkasan hasil

| Hipotesis | Hasil |
| --- | --- |
| H1 | Distribusi RMS dan frekuensi dominan berbeda pada subset kategori A. Hasilnya bersifat eksploratoris karena event dari satu rekaman saling bergantung dan jenis sensor dapat berbaur dengan spesies. |
| H2 | Konfigurasi *spectral subtraction* yang diuji belum mencapai median kenaikan SNR ≥ 3 dB dan rata-rata recall ≥ 90% secara bersamaan pada kondisi utama. Baseline *highpass* mencapai recall **90,94%** pada SNR masukan 10 dB. |
| H3 | Jumlah getaran berkorelasi positif dengan kepadatan pada 159 rekaman USDA, dengan ρ = 0,351 dan p nominal < 0,001. Dataset kepadatan memakai gandum dan tidak mencakup *Sitophilus oryzae*. |

Bukti lengkap tersedia di [ringkasan hipotesis](outputs/08_ringkasan/ringkasan_hipotesis.md), [kriteria H2](outputs/06_uji_h2/kriteria_h2.csv), dan [arsip hasil](outputs/).

## Laporan dan presentasi

- [Laporan akhir Word](Laporan/Laporan_Kelompok3_Topik3.docx)
- [PowerPoint 15 slide](Presentasi/Presentasi_Minggu_3_Kelompok_3.pptx) dan [PDF cadangan](Presentasi/Presentasi_Minggu_3_Kelompok_3.pdf)
- [Naskah baca langsung (PDF)](Presentasi/Naskah_Presentasi_Minggu_3.pdf) dan [versi Word](Presentasi/Naskah_Presentasi_Minggu_3.docx), dengan panduan menjelaskan grafik, demo, dan tanya jawab setelah naskah
- [Data dan inventaris](data/)

Audio dan inventaris berasal dari [USDA Bug Bytes](https://doi.org/10.15482/USDA.ADC/1504600). CSV kepadatan, getaran, dan kamus kolom berasal dari [USDA Beetle Vibration Data](https://doi.org/10.15482/USDA.ADC/32663844.v1).
