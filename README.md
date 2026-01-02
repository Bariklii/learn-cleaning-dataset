# 🧹 Notebook Pembersihan Data – Dataset Perusahaan (9 Langkah)

> **Tujuan**: Notebook ini adalah **template profesional dan reusable** untuk membersihkan data dunia nyata (real company data) menggunakan Python (Pandas).
>
> **Mindset**: Data Scientist — tidak hanya membersihkan nilai, tapi juga memastikan **logika, konsistensi, dan konteks bisnis**.

---

## 0️⃣ Pendahuluan

**Tujuan utama:**

* Memahami struktur dataset
* Mengidentifikasi masalah umum pada data perusahaan
* Menerapkan langkah cleaning yang terstruktur dan bisa dijelaskan

**Library yang digunakan:**

* pandas
* numpy
* matplotlib / seaborn (opsional)

---

## 1️⃣ Setup Project & Gambaran Dataset

**Checklist:**

* Load dataset
* Cek ukuran data (baris × kolom)
* Lihat beberapa baris awal & akhir
* Cek tipe data setiap kolom

**Pertanyaan penting:**

* 1 baris data merepresentasikan apa?
* Unit analisisnya apa? (campaign, karyawan, transaksi, dll)

---

## 2️⃣ Membersihkan Header & Nama Kolom

**Masalah umum:**

* Huruf besar/kecil tidak konsisten
* Ada spasi di nama kolom
* Karakter spesial

**Standar yang digunakan:**

* huruf kecil (lowercase)
* snake_case
* nama kolom jelas & bermakna

**Hasil:**

* Nama kolom rapi dan mudah dipakai di kode

---

## 3️⃣ Membersihkan & Memformat Kolom Numerik (contoh: `spend`)

**Masalah yang sering ditemukan:**

* Simbol mata uang ($, Rp)
* Koma sebagai pemisah ribuan
* Tersimpan sebagai string

**Langkah:**

* Hapus karakter non-angka
* Konversi ke tipe numerik
* Validasi hasil konversi

**Validasi:**

* Bandingkan nilai sebelum vs sesudah cleaning

---

## 4️⃣ Memperbaiki Typo pada Data Kategorikal (contoh: `channel`)

**Masalah umum:**

* Salah ejaan
* Perbedaan kapitalisasi
* Spasi berlebih

**Pendekatan:**

* Normalisasi teks (lowercase, strip)
* Mapping typo ke kategori standar

**Tujuan:**

* Mengurangi noise pada kategori

---

## 5️⃣ Menangani Nilai Boolean Campuran (contoh: `active`)

**Masalah:**

* yes / no
* TRUE / FALSE
* 1 / 0
* y / n

**Solusi:**

* Standarisasi menjadi Boolean (`True` / `False`)

**Kenapa penting:**

* Mencegah error logika saat analisis & modeling

---

## 6️⃣ Mengonversi Kolom Tanggal ke Format yang Benar

**Masalah umum:**

* Tanggal masih berbentuk string
* Format tanggal campur-campur
* Ada tanggal tidak valid

**Langkah:**

* Gunakan `to_datetime`
* Tangani error parsing

**Pengecekan:**

* Tanggal minimum & maksimum
* Nilai yang hilang

---

## 7️⃣ Pengecekan Integritas Data (Logika Numerik)

**Contoh aturan:**

* `clicks` ≤ `impressions`

**Metode:**

* Buat logical mask
* Investigasi data yang melanggar aturan

**Opsi keputusan:**

* Diperbaiki
* Dibatasi (cap)
* Ditandai (flag)
* Dihapus

---

## 8️⃣ Pengecekan Logika Waktu (Temporal Logic)

**Contoh aturan:**

* `start_date` ≤ `end_date`

**Pendekatan:**

* Deteksi timeline yang tidak masuk akal
* Tentukan strategi perbaikan

**Mindset:**

* Logika bisnis lebih penting daripada sekadar kode

---

## 9️⃣ Menangani Outlier (Winsorizing)

**Metode:**

* Deteksi outlier berbasis IQR
* Winsorizing (bukan menghapus data)

**Alasan:**

* Informasi tetap terjaga
* Mengurangi distorsi nilai ekstrem

**Validasi:**

* Bandingkan distribusi sebelum vs sesudah

---

## 🔟 Ekstraksi Fitur (Opsional)

**Contoh:**

* Ambil region dari nama campaign
* Ambil bulan/tahun dari tanggal

**Tujuan:**

* Menambah nilai analisis

---

## ✅ Ringkasan Kualitas Data Akhir

**Checklist akhir:**

* Tidak ada missing value penting
* Logika data konsisten
* Siap untuk EDA / Modeling

**Output:**

* Dataset bersih
* Langkah cleaning terdokumentasi
* Notebook reproducible

---

## 🧠 Catatan Penutup

> "Data cleaning yang baik sering tidak terlihat, tapi data cleaning yang buruk bisa merusak segalanya."

Template ini mencerminkan **praktik industri nyata**, bukan hanya teori.

---

📌 *Bisa digunakan ulang untuk data marketing, HR, finance, dan operasional.*

