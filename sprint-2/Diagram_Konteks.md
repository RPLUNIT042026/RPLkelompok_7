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
## Penjelasan Diagram Konteks

Diagram konteks menggambarkan hubungan antara Sistem Informasi Manajemen Kos dengan pihak-pihak yang berinteraksi dengan sistem. Terdapat tiga pihak utama, yaitu Admin, Pemilik Kos, dan Penghuni Kos.

- **Admin:** Bertugas mengelola data pengguna, kamar, penghuni, pembayaran, dan laporan.
- **Pemilik Kos:** Dapat melihat informasi kamar, penghuni, pembayaran, dan laporan kos.
- **Penghuni Kos:** Dapat melihat informasi kamar, tagihan, serta mengirimkan konfirmasi pembayaran.

Diagram ini menunjukkan hubungan antara pengguna dengan sistem serta membantu menjelaskan batasan dan fungsi utama sistem.
