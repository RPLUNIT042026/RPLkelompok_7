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

<br>

<a href="https://github.com/RPLUNIT042026/RPLkelompok_7/blob/main/README.md">
  <img src="https://img.shields.io/badge/⬅%20KEMBALI%20KE-README.MD%20UTAMA-7B4B94?style=for-the-badge" alt="Kembali ke README.md" />
</a>

</div>

---

## 🟣 01. DIAGRAM ALUR AKTIVITAS (SWIMLANE)

```mermaid
flowchart TD
    subgraph L1["<b>Penghuni Kos</b>"]
        direction TB
        Start(["●"]) --> A1(["Membuka Sistem & Login (UC1)"])
        A2(["Masuk ke Dashboard"]) --> A3(["Melihat Tagihan (UC8)"])
        A3 --> A4(["Melakukan Pembayaran & Kirim Bukti (UC9)"])
        A5(["Melihat Status Lunas"]) --> End(["◉"])
    end

    subgraph L2["<b>Sistem Informasi Kos</b>"]
        direction TB
        S1(["Memvalidasi Login"]) --> D1{"Login Berhasil?"}
        D1 -->|Tidak| S2(["Tampilkan Pesan Kesalahan"])
        D1 -->|Ya| A2
        P1(["Memperbarui Status Lunas"]) --> A5
    end

    subgraph L3["<b>Admin / Pemilik Kos</b>"]
        direction TB
        M1(["Memeriksa Pembayaran (UC5)"]) --> D2{"Pembayaran Valid?"}
        D2 -->|Tidak| M2(["Tolak Pembayaran"])
        D2 -->|Ya| M3(["Mengonfirmasi Pembayaran"])
    end

    A1 --> S1
    S2 -.-> A1
    A4 --> M1
    M2 -.-> A4
    M3 --> P1

    style L1 fill:#F3EED2,stroke:#111111,stroke-width:2px,color:#111111
    style L2 fill:#F3EED2,stroke:#111111,stroke-width:2px,color:#111111
    style L3 fill:#F3EED2,stroke:#111111,stroke-width:2px,color:#111111

    style Start fill:#111111,stroke:#111111,color:#111111
    style End fill:#111111,stroke:#111111,stroke-width:3px,color:#ffffff

    style A1 fill:#ffffff,stroke:#111111,stroke-width:1.5px,color:#111111
    style A2 fill:#ffffff,stroke:#111111,stroke-width:1.5px,color:#111111
    style A3 fill:#ffffff,stroke:#111111,stroke-width:1.5px,color:#111111
    style A4 fill:#ffffff,stroke:#111111,stroke-width:1.5px,color:#111111
    style A5 fill:#ffffff,stroke:#111111,stroke-width:1.5px,color:#111111

    style S1 fill:#ffffff,stroke:#111111,stroke-width:1.5px,color:#111111
    style S2 fill:#ffffff,stroke:#111111,stroke-width:1.5px,color:#111111
    style P1 fill:#ffffff,stroke:#111111,stroke-width:1.5px,color:#111111

    style M1 fill:#ffffff,stroke:#111111,stroke-width:1.5px,color:#111111
    style M2 fill:#ffffff,stroke:#111111,stroke-width:1.5px,color:#111111
    style M3 fill:#ffffff,stroke:#111111,stroke-width:1.5px,color:#111111

    style D1 fill:#ffffff,stroke:#111111,stroke-width:1.5px,color:#111111
    style D2 fill:#ffffff,stroke:#111111,stroke-width:1.5px,color:#111111
```

*Diagram Activity Swimlane - Sistem Informasi Manajemen Kos (Sprint 2)*

---

## 🟣 02. PENJELASAN DIAGRAM ACTIVITY

Diagram Activity disusun menggunakan *swimlane* bergaya UML klasik dengan batas kolom peran/komponen dan alur keputusan (`decision node`) yang disesuaikan dengan *use case* pada **Sistem Informasi Manajemen Kos** (`Login` / `UC1`, `Melihat Tagihan` / `UC8`, `Melakukan Konfirmasi Pembayaran` / `UC9`, dan `Mengelola Pembayaran` / `UC5`).

