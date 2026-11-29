<div align="center">

# ✦ DIAGRAM ACTIVITY  ✦

<img src="https://img.shields.io/badge/SPRINT%202-ACTIVITY%20DIAGRAM-7B4B94?style=for-the-badge">
<img src="https://img.shields.io/badge/KELOMPOK%207-INFORMATIKA%20UNSAM-C9A0DC?style=for-the-badge">
<img src="https://img.shields.io/badge/SIM%20KOS-WEB%20APP-D6A84F?style=for-the-badge">

*Alur Aktivitas Login, Tagihan, Pembayaran, dan Validasi Status Lunas*

</div>

---

## 🟣  DIAGRAM ALUR AKTIVITAS

```mermaid
---
config:
  theme: base
  themeVariables:
    primaryColor: "#F6EFFB"
    primaryTextColor: "#3B1E4E"
    primaryBorderColor: "#7B4B94"
    lineColor: "#7B4B94"
    secondaryColor: "#FDF7E7"
    tertiaryColor: "#EFE4F7"
---
flowchart TD
    A([Mulai]) --> B[Pengguna Membuka Sistem]
    B --> C[Memasukkan Username dan Password]
    C --> D{Login Berhasil?}

    D -->|Tidak| E[Tampilkan Pesan Kesalahan]
    E --> C

    D -->|Ya| F[Masuk ke Dashboard]
    F --> G[Memilih Menu Tagihan]
    G --> H[Melihat Tagihan Kos]
    H --> I[Melakukan Pembayaran]
    I --> J[Mengirim Bukti Pembayaran]
    J --> K[Admin Memeriksa Pembayaran]
    K --> L{Pembayaran Valid?}

    L -->|Tidak| M[Admin Menolak Pembayaran]
    M --> I

    L -->|Ya| N[Admin Mengonfirmasi Pembayaran]
    N --> O[Sistem Memperbarui Status Pembayaran]
    O --> P[Penghuni Melihat Status Lunas]
    P --> Q([Selesai])

## 🟣 PENJELASAN DIAGRAM ACTIVITY (SPRINT 2)

Diagram Activity ini menggambarkan alur kerja (*workflow*) proses login, pengecekan tagihan, pengiriman bukti pembayaran, hingga validasi status lunas pada **Sistem Informasi Manajemen Kos**.

### 🔹 01. Ringkasan Alur per Fase

| Fase | Pelaku / Komponen | Ringkasan Proses |
| :--- | :--- | :--- |
| **Autentikasi** | Penghuni & Sistem | Penghuni membuka sistem, mengisi *username* dan *password*, lalu sistem memvalidasi akun sebelum masuk ke **Dashboard**. |
| **Transaksi Tagihan** | Penghuni | Penghuni memilih menu **Tagihan**, melihat tagihan kos, melakukan pembayaran, dan mengirimkan bukti pembayaran. |
| **Verifikasi & Pelunasan** | Admin & Sistem | Admin memeriksa bukti pembayaran; jika valid dikonfirmasi dan sistem mengubah status menjadi **Lunas** hingga **Selesai**. |

---

### 🔸 02. Titik Keputusan (*Decision Node*)

* **Login Berhasil?**
  * **Tidak:** Sistem menampilkan pesan kesalahan dan mengarahkan penghuni kembali mengisi *username* dan *password*.
  * **Ya:** Penghuni masuk ke halaman **Dashboard**.
* **Pembayaran Valid?**
  * **Tidak:** Admin menolak pembayaran dan penghuni kembali melakukan pembayaran.
  * **Ya:** Admin mengonfirmasi pembayaran, sistem memperbarui status pembayaran, lalu penghuni melihat status **Lunas** hingga proses **Selesai**.

---

### 🟡 03. Rincian Urutan Langkah

1. Proses dimulai (**Mulai**) saat penghuni membuka sistem dan memasukkan *username* serta *password*.
2. Sistem mengevaluasi hasil login; jika gagal muncul pesan kesalahan dan kembali ke input kredensial, sedangkan jika berhasil masuk ke **Dashboard**.
3. Penghuni memilih menu **Tagihan**, melihat tagihan kos, melakukan pembayaran, dan mengirim bukti pembayaran.
4. Admin memeriksa bukti pembayaran; jika tidak valid maka ditolak dan kembali ke tahap pembayaran, sedangkan jika valid maka dikonfirmasi.
5. Sistem memperbarui status pembayaran, penghuni melihat status **Lunas**, dan alur berakhir (**Selesai**).

> **✦ Catatan:** Penjelasan ini disusun untuk mendokumentasikan alur aktivitas pembayaran beserta percabangan validasi login dan bukti transfer pada Sprint 2.
