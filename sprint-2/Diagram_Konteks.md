# DIAGRAM KONTEKS
## SISTEM INFORMASI MANAJEMEN KOS
### KELOMPOK 7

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
Diagram Konteks merupakan diagram yang menggambarkan hubungan antara Sistem Informasi Manajemen Kos dengan pihak-pihak yang berinteraksi dengan sistem. Diagram ini menunjukkan siapa saja yang menggunakan sistem serta informasi apa yang diberikan atau diterima.

Dalam Sistem Informasi Manajemen Kos, terdapat tiga pihak utama:
- Admin: Bertugas mengelola data pengguna, data kamar, data penghuni, pembayaran, dan laporan.
- Pemilik Kos: Dapat melihat informasi mengenai data kamar, penghuni, pembayaran, serta laporan pengelolaan kos.
- Penghuni Kos: Dapat melihat informasi kamar, tagihan pembayaran, dan mengirimkan konfirmasi atau bukti pembayaran.
Sistem berfungsi sebagai pusat pengolahan informasi yang menghubungkan ketiga pihak tersebut. Dengan adanya diagram konteks, batas sistem dan hubungan antara sistem dengan pengguna dapat dipahami dengan lebih mudah.
