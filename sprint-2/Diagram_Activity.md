<div align="center">

<img src="logo.png" width="110">

# ✦ DIAGRAM ACTIVITY ✦

<img src="https://img.shields.io/badge/UML%20ACTIVITY-PAYMENT%20FLOW-7B4B94?style=for-the-badge">
<img src="https://img.shields.io/badge/SIM%20KOS-WEB%20APP-C9A0DC?style=for-the-badge">
<img src="https://img.shields.io/badge/KELOMPOK%207-INFORMATIKA%20UNSAM-D6A84F?style=for-the-badge">

<br>

*Alur Aktivitas Pengguna & Verifikasi Pembayaran Sewa Kos.*

<br><br>

<a href="README.md">⌂ HOME</a> •
<a href="PROJECT_PROFILE.md">PROJECT PROFILE</a> •
<a href="PROJECT_CHARTER.md">PROJECT CHARTER</a> •
<a href="TEAM_PROFILE.md">TEAM PROFILE →</a>

</div>

---

## 🟣 01. GAMBARAN UMUM ALUR AKTIVITAS

Diagram Activity ini memetakan alur kerja proses pembayaran sewa kos pada **Sistem Informasi Manajemen Kos**, mulai dari gerbang masuk (*login*) penghuni hingga konfirmasi status **Lunas** oleh sistem dan admin.

---

## 🟡 02. VISUALISASI DIAGRAM ACTIVITY

```mermaid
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
