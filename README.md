# Sistem Klasifikasi Risiko PM2.5 Kendari & Rekomendasi Jalur BFS

Proyek Kecerdasan Buatan untuk memetakan tingkat risiko kualitas udara ($\text{PM}_{2.5}$) di Kota Kendari menggunakan perbandingan model **SVM (RBF)** dan **Multilayer Perceptron (MLP)**, lalu menentukan urutan langkah mitigasi terpendek memakai algoritma **Breadth-First Search (BFS)**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kia15s/klasifikasi-pm25-kendari-bfs/blob/main/KB_Prediksi_PM25_Kendari.ipynb)

---

### Cara Menjalankan Simulasi
1. Klik tombol **Open in Colab** di atas.
2. Pada menu Google Colab, pilih **Runtime > Run all** agar seluruh proses pelatihan model hingga antarmuka simulasi berjalan.
3. Masukkan parameter kondisi cuaca, waktu, serta profil pengguna pada antarmuka yang muncul di bagian bawah *notebook*.

### Struktur Berkas
| Nama Berkas | Keterangan |
| :--- | :--- |
| `KB_Prediksi_PM25_Kendari.ipynb` | *Notebook* utama berisi prapemrosesan, pelatihan & evaluasi model, graf BFS, serta simulasi. |
| `cuaca_kendari.xlsx` | Data historis parameter cuaca Kota Kendari. |
| `pm25_kendari_90hari.xlsx` | Data historis konsentrasi $\text{PM}_{2.5}$ Kota Kendari. |

### Gambaran Teknis Singkat
- **Klasifikasi Risiko:** Memproses 20 fitur cuaca dan waktu untuk membagi kondisi udara ke dalam 3 tingkat risiko (`Baik`, `Sedang`, `Tidak Sehat`). **SVM-RBF** dipilih untuk demo karena lebih peka menangkap kelas transisi `Sedang` (recall 53,73%) dibanding **MLP** (recall 7,46%), meski akurasi total MLP lebih tinggi (73,15%).
- **Penelusuran Rute BFS:** Ketika risiko tinggi terdeteksi pada kelompok rentan, sistem menelusuri graf keadaan untuk menyusun jalur tindakan penanganan terpendek dalam 2 langkah.
