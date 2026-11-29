<div align="center">

# ✦ DIAGRAM ACTIVITY ✦

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=700&size=20&pause=1100&color=7B4B94&center=true&vCenter=true&repeat=true&width=580&lines=Sistem+Informasi+Manajemen+Kos+Berbasis+Web;Alur+Aktivitas+Login%2C+Tagihan+%26+Validasi+Lunas;Kelompok+7+%E2%80%A2+Informatika+UNSAM+2026" alt="Typing SVG" />
</a>

<br>

<img src="https://img.shields.io/badge/SPRINT%202-ACTIVITY%20DIAGRAM-7B4B94?style=for-the-badge">
<img src="https://img.shields.io/badge/KELOMPOK%207-INFORMATIKA%20UNSAM-C9A0DC?style=for-the-badge">
<img src="https://img.shields.io/badge/SIM%20KOS-WEB%20APP-D6A84F?style=for-the-badge">

<br>

*Alur Aktivitas Login, Tagihan, Pembayaran, dan Validasi Status Lunas*

</div>

---

## 🟣 01. DIAGRAM ALUR AKTIVITAS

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
```

---

## 🟣 02. PENJELASAN DIAGRAM ACTIVITY

Diagram Activity menggambarkan urutan aktivitas dalam proses pembayaran pada Sistem Informasi Manajemen Kos, mulai dari awal hingga proses selesai.

Proses dimulai ketika penghuni membuka aplikasi dan melakukan login. Sistem kemudian memeriksa username dan password yang dimasukkan. Jika data tidak valid, penghuni diminta untuk melakukan login kembali. Jika valid, penghuni diarahkan ke halaman dashboard.

Selanjutnya, penghuni melihat tagihan, melakukan pembayaran, dan mengunggah bukti pembayaran. Admin kemudian memeriksa bukti pembayaran tersebut.

- Jika bukti pembayaran tidak valid, penghuni diminta mengirimkan bukti pembayaran kembali.
- Jika bukti pembayaran valid, admin memperbarui status pembayaran menjadi lunas.

Diagram ini membantu menjelaskan tahapan proses pembayaran dan keputusan yang terjadi selama aktivitas berlangsung.

### 🔹 Rincian Fase Alur Aktivitas

| Fase | Pelaku / Komponen | Rincian Proses |
| :--- | :--- | :--- |
| **Autentikasi** | Penghuni & Sistem | Penghuni membuka sistem, mengisi *username* dan *password*, lalu sistem memeriksa data login sebelum masuk ke halaman *dashboard*. |
| **Transaksi Tagihan** | Penghuni | Penghuni memilih menu tagihan, melihat tagihan kos, melakukan pembayaran, lalu mengirim bukti pembayaran. |
| **Verifikasi & Pelunasan** | Admin & Sistem | Admin memeriksa bukti pembayaran; jika tidak valid maka ditolak dan kembali ke pembayaran, sedangkan jika valid maka dikonfirmasi, status diperbarui menjadi lunas, dan penghuni melihat status lunas hingga selesai. |

### 🔸 Titik Keputusan (*Decision Node*)

- **Login Berhasil?**
  - **Tidak:** Sistem menampilkan pesan kesalahan dan mengarahkan penghuni kembali mengisi *username* dan *password*.
  - **Ya:** Penghuni diarahkan masuk ke halaman *dashboard*.
- **Pembayaran Valid?**
  - **Tidak:** Admin menolak pembayaran dan penghuni kembali melakukan pembayaran.
  - **Ya:** Admin mengonfirmasi pembayaran, sistem memperbarui status pembayaran, lalu penghuni melihat status lunas hingga proses selesai.

### 🟡 Urutan Langkah Aktivitas

1. Proses dimulai (**Mulai**) ketika pengguna/penghuni membuka sistem dan memasukkan *username* serta *password*.
2. Sistem memeriksa apakah login berhasil; jika tidak, sistem menampilkan pesan kesalahan dan mengembalikan alur ke pengisian *username* dan *password*, sedangkan jika ya, penghuni masuk ke *dashboard*.
3. Penghuni memilih menu tagihan, melihat tagihan kos, melakukan pembayaran, dan mengirim bukti pembayaran.
4. Admin memeriksa pembayaran dan mengevaluasi apakah pembayaran valid; jika tidak, admin menolak pembayaran dan kembali ke tahap pembayaran, sedangkan jika ya, admin mengonfirmasi pembayaran.
5. Sistem memperbarui status pembayaran, penghuni melihat status lunas, dan alur diakhiri (**Selesai**).

---

<div align="center">

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=800&size=18&pause=1200&color=C9A0DC&center=true&vCenter=true&repeat=true&width=460&lines=ONE+TEAM.+ONE+PROJECT.+ONE+VISION.;KELOMPOK+7+%E2%80%A2+INFORMATIKA+UNSAM+%E2%80%A2+2026" alt="Footer Typing SVG" />
</a>

### ONE TEAM. ONE PROJECT. ONE VISION.

**KELOMPOK 7 • INFORMATIKA UNSAM • 2026**

</div>
