# DIAGRAM DEVELOPMENT
## SISTEM INFORMASI MANAJEMEN KOS
### KELOMPOK 7

Diagram Development menggambarkan rancangan teknologi yang digunakan untuk mengembangkan Sistem Informasi Manajemen Kos.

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
## Penjelasan Diagram Development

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