Setiap kolom *swimlane* memisahkan tanggung jawab aktivitas secara jelas:

- **Penghuni Kos:** Membuka sistem dan melakukan login (`UC1`), masuk ke *dashboard*, melihat tagihan (`UC8`), melakukan pembayaran serta mengirim bukti pembayaran (`UC9`), dan melihat status lunas hingga selesai.
- **Sistem Informasi Kos:** Memvalidasi kredensial login, menangani alur jika login gagal (`Tampilkan Pesan Kesalahan`) atau berhasil (`Masuk ke Dashboard`), serta memperbarui status pembayaran menjadi lunas.
- **Admin / Pemilik Kos:** Memeriksa pembayaran (`UC5`), menolak pembayaran jika tidak valid (`Tolak Pembayaran`) agar penghuni mengulang pengiriman bukti, atau mengonfirmasi pembayaran jika valid (`Mengonfirmasi Pembayaran`).

### 🔹 Rincian Fase Alur Aktivitas

| Fase | *Swimlane* Terkait | Rincian Proses & Kaitan Use Case |
| :--- | :--- | :--- |
| **Autentikasi** | Penghuni Kos & Sistem Informasi Kos | Pengguna membuka sistem dan login (`UC1`); jika gagal, sistem menampilkan pesan kesalahan dan mengulang login, sedangkan jika berhasil, pengguna masuk ke *dashboard*. |
| **Tagihan & Konfirmasi** | Penghuni Kos | Pengguna melihat tagihan (`UC8`), melakukan pembayaran, dan mengirim bukti pembayaran / konfirmasi (`UC9`). |
| **Verifikasi & Pelunasan** | Admin / Pemilik Kos, Sistem Informasi Kos & Penghuni Kos | Admin/Pemilik Kos memeriksa pembayaran (`UC5`); jika tidak valid maka ditolak dan kembali ke pembayaran, jika valid maka dikonfirmasi, status diperbarui menjadi lunas, dan penghuni melihat status lunas hingga selesai. |

### 🔸 Titik Keputusan (*Decision Node*)

- **Login Berhasil?**
  - **Tidak:** Sistem menampilkan pesan kesalahan dan mengarahkan kembali ke proses login.
  - **Ya:** Pengguna diarahkan masuk ke halaman *dashboard*.
- **Pembayaran Valid?**
  - **Tidak:** Pembayaran ditolak dan alur kembali ke tahap pembayaran/pengiriman bukti.
  - **Ya:** Pembayaran dikonfirmasi, status diperbarui menjadi lunas, dan penghuni melihat status lunas hingga selesai.

### 🟡 Urutan Langkah Aktivitas

1. Proses dimulai (**●**) pada *swimlane* **Penghuni Kos** dengan membuka sistem dan melakukan login (`UC1`).
2. **Sistem Informasi Kos** memvalidasi login dan mengevaluasi **Login Berhasil?**; jika tidak, pesan kesalahan ditampilkan dan kembali ke login, sedangkan jika ya, pengguna masuk ke *dashboard*.
3. **Penghuni Kos** melihat tagihan (`UC8`), melakukan pembayaran, dan mengirim bukti pembayaran (`UC9`).
4. **Admin / Pemilik Kos** memeriksa pembayaran (`UC5`) dan mengevaluasi **Pembayaran Valid?**; jika tidak, pembayaran ditolak dan kembali ke pembayaran, sedangkan jika ya, pembayaran dikonfirmasi.
5. **Sistem Informasi Kos** memperbarui status pembayaran menjadi lunas, **Penghuni Kos** melihat status lunas, dan alur diakhiri (**◉**).

> **✦ Catatan Keselarasan Use Case:** Alur aktivitas ini memetakan langsung interaksi autentikasi (`UC1`), pemantauan tagihan (`UC8`), konfirmasi pembayaran oleh penghuni (`UC9`), serta pengelolaan/verifikasi pembayaran (`UC5`).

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
