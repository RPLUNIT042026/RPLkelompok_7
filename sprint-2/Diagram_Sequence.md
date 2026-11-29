<div align="center">

# ✦ DIAGRAM SEQUENCE ✦

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=700&size=20&pause=1100&color=7B4B94&center=true&vCenter=true&repeat=true&width=580&lines=Sistem+Informasi+Manajemen+Kos+Berbasis+Web;Urutan+Interaksi+Penghuni%2C+Web%2C+DB+%26+Admin;Kelompok+7+%E2%80%A2+Informatika+UNSAM+2026" alt="Typing SVG" />
</a>

<br>

<img src="https://img.shields.io/badge/SPRINT%202-SEQUENCE%20DIAGRAM-7B4B94?style=for-the-badge">
<img src="https://img.shields.io/badge/KELOMPOK%207-INFORMATIKA%20UNSAM-C9A0DC?style=for-the-badge">
<img src="https://img.shields.io/badge/SIM%20KOS-WEB%20APP-D6A84F?style=for-the-badge">

<br>

*Urutan Interaksi Penghuni, Aplikasi Web, Database, dan Admin dalam Proses Pembayaran*

</div>

---

## 🟣 01. DIAGRAM ALUR SEKUENS INTERAKSI

```mermaid
sequenceDiagram
    actor P as Penghuni
    participant A as Aplikasi Web
    participant D as Database
    actor AD as Admin

    P->>A: Login
    A->>D: Memeriksa akun
    D-->>A: Hasil validasi
    A-->>P: Menampilkan dashboard

    P->>A: Membuka menu tagihan
    A->>D: Meminta data tagihan
    D-->>A: Mengirim data tagihan
    A-->>P: Menampilkan tagihan

    P->>A: Mengirim bukti pembayaran
    A->>D: Menyimpan bukti pembayaran
    D-->>A: Konfirmasi penyimpanan
    A-->>AD: Notifikasi pembayaran baru

    AD->>A: Memeriksa pembayaran
    A->>D: Memperbarui status pembayaran
    D-->>A: Status berhasil diperbarui
    A-->>P: Menampilkan status pembayaran
```

---

## 🟣 02. PENJELASAN DIAGRAM SEQUENCE

Diagram Sequence menggambarkan urutan komunikasi dan pertukaran pesan antara pengguna dengan komponen sistem berdasarkan waktu.

Terdapat empat komponen utama:

- **Penghuni:** Melakukan login, melihat tagihan, dan mengirimkan bukti pembayaran.
- **Aplikasi Web:** Menerima permintaan pengguna dan menjalankan proses sistem.
- **Database:** Menyimpan dan mengambil data pengguna, tagihan, serta pembayaran.
- **Admin:** Memeriksa bukti pembayaran dan memperbarui status pembayaran.

Proses dimulai ketika penghuni login melalui aplikasi web. Aplikasi memeriksa data pengguna melalui database. Setelah berhasil masuk, penghuni dapat melihat tagihan dan mengunggah bukti pembayaran. Selanjutnya, admin memeriksa bukti tersebut. Jika pembayaran valid, status pembayaran diperbarui di dalam database.

Diagram ini menjelaskan bagaimana setiap komponen saling berkomunikasi untuk menjalankan proses pembayaran.

### 🔹 Badge Partisipan & Jalur Pesan

<img src="https://img.shields.io/badge/PENGHUNI-Login%2C%20Tagihan%20%26%20Bukti-7B4B94?style=for-the-badge">
<img src="https://img.shields.io/badge/APLIKASI%20WEB-Proses%20%26%20Notifikasi-C9A0DC?style=for-the-badge">
<img src="https://img.shields.io/badge/DATABASE-Validasi%2C%20Simpan%20%26%20Update-D6A84F?style=for-the-badge">
<img src="https://img.shields.io/badge/ADMIN-Periksa%20%26%20Konfirmasi-4A285C?style=for-the-badge">

### 🔹 Matriks Urutan Pesan per Skenario

