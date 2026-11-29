<div align="center">

# ✦ DIAGRAM DEVELOPMENT ✦

<img src="https://img.shields.io/badge/SPRINT%202-DEVELOPMENT%20DIAGRAM-7B4B94?style=for-the-badge">
<img src="https://img.shields.io/badge/KELOMPOK%207-INFORMATIKA%20UNSAM-C9A0DC?style=for-the-badge">
<img src="https://img.shields.io/badge/SIM%20KOS-WEB%20APP-D6A84F?style=for-the-badge">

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

---

<div align="center">

### ONE TEAM. ONE PROJECT. ONE VISION.

**KELOMPOK 7 • INFORMATIKA UNSAM • 2026**

</div>
