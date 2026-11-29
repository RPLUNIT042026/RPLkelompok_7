<div align="center">

# ✦ DIAGRAM USE CASE — SPRINT 2 ✦

<img src="https://img.shields.io/badge/SPRINT%202-USE%20CASE%20DIAGRAM-7B4B94?style=for-the-badge">
<img src="https://img.shields.io/badge/KELOMPOK%207-INFORMATIKA%20UNSAM-C9A0DC?style=for-the-badge">
<img src="https://img.shields.io/badge/SIM%20KOS-WEB%20APP-D6A84F?style=for-the-badge">

*Interaksi Aktor (Admin, Pemilik Kos, Penghuni Kos) dengan Fungsi Utama Sistem*

</div>

---

## 🟣 01. DIAGRAM USE CASE SISTEM

```mermaid
flowchart LR
    Admin([Admin])
    Pemilik([Pemilik Kos])
    Penghuni([Penghuni Kos])

    subgraph Sistem["Sistem Informasi Manajemen Kos"]
        UC1([Login])
        UC2([Mengelola Data Pengguna])
        UC3([Mengelola Data Kamar])
        UC4([Mengelola Data Penghuni])
        UC5([Mengelola Pembayaran])
        UC6([Melihat Laporan])
        UC7([Melihat Informasi Kamar])
        UC8([Melihat Tagihan])
        UC9([Melakukan Konfirmasi Pembayaran])
        UC10([Mengelola Profil])
    end

    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC4
    Admin --> UC5
    Admin --> UC6

    Pemilik --> UC1
    Pemilik --> UC3
    Pemilik --> UC4
    Pemilik --> UC5
    Pemilik --> UC6

    Penghuni --> UC1
    Penghuni --> UC7
    Penghuni --> UC8
    Penghuni --> UC9
    Penghuni --> UC10
```

---

## 🟣 02. PENJELASAN DIAGRAM USE CASE

Diagram Use Case menggambarkan interaksi antara aktor dengan **Sistem Informasi Manajemen Kos**, serta memetakan fitur atau fungsionalitas utama (`UC1`–`UC10`) yang dapat diakses oleh masing-masing peran pengguna.

Terdapat tiga aktor utama dalam sistem:

- **Admin:** Mengakses login serta mengelola data pengguna, data kamar, data penghuni, pembayaran, dan melihat laporan.
- **Pemilik Kos:** Mengakses login serta mengelola/memantau data kamar, data penghuni, pembayaran, dan melihat laporan.
- **Penghuni Kos:** Mengakses login serta melihat informasi kamar, melihat tagihan, melakukan konfirmasi pembayaran, dan mengelola profil.

Diagram ini membantu memperjelas hak akses fungsional setiap aktor di dalam batasan **Sistem Informasi Manajemen Kos**.

### 🔹 Matriks Pemetaan Aktor & Use Case

| Kode | Nama Use Case | Admin | Pemilik Kos | Penghuni Kos | Ringkasan Fungsi |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **UC1** | **Login** | ✅ | ✅ | ✅ | Masuk ke dalam sistem menggunakan akun pengguna yang terdaftar. |
| **UC2** | **Mengelola Data Pengguna** | ✅ | — | — | Mengelola data akun pengguna di dalam sistem. |
| **UC3** | **Mengelola Data Kamar** | ✅ | ✅ | — | Mengelola informasi dan data kamar kos. |
| **UC4** | **Mengelola Data Penghuni** | ✅ | ✅ | — | Mengelola data penghuni kos. |
| **UC5** | **Mengelola Pembayaran** | ✅ | ✅ | — | Mengelola dan memantau data pembayaran kos. |
| **UC6** | **Melihat Laporan** | ✅ | ✅ | — | Melihat laporan yang tersedia pada sistem. |
| **UC7** | **Melihat Informasi Kamar** | — | — | ✅ | Melihat detail informasi kamar kos. |
| **UC8** | **Melihat Tagihan** | — | — | ✅ | Melihat tagihan pembayaran kos yang dimiliki. |
| **UC9** | **Melakukan Konfirmasi Pembayaran** | — | — | ✅ | Mengirimkan/melakukan konfirmasi pembayaran tagihan kos. |
| **UC10** | **Mengelola Profil** | — | — | ✅ | Mengelola informasi profil akun penghuni kos. |

### 🔸 Ringkasan Hak Akses per Aktor

- **Admin (`UC1`–`UC6`):** Memiliki akses penuh terhadap autentikasi (`Login`), administrasi pengguna (`Mengelola Data Pengguna`), pengelolaan operasional (`Mengelola Data Kamar`, `Mengelola Data Penghuni`, `Mengelola Pembayaran`), serta `Melihat Laporan`.
- **Pemilik Kos (`UC1`, `UC3`–`UC6`):** Dapat melakukan `Login`, `Mengelola Data Kamar`, `Mengelola Data Penghuni`, `Mengelola Pembayaran`, dan `Melihat Laporan` (tanpa `Mengelola Data Pengguna` pada diagram).
- **Penghuni Kos (`UC1`, `UC7`–`UC10`):** Dapat melakukan `Login`, `Melihat Informasi Kamar`, `Melihat Tagihan`, `Melakukan Konfirmasi Pembayaran`, dan `Mengelola Profil`.

### 🟡 Rincian Kelompok Use Case Sistem

1. **Akses & Akun (`UC1`, `UC10`, `UC2`):** Meliputi `Login` untuk seluruh aktor, `Mengelola Profil` bagi **Penghuni Kos**, dan `Mengelola Data Pengguna` bagi **Admin**.
2. **Data Kos & Operasional (`UC3`, `UC4`, `UC7`):** Meliputi `Mengelola Data Kamar` dan `Mengelola Data Penghuni` untuk **Admin** serta **Pemilik Kos**, sedangkan **Penghuni Kos** dapat `Melihat Informasi Kamar`.
3. **Tagihan, Pembayaran & Laporan (`UC8`, `UC9`, `UC5`, `UC6`):** **Penghuni Kos** dapat `Melihat Tagihan` dan `Melakukan Konfirmasi Pembayaran`; **Admin** dan **Pemilik Kos** dapat `Mengelola Pembayaran` serta `Melihat Laporan`.

---

<div align="center">

### ONE TEAM. ONE PROJECT. ONE VISION.

**KELOMPOK 7 • INFORMATIKA UNSAM • 2026**

</div>
