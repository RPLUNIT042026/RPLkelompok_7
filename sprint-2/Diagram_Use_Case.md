<div align="center">

# ✦ DIAGRAM USE CASE ✦

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=700&size=20&pause=1100&color=7B4B94&center=true&vCenter=true&repeat=true&width=580&lines=Sistem+Informasi+Manajemen+Kos+Berbasis+Web;Pemetaan+Aktor+%26+Use+Case+Sprint+2;Kelompok+7+%E2%80%A2+Informatika+UNSAM+2026" alt="Typing SVG" />
</a>

<br>

<img src="https://img.shields.io/badge/SPRINT%202-USE%20CASE%20DIAGRAM-7B4B94?style=for-the-badge">
<img src="https://img.shields.io/badge/KELOMPOK%207-INFORMATIKA%20UNSAM-C9A0DC?style=for-the-badge">
<img src="https://img.shields.io/badge/SIM%20KOS-WEB%20APP-D6A84F?style=for-the-badge">

<br>

*Interaksi Aktor (Admin, Pemilik Kos, Penghuni Kos) dengan Fungsi Utama Sistem*

<br>

<a href="https://github.com/RPLUNIT042026/RPLkelompok_7/blob/main/README.md">
  <img src="https://img.shields.io/badge/⬅%20KEMBALI%20KE-README.MD%20UTAMA-7B4B94?style=for-the-badge" alt="Kembali ke README.md" />
</a>

</div>

---

## 🟣 01. DIAGRAM USE CASE SISTEM

<div align="center">

<img src="../assest/USE_CASE_MIK.jpg" alt="Diagram Use Case - Sistem Informasi Manajemen Kos (Sprint 2)" />

*Diagram Use Case - Sistem Informasi Manajemen Kos (Sprint 2)*

</div>

---

## 🟣 02. PENJELASAN DIAGRAM USE CASE

Diagram Use Case menggambarkan interaksi antara aktor dengan **Sistem Informasi Manajemen Kos**, serta memetakan fitur atau fungsionalitas utama (`UC1`–`UC10`) yang berada di dalam batas sistem (`<<system>> Sistem Informasi Manajemen Kos`) dan dapat diakses oleh masing-masing peran pengguna.

Terdapat tiga aktor utama dalam diagram:

- **Admin (sisi kiri):** Mengakses `Login` serta mengelola data pengguna, data kamar, data penghuni, pembayaran, dan melihat laporan (`UC1`–`UC6`).
- **Pemilik Kos (sisi kiri):** Mengakses `Login` serta mengelola/memantau data kamar, data penghuni, pembayaran, dan melihat laporan (`UC1`, `UC3`–`UC6`).
- **Penghuni Kos (sisi kanan):** Mengakses `Login` serta melihat informasi kamar, melihat tagihan, melakukan konfirmasi pembayaran, dan mengelola profil (`UC1`, `UC7`–`UC10`).

Diagram ini membantu memperjelas hak akses fungsional setiap aktor di dalam batasan **Sistem Informasi Manajemen Kos** dengan susunan aktor di sisi kiri dan kanan serta *use case* berbentuk oval di dalam kotak sistem.

### 🔹 Badge Aktor & Cakupan Use Case

<img src="https://img.shields.io/badge/ADMIN-UC1%20s.d.%20UC6-7B4B94?style=for-the-badge">
<img src="https://img.shields.io/badge/PEMILIK%20KOS-UC1%20%26%20UC3%20s.d.%20UC6-C9A0DC?style=for-the-badge">
<img src="https://img.shields.io/badge/PENGHUNI%20KOS-UC1%20%26%20UC7%20s.d.%20UC10-D6A84F?style=for-the-badge">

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

- **Admin (`UC1`–`UC6`):** Memiliki akses terhadap autentikasi (`Login`), administrasi pengguna (`Mengelola Data Pengguna`), pengelolaan operasional (`Mengelola Data Kamar`, `Mengelola Data Penghuni`, `Mengelola Pembayaran`), serta `Melihat Laporan`.
- **Pemilik Kos (`UC1`, `UC3`–`UC6`):** Dapat melakukan `Login`, `Mengelola Data Kamar`, `Mengelola Data Penghuni`, `Mengelola Pembayaran`, dan `Melihat Laporan`.
- **Penghuni Kos (`UC1`, `UC7`–`UC10`):** Dapat melakukan `Login`, `Melihat Informasi Kamar`, `Melihat Tagihan`, `Melakukan Konfirmasi Pembayaran`, dan `Mengelola Profil`.

### 🟡 Rincian Kelompok Use Case Sistem

1. **Akses & Akun (`UC1`, `UC10`, `UC2`):** Meliputi `Login` untuk seluruh aktor, `Mengelola Profil` bagi **Penghuni Kos**, dan `Mengelola Data Pengguna` bagi **Admin**.
2. **Data Kos & Operasional (`UC3`, `UC4`, `UC7`):** Meliputi `Mengelola Data Kamar` dan `Mengelola Data Penghuni` untuk **Admin** serta **Pemilik Kos**, sedangkan **Penghuni Kos** dapat `Melihat Informasi Kamar`.
3. **Tagihan, Pembayaran & Laporan (`UC8`, `UC9`, `UC5`, `UC6`):** **Penghuni Kos** dapat `Melihat Tagihan` dan `Melakukan Konfirmasi Pembayaran`; **Admin** dan **Pemilik Kos** dapat `Mengelola Pembayaran` serta `Melihat Laporan`.

> **✦ Catatan Batasan Sistem:** Seluruh `Use Case` (`UC1`–`UC10`) berada di dalam batas **Sistem Informasi Manajemen Kos** dan memisahkan secara jelas hak akses antara **Admin**, **Pemilik Kos**, dan **Penghuni Kos**.

---

<div align="center">

<a href="https://github.com/RPLUNIT042026/RPLkelompok_7/blob/main/README.md">
  <img src="https://img.shields.io/badge/⬅%20KEMBALI%20KE-README.MD%20UTAMA-C9A0DC?style=for-the-badge" alt="Kembali ke README.md" />
</a>

<br><br>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=800&size=18&pause=1200&color=C9A0DC&center=true&vCenter=true&repeat=true&width=460&lines=ONE+TEAM.+ONE+PROJECT.+ONE+VISION.;KELOMPOK+7+%E2%80%A2+INFORMATIKA+UNSAM+%E2%80%A2+2026" alt="Footer Typing SVG" />
</a>

### ONE TEAM. ONE PROJECT. ONE VISION.

**KELOMPOK 7 • INFORMATIKA UNSAM • 2026**

</div>
