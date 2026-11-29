<div align="center">

# ✦ DIAGRAM DEVELOPMENT ✦

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=700&size=20&pause=1100&color=7B4B94&center=true&vCenter=true&repeat=true&width=580&lines=Sistem+Informasi+Manajemen+Kos+Berbasis+Web;Arsitektur+Teknologi+%26+Alur+Pengembangan+Kode;Kelompok+7+%E2%80%A2+Informatika+UNSAM+2026" alt="Typing SVG" />
</a>

<br>

<img src="https://img.shields.io/badge/SPRINT%202-DEVELOPMENT%20DIAGRAM-7B4B94?style=for-the-badge">
<img src="https://img.shields.io/badge/KELOMPOK%207-INFORMATIKA%20UNSAM-C9A0DC?style=for-the-badge">
<img src="https://img.shields.io/badge/SIM%20KOS-WEB%20APP-D6A84F?style=for-the-badge">

<br>

*Rancangan Teknologi, Alur Pengembangan Kode, dan Arsitektur Aplikasi*

</div>

---

## 🟣 01. DIAGRAM ALUR PENGEMBANGAN & ARSITEKTUR

```mermaid
flowchart TD
    A[Pengguna]
    B[Web Browser]
    C[Aplikasi Laravel]
    D[Database MySQL]
    E[Developer]
    F[Visual Studio Code]
    G[GitHub]

    A --> B
    B --> C
    C --> D

    E --> F
    F --> C
    F --> G
    G --> F
```

---

## 🟣 02. PENJELASAN DIAGRAM DEVELOPMENT

Diagram Development menggambarkan gambaran umum proses pengembangan Sistem Informasi Manajemen Kos serta hubungan antara teknologi yang digunakan.

Komponen utama dalam pengembangan sistem meliputi:

- **Developer:** Bertugas membuat dan mengembangkan aplikasi.
- **Visual Studio Code:** Digunakan untuk menulis dan mengelola kode program.
- **GitHub:** Digunakan untuk menyimpan kode program dan mendukung kerja sama tim.
- **Laravel:** Framework PHP yang digunakan untuk membangun aplikasi.
- **MySQL:** Digunakan untuk menyimpan dan mengelola data.
- **Browser:** Digunakan oleh pengguna untuk mengakses aplikasi.

Developer menulis kode menggunakan Visual Studio Code, kemudian menyimpan perubahan proyek ke GitHub. Aplikasi yang dibangun menggunakan Laravel akan memproses permintaan dari browser dan berkomunikasi dengan database MySQL.

Diagram ini memberikan gambaran mengenai proses pengembangan serta hubungan antarbagian teknologi yang digunakan.

### 🔹 Stack Teknologi & Badge Ekosistem

<img src="https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white">
<img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
<img src="https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white">
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white">
<img src="https://img.shields.io/badge/Web%20Browser-D6A84F?style=for-the-badge">

### 🔹 Rincian Jalur Hubungan Komponen

| Jalur Alur | Arah Hubungan | Peran dalam Sistem |
| :--- | :--- | :--- |
| **Jalur Pengguna & Aplikasi** | `Pengguna` → `Web Browser` → `Aplikasi Laravel` → `Database MySQL` | Pengguna mengakses aplikasi lewat *browser*, *Laravel* memproses *request* dan *response*, serta membaca/menyimpan data ke *MySQL*. |
| **Jalur Pengembangan Kode** | `Developer` → `Visual Studio Code` → `Aplikasi Laravel` | *Developer* menyusun dan mengelola *source code* proyek *Laravel* di *Visual Studio Code*. |
| **Jalur Kolaborasi & Versi** | `Visual Studio Code` ↔ `GitHub` | Perubahan kode dikirim ke *GitHub* dan disinkronkan kembali antaranggota tim. |

### 🔸 Peran Perangkat & Lingkungan Kerja

- **Sisi Pengguna Akhir (*Client & Runtime*):**
  - **Pengguna & Web Browser:** Mengakses antarmuka web Sistem Informasi Manajemen Kos dan mengirimkan interaksi pengguna.
  - **Aplikasi Laravel & Database MySQL:** Menjalankan logika aplikasi web berbasis PHP serta menyimpan dan mengelola data sistem.
- **Sisi Pengembangan (*Development & Version Control*):**
  - **Developer & Visual Studio Code:** Menulis, mengedit, dan menata struktur kode program.
  - **GitHub:** Menjadi pusat penyimpanan repositori kode serta mendukung kolaborasi tim.

### 🟡 Ringkasan Alur Kerja Pengembangan

1. **Developer** menulis dan mengembangkan kode aplikasi menggunakan **Visual Studio Code**.
2. Kode yang dikembangkan terhubung dengan **Aplikasi Laravel** dan menyinkronkan riwayat perubahannya dengan **GitHub** (serta mengambil pembaruan dari **GitHub** ke **Visual Studio Code**).
3. **Pengguna** membuka sistem melalui **Web Browser** yang mengirimkan permintaan ke **Aplikasi Laravel**.
4. **Aplikasi Laravel** memproses data bersama **Database MySQL** dan mengembalikan tampilan/hasil ke **Web Browser** untuk dilihat **Pengguna**.

> **✦ Catatan Arsitektur:** Pemisahan jalur antara lingkungan pengembangan (`Developer`, `Visual Studio Code`, `GitHub`) dan jalur runtime (`Pengguna`, `Web Browser`, `Aplikasi Laravel`, `Database MySQL`) memudahkan pelacakan perubahan kode sekaligus menjaga kejelasan alur data aplikasi.

---

<div align="center">

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=800&size=18&pause=1200&color=C9A0DC&center=true&vCenter=true&repeat=true&width=460&lines=ONE+TEAM.+ONE+PROJECT.+ONE+VISION.;KELOMPOK+7+%E2%80%A2+INFORMATIKA+UNSAM+%E2%80%A2+2026" alt="Footer Typing SVG" />
</a>

### ONE TEAM. ONE PROJECT. ONE VISION.

**KELOMPOK 7 • INFORMATIKA UNSAM • 2026**

</div>
