# UAS Machine Learning

## Identitas Mahasiswa
- **Nama:** [siniar wati wau]
- **NIM:** 221011450523
- **Kelas:** Reguler B
- **Random State:** 23

## Ringkasan Hasil Pengerjaan

### A. K-Means Clustering – Data Kopi
- Jumlah data: 120.
- Jumlah cluster terbaik: K = 4.
- Nilai Silhouette tertinggi: 0,633.
- Hasil clustering membagi pelanggan menjadi empat kelompok berdasarkan kunjungan dan jumlah belanja.

### B. Principal Component Analysis (PCA) – Data Smartphone
- Jumlah data: 120 dengan 7 fitur.
- Dua komponen utama menjelaskan 78,95% variasi data.
- Tiga komponen utama diperlukan untuk mencapai minimal 80% variasi data.

### C. Q-Learning – Maze Map
- Q-Learning berhasil menemukan jalur menuju Goal.
- Jalur policy terbaik pada hasil pengujian terdiri dari 10 langkah.
- Total reward jalur policy: 11.
- Model menunjukkan peningkatan reward selama proses pembelajaran.

### D. Bonus
Dilakukan perbandingan implementasi K-Means dan PCA dengan scikit-learn sebagai pembanding.

## File Repository
- `tugas_UAS.ipynb` – Notebook pengerjaan UAS.
- `Kopi_Data.csv` – Dataset kopi.
- `Smartphone_Data.csv` – Dataset smartphone.
- `Maze_Map.csv` – Dataset peta maze.
- `README.md` – Dokumentasi pengerjaan.

## Kesimpulan
Pengerjaan UAS ini menerapkan metode K-Means Clustering, PCA, dan Q-Learning menggunakan Python. Hasilnya menunjukkan bahwa ketiga metode dapat digunakan untuk pengelompokan data, reduksi dimensi, dan pembelajaran pencarian jalur.
