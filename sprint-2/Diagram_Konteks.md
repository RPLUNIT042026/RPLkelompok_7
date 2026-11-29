<div align="center">

# ✦ DIAGRAM KONTEKS — SPRINT 2 ✦

<img src="https://img.shields.io/badge/SPRINT%202-CONTEXT%20DIAGRAM-7B4B94?style=for-the-badge">
<img src="https://img.shields.io/badge/KELOMPOK%207-INFORMATIKA%20UNSAM-C9A0DC?style=for-the-badge">
<img src="https://img.shields.io/badge/SIM%20KOS-WEB%20APP-D6A84F?style=for-the-badge">

*Batasan Sistem, Entitas Eksternal, dan Arus Data Utama*

</div>

---

## 🟣 01. DIAGRAM ALUR KONTEKS SISTEM

```mermaid
flowchart LR
    A[Admin]
    B[Pemilik Kos]
    C[Penghuni]
    S((Sistem Informasi Manajemen Kos))

    A -->|Login dan pengelolaan data| S
    S -->|Informasi data kos| A

    B -->|Data kamar dan pembayaran| S
    S -->|Laporan kamar dan pembayaran| B

    C -->|Data diri dan pembayaran| S
    S -->|Informasi kamar dan tagihan| C
```

---

## 🟣 02. PENJELASAN DIAGRAM KONTEKS

Diagram konteks menggambarkan hubungan antara Sistem Informasi Manajemen Kos dengan pihak-pihak yang berinteraksi dengan sistem. Terdapat tiga pihak utama, yaitu Admin, Pemilik Kos, dan Penghuni Kos.

- **Admin:** Bertugas mengelola data pengguna, kamar, penghuni, pembayaran, dan laporan.
- **Pemilik Kos:** Dapat melihat informasi kamar, penghuni, pembayaran, dan laporan kos.
- **Penghuni Kos:** Dapat melihat informasi kamar, tagihan, serta mengirimkan konfirmasi pembayaran.

Diagram ini menunjukkan hubungan antara pengguna dengan sistem serta membantu menjelaskan batasan dan fungsi utama sistem.

### 🔹 Matriks Arus Data per Entitas Eksternal

| Entitas Eksternal | Data Masuk ke Sistem (`→ S`) | Data Keluar dari Sistem (`S →`) | Peran Utama terhadap Sistem |
| :--- | :--- | :--- | :--- |
| **Admin** | Login dan pengelolaan data | Informasi data kos | Mengelola data operasional sistem serta memantau informasi data kos. |
| **Pemilik Kos** | Data kamar dan pembayaran | Laporan kamar dan pembayaran | Menyediakan/mengirimkan data kamar dan pembayaran serta menerima laporan kamar dan pembayaran. |
| **Penghuni** | Data diri dan pembayaran | Informasi kamar dan tagihan | Mengirimkan data diri dan pembayaran serta mengakses informasi kamar dan tagihan. |

### 🔸 Ringkasan Batasan & Fungsi Sistem

- **Pusat Sistem (`Sistem Informasi Manajemen Kos`):** Menjadi titik tengah pertukaran data dua arah antara **Admin**, **Pemilik Kos**, dan **Penghuni**.
- **Hak Akses & Interaksi:** Setiap entitas berinteraksi sesuai arus data yang terhubung langsung ke sistem tanpa saling terhubung langsung antar-entitas di luar sistem.
- **Kelengkapan Informasi:** Membantu memetakan input yang diterima sistem dan output yang dihasilkan sistem untuk tiap pengguna.

### 🟡 Rincian Alur Interaksi Utama

1. **Admin** melakukan login dan pengelolaan data ke dalam **Sistem Informasi Manajemen Kos**, lalu menerima informasi data kos dari sistem.
2. **Pemilik Kos** mengirimkan data kamar dan pembayaran ke sistem, serta memperoleh laporan kamar dan pembayaran dari sistem.
3. **Penghuni** mengirimkan data diri dan pembayaran ke sistem, serta melihat informasi kamar dan tagihan yang diberikan sistem.

---

<div align="center">

### ONE TEAM. ONE PROJECT. ONE VISION.

**KELOMPOK 7 • INFORMATIKA UNSAM • 2026**

</div>
