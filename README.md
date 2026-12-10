# Tugas UAS Machine Learning – K-Means, PCA, & Q-Learning

**Identitas Mahasiswa**
- **Nama** : Bulan Rahma Karnisya
- **NIM** : 241011400657
- **Kelas** : Reg B
- **Random State** : `57` (2 digit terakhir NIM)

---

## Ringkasan Hasil

### Bagian A – K-Means Clustering (`Kopi_Data.csv`)
- **K terpilih**: `4` (didukung oleh Elbow Method dan Silhouette Score tertinggi = `0.6325`, Inertia = `23.6910`).
- **Segmen Pelanggan**:
  - **Cluster 0 – Pelanggan Jarang & Hemat** (30 pelanggan, rata-rata 4.47 kunjungan/bulan, Rp 47.37 ribu)
  - **Cluster 1 – Pelanggan Reguler Seimbang** (31 pelanggan, rata-rata 13.87 kunjungan/bulan, Rp 75.81 ribu)
  - **Cluster 2 – Pelanggan Sultan / Royal** (24 pelanggan, rata-rata 10.33 kunjungan/bulan, Rp 121.79 ribu)
  - **Cluster 3 – Pelanggan Harian Hemat** (35 pelanggan, rata-rata 21.80 kunjungan/bulan, Rp 27.91 ribu)

### Bagian B – PCA + K-Means (`Smartphone_Data.csv`)
- **Explained Variance Ratio (2 komponen)**: PC1 = `44.52%`, PC2 = `34.43%` (total kumulatif = `78.95%`). Untuk mencapai minimal 80% dibutuhkan 3 komponen (`85.81%`).
- **K terpilih pada `X_pca`**: `4` (Silhouette Score = `0.7101`, Inertia = `57.9624`).
- **Perbandingan PCA (2D) vs 7 Fitur Asli**: Hanya `2 dari 120` smartphone (`1.67%`) yang berbeda cluster.
- **Segmen Smartphone**:
  - **Cluster 0**: Mid-Range Seimbang (32 HP)
  - **Cluster 1**: Gaming / Baterai Jumbo (30 HP)
  - **Cluster 2**: Flagship / Kamera Pro (28 HP)
  - **Cluster 3**: Entry-Level (Budget) (30 HP)

### Bagian C – Q-Learning (`Maze_Map.csv`)
- **Ukuran Labirin**: 7 × 9 dengan sel lumpur (`M`) di `(3, 1)` ber-reward `-10`.
- **Hasil Training (`alpha=0.1`, `gamma=0.9`, `epsilon_decay=0.99`, 500 episode)**:
  - Rata-rata reward 50 episode awal: `-42.28` → 50 episode akhir: `+9.24`.
  - **Jalur Optimal**: `10 langkah`, total reward = `+11` (**tidak melewati lumpur**).
- **Eksperimen Reward Lumpur**:
  - `-1` & `-2` → memilih jalur lewat lumpur (8 langkah, reward `13` & `12`).
  - `-5` & `-10` → memilih jalur memutar (10 langkah, reward `11`).
  - Titik imbang di reward `-3` (kedua jalur sama-sama bernilai `+11`).

### Bonus – Perbandingan dengan `scikit-learn`
- Hasil implementasi NumPy manual (`StandardScaler`, `KMeans`, `PCA`, dan `silhouette_score`) menghasilkan nilai inertia, silhouette score, explained variance ratio, loading, dan pengelompokan cluster yang **identik** dengan `scikit-learn`.
