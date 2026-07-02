## PRD - WA Ledger

## Sistem Hutang & Piutang UMKM Berbasis WhatsApp

## 1. Latar Belakang

Sebagian besar UMKM di Indonesia masih mencatat hutang dan piutang menggunakan buku tulis, chat WhatsApp, atau bahkan hanya mengandalkan ingatan.

Akibatnya sering terjadi:

* Lupa siapa yang memiliki hutang.
* Lupa kapan jatuh tempo pembayaran.
* Kesulitan mengetahui total piutang yang belum dibayar.
* Kesulitan mengingat hutang ke supplier.
* Hubungan dengan pelanggan menjadi tidak nyaman karena harus menagih secara manual.

WA Ledger hadir untuk menyelesaikan masalah tersebut menggunakan WhatsApp sebagai antarmuka utama sehingga pengguna tidak perlu belajar aplikasi baru.

---

# 2. Target Pengguna

### Primary User

* Warung sembako
* Toko bangunan
* Toko kelontong
* Konter HP
* Toko pertanian
* Pedagang grosir
* Supplier kecil
* UMKM makanan
* Bengkel

### Secondary User

* Sales lapangan
* Distributor
* Agen sembako
* Reseller

---

# 3. Value Proposition

"Hanya lewat WhatsApp, semua hutang dan piutang tercatat otomatis."

Pemilik usaha cukup mengirim pesan seperti:

```
utang 500000 ke PT Sumber Makmur jatuh tempo 10 Juli
```

atau

```
piutang 250000 atas nama Budi jatuh tempo 5 hari
```

Sistem akan langsung mencatat transaksi.

---

# 4. Fitur Utama

## 4.1 Pencatatan Hutang via WhatsApp

Contoh:

```
utang 2 juta ke Pak Joko jatuh tempo 30 hari
```

Output:

```
✅ Hutang berhasil dicatat

Nominal : Rp2.000.000
Kepada : Pak Joko
Jatuh tempo : 1 Agustus 2026
```

---

## 4.2 Pencatatan Piutang via WhatsApp

Contoh:

```
piutang 350 ribu ke Budi
```

Output:

```
✅ Piutang berhasil dicatat

Pelanggan : Budi
Nominal : Rp350.000
Status : Belum Dibayar
```

---

## 4.3 Reminder Otomatis

3 hari sebelum jatuh tempo:

```
⚠️ Piutang Budi sebesar Rp350.000 akan jatuh tempo dalam 3 hari.
```

Untuk hutang:

```
⚠️ Hutang kepada Supplier Makmur sebesar Rp2.500.000 jatuh tempo besok.
```

---

## 4.4 Auto Follow Up ke Pelanggan

Pemilik usaha dapat mengaktifkan:

```
followup aktif
```

Maka sistem otomatis mengirim:

```
Halo Pak Budi,
Kami ingin mengingatkan bahwa terdapat tagihan sebesar Rp350.000 yang jatuh tempo hari ini.

Terima kasih.
```

---

## 4.5 Dashboard Ringkas

Menampilkan:

* Total Piutang Aktif
* Total Hutang Aktif
* Jatuh Tempo Minggu Ini
* Piutang Macet
* Hutang Terlambat

---

## 4.6 Status Pembayaran

Status:

* Belum Bayar
* Sebagian
* Lunas
* Telat Bayar

---

## 4.7 Pembayaran Sebagian

Contoh:

```
bayar budi 100000
```

Output:

```
Piutang Budi berhasil diperbarui.

Total : Rp500.000
Sudah Dibayar : Rp100.000
Sisa : Rp400.000
```

---

## 4.8 Laporan Bulanan

Contoh:

```
laporan bulan ini
```

Output:

```
Piutang : Rp12.500.000
Hutang : Rp8.000.000
Lunas : Rp5.000.000
Belum Lunas : Rp7.500.000
```

---

## 4.9 Ranking Pelanggan

Menampilkan:

* Pelanggan paling sering berhutang.
* Pelanggan paling cepat membayar.
* Pelanggan paling sering terlambat.

---

## 4.10 Export Data

Format:

* Excel
* CSV
* PDF

---

# 5. Fitur Premium

## Multi User

Kasir dapat mencatat transaksi dari nomor WhatsApp masing-masing.

## Multi Cabang

Data dipisahkan berdasarkan cabang toko.

## Approval

Kasir membuat hutang besar harus disetujui pemilik toko.

## Analitik

* Rata-rata umur piutang.
* Rasio pembayaran pelanggan.
* Prediksi cashflow bulan depan.

---

# 6. Integrasi WhatsApp

Menggunakan Evolution API sebagai WhatsApp Gateway.

Flow:

```
Pelanggan/Pemilik
        ↓
WhatsApp
        ↓
Evolution API
        ↓
Backend
        ↓
Database
```

---

# 7. Struktur Database

## Customer

* id
* nama
* nomor_whatsapp

## Debt

* id
* customer_id
* amount
* due_date
* status

## Payment

* id
* debt_id
* amount
* payment_date

## Supplier

* id
* nama
* nomor_whatsapp

## ExpenseDebt

* id
* supplier_id
* amount
* due_date
* status

---

# 8. Model Monetisasi

## Paket Gratis

* Maksimal 50 transaksi per bulan.
* 1 nomor WhatsApp.
* Reminder manual.

## Starter

Rp49.000/bulan

* 500 transaksi.
* Reminder otomatis.

## Business

Rp99.000/bulan

* Unlimited transaksi.
* Auto follow-up.
* Export laporan.

## Pro

Rp199.000/bulan

* Multi user.
* Multi cabang.
* Analitik lengkap.

---

# 9. MVP Scope

Versi pertama hanya memiliki:

* Tambah hutang
* Tambah piutang
* Reminder otomatis
* Dashboard sederhana
* Pembayaran sebagian
* Laporan bulanan
* Integrasi WhatsApp

Target waktu pengembangan:
4-6 minggu untuk 1 developer fullstack.
