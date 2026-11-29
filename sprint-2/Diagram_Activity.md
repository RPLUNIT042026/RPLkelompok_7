# DIAGRAM ACTIVITY
## SISTEM INFORMASI MANAJEMEN KOS
### KELOMPOK 7

Diagram Activity menggambarkan alur aktivitas pengguna dalam menggunakan Sistem Informasi Manajemen Kos, mulai dari login hingga proses pembayaran kos selesai.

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
## Penjelasan Diagram Konteks

Diagram konteks menggambarkan hubungan antara Sistem Informasi Manajemen Kos dengan pihak-pihak yang berinteraksi dengan sistem. Terdapat tiga pihak utama, yaitu Admin, Pemilik Kos, dan Penghuni Kos.

- **Admin:** Bertugas mengelola data pengguna, kamar, penghuni, pembayaran, dan laporan.
- **Pemilik Kos:** Dapat melihat informasi kamar, penghuni, pembayaran, dan laporan kos.
- **Penghuni Kos:** Dapat melihat informasi kamar, tagihan, serta mengirimkan konfirmasi pembayaran.

Diagram ini menunjukkan hubungan antara pengguna dengan sistem serta membantu menjelaskan batasan dan fungsi utama sistem.
