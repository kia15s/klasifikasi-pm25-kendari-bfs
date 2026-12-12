# Klasifikasi Risiko Kualitas Udara PM2.5 Kota Kendari & Penelusuran Jalur BFS

Repositori ini berisi *notebook* dan dataset untuk mengklasifikasikan tingkat risiko kualitas udara $\text{PM}_{2.5}$ di Kota Kendari menggunakan **SVM (RBF)** dan **Multilayer Perceptron (MLP)**, serta menelusuri jalur tindakan penanganan terpendek menggunakan **Breadth-First Search (BFS)**.

## Jalankan di Google Colab
Klik tombol di bawah untuk membuka *notebook* langsung di Google Colab, lalu pilih **Runtime > Run all**:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kia15s/klasifikasi-pm25-kendari-bfs/blob/main/KB_Prediksi_PM25_Kendari.ipynb)

## Isi Repositori
- `KB_Prediksi_PM25_Kendari.ipynb` — Alur pengolahan data, pelatihan & evaluasi model (SVM-RBF dan MLP), penelusuran jalur BFS, serta antarmuka simulasi.
- `cuaca_kendari.xlsx` — Dataset data cuaca Kota Kendari.
- `pm25_kendari_90hari.xlsx` — Dataset $\text{PM}_{2.5}$ Kota Kendari.
