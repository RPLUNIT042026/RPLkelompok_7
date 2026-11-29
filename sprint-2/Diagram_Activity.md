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
