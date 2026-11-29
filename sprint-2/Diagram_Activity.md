<div align="center">

# ✦ DIAGRAM ACTIVITY — SPRINT 2 ✦

<img src="https://img.shields.io/badge/SPRINT%202-ACTIVITY%20DIAGRAM-7B4B94?style=for-the-badge">
<img src="https://img.shields.io/badge/KELOMPOK%207-INFORMATIKA%20UNSAM-C9A0DC?style=for-the-badge">
<img src="https://img.shields.io/badge/SIM%20KOS-WEB%20APP-D6A84F?style=for-the-badge">

*Alur Aktivitas Login, Tagihan, Pembayaran, dan Validasi Status Lunas*

</div>

---

## 🟣 01. DIAGRAM ALUR AKTIVITAS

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
