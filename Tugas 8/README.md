# Tugas 8 — Missing Value, Encoding, dan Scaling

Folder ini berisi notebook preprocessing dataset transaksi Point of Sale (POS) periode 2024–2025. Tujuannya adalah menyiapkan data agar seluruh fitur dapat digunakan dalam proses analisis atau pemodelan.

## Isi Folder

- `Tugas_MissingValue_Encoding_Scaling_Pos.ipynb` — notebook pengerjaan preprocessing data.
- `hasil/data_siap_model.csv` — file hasil yang akan dibuat setelah seluruh sel notebook dijalankan.

## Tahapan Pengerjaan

1. **Membaca dan memeriksa data** — membaca dataset sebagai teks dan memeriksa jumlah missing value.
2. **Membersihkan data** — menghapus duplikat, menyeragamkan format harga dan tanggal, merapikan kategori, serta menangani nilai jumlah yang tidak wajar.
3. **Mengisi missing value** — mengisi kode kasir yang kosong dengan label `K_UNKNOWN`.
4. **Encoding** — One-Hot Encoding untuk `status` dan `kode_gerai`, serta Frequency Encoding untuk `kode_kasir` dan `kode_produk`.
5. **Scaling** — menerapkan StandardScaler pada tujuh fitur numerik.
6. **Pengecekan dan penyimpanan** — memeriksa nilai kosong, tipe data, ukuran data, lalu menyimpan hasil ke CSV.

## Hasil yang Diharapkan

Berdasarkan keterangan pada notebook, data akhir berukuran **4.988 baris dan 22 kolom**, tanpa missing value dan tanpa kolom fitur bertipe teks.

File hasil disimpan otomatis pada folder `hasil` di dalam Tugas 8. Folder dan file CSV akan terbentuk setelah notebook dijalankan.

## Cara Menjalankan

1. Pastikan Python 3 sudah terpasang.
2. Pastikan dataset `paket_a_transaksi_pos_2024_2025.csv` berada di direktori utama repository.
3. Buka terminal pada direktori utama repository dan instal dependensi:

   ```bash
   pip install -r requirements.txt
   ```

4. Jalankan Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Buka notebook pada folder `Tugas 8` dan jalankan seluruh sel secara berurutan.

Notebook mendukung pencarian dataset dari direktori utama repository maupun satu tingkat di atas folder Tugas 8.

## Library yang Digunakan

- pandas
- scikit-learn (`StandardScaler`)
- pathlib (library bawaan Python)
