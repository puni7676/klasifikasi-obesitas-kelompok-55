# Klasifikasi Tingkat Risiko Obesitas Berdasarkan Kebiasaan Makan dan Aktivitas Fisik

**Final Project Data Science – Kelompok 55**  
Program Studi Informatika, UPN “Veteran” Yogyakarta, 2026  
Dosen pengampu: Dhimas Arief Dharmawan

## Deskripsi
Proyek ini membandingkan algoritma klasifikasi untuk mengelompokkan tujuh kategori status berat badan berdasarkan kebiasaan makan, aktivitas fisik, dan profil individu, tanpa memasukkan Height dan Weight sebagai fitur model utama. Analisis mengikuti tahapan CRISP-DM: Business Understanding, Data Understanding, Data Preparation, Modeling, Evaluation, dan kesimpulan.

## Isi repository
| File | Keterangan |
| --- | --- |
| `README.md` | Deskripsi, petunjuk menjalankan, dan atribusi dataset |
| `Data Science_Kelompok 55_Obesitas.ipynb` | Notebook asli kelompok, lengkap dengan kode, analisis, dan output |
| `Obesity_prediction.csv` | Dataset yang digunakan dalam notebook |
| `requirements.txt` | Daftar pustaka Python yang diperlukan |

## Cara menjalankan di Google Colab
1. Unduh notebook (.ipynb) dan dataset CSV dari repository ini (atau gunakan tombol Code → Download ZIP, lalu ekstrak).
2. Buka https://colab.research.google.com/ dan pilih Upload notebook.
3. Unggah `Data Science_Kelompok 55_Obesitas.ipynb`.
4. Buka menu Files di sebelah kiri, unggah `Obesity_prediction.csv` ke direktori kerja Colab (biasanya `/content`). Pertahankan nama file persis seperti yang digunakan kode.
5. Jika ada pustaka yang belum tersedia, instal pustaka yang diperlukan dari requirements.txt (atau unggah requirements.txt dan jalankan `%pip install -r requirements.txt` di sel terpisah).
6. Pilih Runtime → Run all. Tunggu hingga seluruh sel selesai. Notebook memperkirakan waktu sekitar 10 menit; durasi bergantung pada perangkat.
7. Periksa output EDA, tuning, tabel metrik, confusion matrix, fairness, dan kesimpulan.

## Cara menjalankan secara lokal
Disarankan menggunakan Python 3.12. Buat lingkungan virtual, lalu dari direktori repository jalankan:
```bash
python -m venv .venv
```
Aktifkan lingkungan: Windows PowerShell: `.venv\Scripts\Activate.ps1`; macOS/Linux: `source .venv/bin/activate`.
```bash
python -m pip install -r requirements.txt
python -m jupyter notebook
```
Buka notebook, kemudian jalankan semua sel. Pastikan CSV berada di direktori yang sama dengan notebook. Notebook menggunakan random_state 42. Output tersimpan di notebook; versi pustaka atau lingkungan berbeda dapat menghasilkan sedikit variasi.

## Ringkasan hasil (output notebook asli)
- Data awal: 2.111 observasi, 17 kolom; data setelah penghapusan 24 duplikat: 2.087 observasi.
- Fitur model: 12; target: 7 kelas; data latih/uji: 1.669/418.
- Pembanding: baseline kelas mayoritas, Logistic Regression, KNN, Decision Tree, Random Forest, dan Gradient Boosting.
- Model terpilih: Random Forest (200 pohon, max_depth=12, max_features=sqrt, min_samples_leaf=1).
- Accuracy test: 77,75%; macro F1 test: 0,7689; macro F1 CV: 0,7930; 325 prediksi benar dan 93 salah.
- Recall gabungan kelas obesitas di test: 0,9179. Gap macro-recall gender test: 9,1 poin; gap recall keseluruhan: 13,0 poin.
- Target CV tercapai secara marginal; accuracy dan macro F1 hold-out masih di bawah target evaluasi yang dipakai untuk perbandingan.
- Hasil ini merupakan output yang sudah tersimpan pada notebook asli, bukan hasil eksekusi ulang saat menyusun README.

## Sumber dan lisensi dataset
Mendoza Palechor, F., & De la Hoz Manotas, A. (2019). *Estimation of Obesity Levels Based On Eating Habits and Physical Condition* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5H31Z

Dataset sumber menggunakan lisensi CC BY 4.0: https://creativecommons.org/licenses/by/4.0/. File CSV kelompok menggunakan nama kolom yang disederhanakan; notebook mendokumentasikan transformasi dan seleksi fitur. Mayoritas observasi sumber merupakan data sintetis. Pastikan asal file kelompok sesuai dengan atribusi tersebut.

## Batasan
Model mengklasifikasikan label status berat badan saat ini, bukan memprediksi kejadian obesitas pada masa depan. Model hanya ditujukan untuk pembelajaran, bukan diagnosis atau triase medis. Kinerja dapat dipengaruhi data sintetis, ketimpangan gender, profil identik lintas split, dan overfitting; validasi eksternal diperlukan.