| Skenario | Pengirim → Penerima | Pertukaran Pesan Utama |
| :--- | :--- | :--- |
| **1. Autentikasi Login** | `Penghuni` → `Aplikasi Web` → `Database` | Penghuni *Login*, aplikasi *Memeriksa akun* ke database, menerima *Hasil validasi*, lalu *Menampilkan dashboard* ke penghuni. |
| **2. Peninjauan Tagihan** | `Penghuni` → `Aplikasi Web` → `Database` | Penghuni *Membuka menu tagihan*, aplikasi *Meminta data tagihan*, menerima *Mengirim data tagihan*, lalu *Menampilkan tagihan*. |
| **3. Unggah Bukti Bayar** | `Penghuni` → `Aplikasi Web` → `Database` → `Admin` | Penghuni *Mengirim bukti pembayaran*, aplikasi *Menyimpan bukti pembayaran*, mendapat *Konfirmasi penyimpanan*, dan mengirim *Notifikasi pembayaran baru* ke admin. |
| **4. Konfirmasi & Status** | `Admin` → `Aplikasi Web` → `Database` → `Penghuni` | Admin *Memeriksa pembayaran*, aplikasi *Memperbarui status pembayaran*, mendapat *Status berhasil diperbarui*, lalu *Menampilkan status pembayaran* ke penghuni. |

### 🔸 Peran Tiap Partisipan dalam Sekuens

- **Penghuni (`actor P`):** Memulai interaksi autentikasi, mengecek tagihan, mengirim bukti pembayaran, dan menerima pembaruan status pembayaran.
- **Aplikasi Web (`participant A`):** Menjadi perantara utama yang memproses permintaan, berinteraksi dengan database, mengirim notifikasi ke admin, dan menampilkan respons ke pengguna.
- **Database (`participant D`):** Menyediakan data validasi akun serta data tagihan, menyimpan bukti pembayaran, dan memperbarui status pembayaran.
- **Admin (`actor AD`):** Menerima pemberitahuan pembayaran baru, memeriksa pembayaran, dan memicu pembaruan status pembayaran melalui aplikasi web.

### 🟡 Rincian Kronologi Interaksi (`Lifeline`)

1. **Penghuni** melakukan **Login** ke **Aplikasi Web**, kemudian **Aplikasi Web** **Memeriksa akun** ke **Database**, menerima **Hasil validasi**, dan **Menampilkan dashboard** kepada **Penghuni**.
2. **Penghuni** **Membuka menu tagihan**, **Aplikasi Web** **Meminta data tagihan** ke **Database**, menerima **Mengirim data tagihan**, lalu **Menampilkan tagihan** kepada **Penghuni**.
3. **Penghuni** **Mengirim bukti pembayaran** ke **Aplikasi Web**, **Aplikasi Web** **Menyimpan bukti pembayaran** ke **Database**, menerima **Konfirmasi penyimpanan**, dan mengirimkan **Notifikasi pembayaran baru** kepada **Admin**.
4. **Admin** **Memeriksa pembayaran** melalui **Aplikasi Web**, **Aplikasi Web** **Memperbarui status pembayaran** di **Database**, menerima **Status berhasil diperbarui**, dan **Menampilkan status pembayaran** kepada **Penghuni**.

> **✦ Catatan Sekuens:** Alur pesan bergerak berurutan dari atas ke bawah sesuai garis waktu interaksi antaraktor dan sistem, memastikan setiap permintaan pengguna tervalidasi dan tercatat di database.

---

<div align="center">

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=800&size=18&pause=1200&color=C9A0DC&center=true&vCenter=true&repeat=true&width=460&lines=ONE+TEAM.+ONE+PROJECT.+ONE+VISION.;KELOMPOK+7+%E2%80%A2+INFORMATIKA+UNSAM+%E2%80%A2+2026" alt="Footer Typing SVG" />
</a>

### ONE TEAM. ONE PROJECT. ONE VISION.

**KELOMPOK 7 • INFORMATIKA UNSAM • 2026**

</div>
