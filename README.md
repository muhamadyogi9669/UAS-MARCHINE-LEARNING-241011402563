# UAS-MARCHINE-LEARNING-241011402563
# UAS Machine Learning

- **Nama:** Muhamad Yogi
- **NIM:** 241011402563
- **Kelas:** REG B / TPLM 005 / V.120
- **RANDOM_STATE:** 63

## Daftar File
- `tugas_UAS.ipynb` — Notebook lengkap beserta output dan analisis (Bagian A, B, C, D, dan Bonus)
- `Kopi_Data.csv` — Dataset pelanggan kedai kopi (Bagian A)
- `Smartphone_Data.csv` — Dataset spesifikasi smartphone (Bagian B)
- `Maze_Map.csv` — Peta labirin 7×9 (Bagian C)

## Ringkasan Hasil

### Bagian A – K-Means Clustering (`Kopi_Data.csv`)
- **Jumlah data:** 120 pelanggan (`Kunjungan`, `Belanja`)
- **K terpilih:** **4** (Elbow Method & Silhouette Score sepakat di K = 4)
- **Inertia (K = 4):** 23,6910
- **Silhouette Score (K = 4):** 0,6325
- **Profil Cluster:**
  - Cluster 0 (24 pelanggan): Pelanggan Premium / Big Spender (rata-rata Kunjungan **10,33** | Belanja **121,79**)
  - Cluster 1 (31 pelanggan): Pelanggan Loyal Andalan (rata-rata Kunjungan **13,87** | Belanja **75,81**)
  - Cluster 2 (30 pelanggan): Pelanggan Kasual / Jarang Datang (rata-rata Kunjungan **4,47** | Belanja **47,37**)
  - Cluster 3 (35 pelanggan): Pelanggan Harian Hemat (rata-rata Kunjungan **21,80** | Belanja **27,91**)
- **Pelanggan baru paling meragukan:** **P5** (perbatasan Cluster 0 & Cluster 1, selisih dua jarak terdekat hanya **0,1689**)

### Bagian B – PCA + K-Means (`Smartphone_Data.csv`)
- **Jumlah data:** 120 smartphone, 7 fitur → direduksi ke 2 komponen (`PC1`, `PC2`)
- **Explained Variance Ratio:** PC1 = **44,52%** (kelas performa & harga), PC2 = **34,43%** (ukuran fisik & daya)
- **Total variansi 2 komponen:** **78,95%** (minimal 80% butuh 3 komponen = **85,81%**)
- **K terpilih:** **4** (Inertia PCA = **57,9853**, Silhouette Score = **0,7091**)
- **Konsistensi PCA (2D) vs Tanpa PCA (7D):** **117/120 (97,5%) sama**, hanya **3** berbeda
- **Segmen Smartphone:** Flagship / Kamera Premium (C0, 27), Entry-Level / Budget (C1, 30), Mid-Range Compact (C2, 33), Gaming / Baterai Jumbo (C3, 30)
- **Prediksi smartphone baru:** H1 → C1, H2 → C0, H3 → C3, H4 → C2

### Bagian C – Q-Learning (`Maze_Map.csv`)
- **Ukuran labirin:** 7×9 (63 sel), lumpur `M` di `(3, 1)`
- **Perbandingan jalur manual (`M = -10`):**
  - Melewati lumpur: 8 langkah, total reward **+4**
  - Menghindari lumpur: **10 langkah**, total reward **+11**
- **Jalur optimal hasil Q-Learning:** `(0,0) → (1,0) → (2,0) → (2,1) → (2,2) → (3,2) → (4,2) → (4,1) → (4,0) → (5,0) → (6,0)` (menghindari lumpur, reward **+11**)
- **Rata-rata total reward training:** 50 episode pertama = **−50,18** → 50 episode terakhir = **+8,80**
- **Titik impas reward lumpur:** **`-3`** (kedua jalur bernilai sama: **+11**)

### Bonus – Perbandingan dengan `scikit-learn`
- Hasil implementasi manual (NumPy) untuk `StandardScaler`, `KMeans`, `PCA`, dan `silhouette_score` konsisten dan sangat identik dengan `scikit-learn`. Perbedaan minor hanya berasal dari metode inisialisasi (`k-means++` vs acak murni) dan kemungkinan *sign flip* (+/-) pada *loading* PCA.

## Kesimpulan
Seluruh metode berhasil diimplementasikan dari nol dan dievaluasi dengan baik: *feature scaling* sangat penting untuk K-Means dan PCA, reduksi dimensi PCA 2D mampu mempertahankan 97,5% struktur *cluster* smartphone, dan desain *reward* serta pemilihan *hyperparameter* (`alpha`, `epsilon_decay`) terbukti menentukan keberhasilan *agent* Q-Learning dalam menemukan jalur optimal.

