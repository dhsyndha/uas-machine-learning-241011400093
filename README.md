# UAS Machine Learning

## Identitas Mahasiswa

-   **Nama:** Dhea Aisya Andhini
-   **NIM:** 241011400093
-   **Kelas:** Reg B /~~Reg C~~ (pilih salah satu)

## Ringkasan Hasil

Notebook `tugas_UAS.ipynb` berisi pengerjaan K-Means Clustering, PCA +
K-Means, Q-Learning, pemahaman konsep, dan bonus perbandingan dengan
scikit-learn.

Notebook dijalankan menggunakan `RANDOM_STATE = 93` sesuai dua digit
terakhir NIM.

### A. K-Means Clustering

-   Dataset: `Kopi_Data.csv`
-   Jumlah data: 120 pelanggan.
-   Fitur: Kunjungan dan Belanja.
-   K terpilih: **4**
-   Silhouette Score: **0,6325**
-   Inertia terbaik: **23,6910**

Hasil clustering membagi pelanggan menjadi empat kelompok berdasarkan
jumlah kunjungan dan rata-rata belanja.

### B. PCA + K-Means

-   Dataset: `Smartphone_Data.csv`
-   Jumlah data: 120 smartphone.
-   Jumlah fitur awal: 7.
-   Explained Variance PC1: **44,52%**
-   Explained Variance PC2: **34,43%**
-   Explained Variance kumulatif 2 komponen: **78,95%**
-   Explained Variance kumulatif 3 komponen: **85,81%**
-   Jumlah komponen untuk mencapai minimal 80%: **3 komponen**
-   Jumlah cluster: **4**

PCA digunakan untuk mengurangi dimensi data smartphone dengan tetap
mempertahankan sebagian besar informasi.

### C. Q-Learning

-   Dataset: `Maze_Map.csv`
-   Algoritma: Q-Learning.
-   Jumlah episode training: 500.
-   Reward lumpur: -10.
-   Alpha: 0,1.
-   Gamma: 0,9.
-   Epsilon awal: 1,0.
-   Epsilon decay: 0,99.

**Hasil training:** - Rata-rata reward 50 episode awal: **-43,12** -
Rata-rata reward 50 episode akhir: **8,44** - Jumlah langkah: **10** -
Total reward: **11** - Melewati lumpur: **Tidak**

Agent berhasil mempelajari jalur menuju tujuan tanpa melewati lumpur.

**Eksperimen reward lumpur:**

  Reward Lumpur     Langkah Melewati Lumpur     Total Reward
  --------------- --------- ----------------- --------------
  -1                      8 Ya                            13
  -2                      8 Ya                            12
  -5                     10 Tidak                         11
  -10                    10 Tidak                         11

Hasil menunjukkan bahwa nilai reward lumpur memengaruhi pemilihan jalur
oleh agent.

### D. Pemahaman Konsep

Membahas perbedaan supervised learning, unsupervised learning, dan
reinforcement learning, pemilihan jumlah cluster, PCA, exploration dan
exploitation, serta pemberian reward pada Q-Learning.

### E. Bonus Perbandingan dengan scikit-learn

-   Inertia K-Means: **23,6910**
-   Silhouette Score: **0,6325**
-   PCA dibandingkan berdasarkan Explained Variance.
-   Perbedaan tanda pada loading PCA dapat terjadi karena arah komponen
    utama tidak harus sama.

## File

File yang digunakan dalam pengerjaan: - `tugas_UAS.ipynb` -
`Kopi_Data.csv` - `Smartphone_Data.csv` - `Maze_Map.csv` - `README.md`

Jalankan notebook dari folder yang sama agar seluruh file CSV dapat
dibaca menggunakan path relatif.

## Kesimpulan

K-Means berhasil mengelompokkan pelanggan dan smartphone berdasarkan
karakteristik datanya. PCA berhasil mengurangi dimensi data dengan tetap
mempertahankan sebagian besar informasi. Q-Learning berhasil mempelajari
jalur menuju tujuan dan menunjukkan bahwa pengaturan reward serta
hyperparameter memengaruhi perilaku agent.
