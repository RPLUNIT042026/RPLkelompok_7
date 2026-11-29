<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Diagram Activity - SIM Kos (Sprint 2) | Kelompok 7</title>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script type="module">
        import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.esm.min.mjs';
        mermaid.initialize({
            startOnLoad: true,
            theme: 'base',
            themeVariables: {
                primaryColor: '#F6EFFB',
                primaryTextColor: '#3B1E4E',
                primaryBorderColor: '#7B4B94',
                lineColor: '#7B4B94',
                secondaryColor: '#FDF8EC',
                tertiaryColor: '#EFE4F7',
                fontFamily: 'Plus Jakarta Sans, sans-serif'
            }
        });
    </script>
    <style>
        :root {
            /* Tema Warna Konsisten dengan Sprint 1 */
            --royal-purple: #7B4B94;
            --deep-plum: #4A285C;
            --soft-lavender: #C9A0DC;
            --pale-lilac: #F7F1FB;
            --warm-gold: #D6A84F;
            --soft-gold: #FDF7E7;
            --ink-dark: #221629;
            --ink-muted: #5A4A66;
            --line-soft: #E5D7EE;
            --surface: #FFFFFF;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background: linear-gradient(180deg, #FBF8FD 0%, #F4ECF9 100%);
            color: var(--ink-dark);
            line-height: 1.65;
            padding: 2.5rem 1.25rem;
        }

        .wrapper {
            max-width: 1020px;
            margin: 0 auto;
        }

        /* Hero Banner bergaya Editorial Sprint 1 */
        .hero {
            background: linear-gradient(135deg, var(--deep-plum) 0%, var(--royal-purple) 70%, #9664B0 100%);
            color: #FFFFFF;
            border-radius: 22px;
            padding: 2.5rem 2rem;
            text-align: center;
            box-shadow: 0 14px 30px -10px rgba(123, 75, 148, 0.35);
            border: 1px solid rgba(214, 168, 79, 0.45);
            margin-bottom: 2rem;
        }

        .hero-star {
            color: var(--warm-gold);
            font-size: 0.95rem;
            font-weight: 700;
            letter-spacing: 0.14em;
            text-transform: uppercase;
            margin-bottom: 0.5rem;
        }

        .hero h1 {
            font-size: 2rem;
            font-weight: 800;
            margin-bottom: 0.5rem;
        }

        .hero p {
            color: #F3E8FA;
            max-width: 680px;
            margin: 0 auto 1.25rem;
            font-size: 0.98rem;
        }

        .badge-strip {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 0.6rem;
        }

        .badge {
            font-size: 0.75rem;
            font-weight: 800;
            letter-spacing: 0.06em;
            text-transform: uppercase;
            padding: 0.38rem 0.85rem;
            border-radius: 6px;
        }

        .b-purple { background: var(--royal-purple); color: #fff; border: 1px solid var(--soft-lavender); }
        .b-lavender { background: var(--soft-lavender); color: var(--deep-plum); }
        .b-gold { background: var(--warm-gold); color: #241804; }

        /* Section Block */
        .section-card {
            background: var(--surface);
            border: 1px solid var(--line-soft);
            border-radius: 20px;
            padding: 2rem;
            margin-bottom: 2rem;
            box-shadow: 0 6px 20px rgba(74, 40, 92, 0.05);
        }

        .section-head {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 0.75rem;
            padding-bottom: 0.9rem;
            margin-bottom: 1.5rem;
            border-bottom: 2px solid var(--pale-lilac);
        }

        .section-title {
            font-size: 1.25rem;
            font-weight: 800;
            color: var(--deep-plum);
            display: flex;
            align-items: center;
            gap: 0.6rem;
        }

        .num-pill {
            background: var(--royal-purple);
            color: #fff;
            font-size: 0.8rem;
            padding: 0.2rem 0.65rem;
            border-radius: 999px;
        }

        /* Diagram Box */
        .diagram-frame {
            background: var(--pale-lilac);
            border: 1.5px solid var(--soft-lavender);
            border-radius: 16px;
            padding: 1.5rem 1rem;
            display: flex;
            justify-content: center;
            overflow-x: auto;
        }

        /* Interactive Stage Switcher (Konsep Berbeda dari Sebelumnya) */
        .tab-bar {
            display: flex;
            flex-wrap: wrap;
            gap: 0.6rem;
            margin-bottom: 1.25rem;
        }

        .tab-btn {
            border: 1.5px solid var(--soft-lavender);
            background: var(--pale-lilac);
            color: var(--deep-plum);
            font-family: inherit;
            font-weight: 700;
            font-size: 0.88rem;
            padding: 0.55rem 1.05rem;
            border-radius: 999px;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .tab-btn:hover {
            border-color: var(--royal-purple);
        }

        .tab-btn.active {
            background: var(--royal-purple);
            color: #FFFFFF;
            border-color: var(--royal-purple);
            box-shadow: 0 4px 12px rgba(123, 75, 148, 0.25);
        }

        .stage-panel {
            display: none;
            background: #FCF9FE;
            border: 1px solid var(--line-soft);
            border-left: 5px solid var(--warm-gold);
            border-radius: 14px;
            padding: 1.35rem 1.5rem;
        }

        .stage-panel.active {
            display: block;
        }

        .stage-panel h3 {
            color: var(--deep-plum);
            font-size: 1.08rem;
            margin-bottom: 0.5rem;
        }

        .stage-panel p {
            color: var(--ink-muted);
            font-size: 0.94rem;
            margin-bottom: 0.85rem;
        }

        .flow-chips {
            display: flex;
            flex-wrap: wrap;
            gap: 0.45rem;
        }

        .flow-chip {
            background: var(--soft-gold);
            color: #5C4109;
            border: 1px solid #EBD094;
            font-size: 0.8rem;
            font-weight: 700;
            padding: 0.25rem 0.7rem;
            border-radius: 8px;
        }

        /* Decision Strip */
        .gate-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.15rem;
            margin-top: 1.25rem;
        }

        .gate-box {
            background: var(--soft-gold);
            border: 1px solid #E8CE96;
            border-radius: 14px;
            padding: 1.15rem 1.25rem;
        }

        .gate-box h4 {
            font-size: 0.95rem;
            font-weight: 800;
            color: #5B3E07;
            margin-bottom: 0.5rem;
        }

        .gate-box ul {
            list-style: none;
            font-size: 0.88rem;
            color: var(--ink-dark);
        }

        .gate-box li {
            margin-bottom: 0.35rem;
        }

        /* Filter & Table */
        .filter-row {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
        }

        .filter-chip {
            border: 1px solid var(--line-soft);
            background: #fff;
            color: var(--ink-muted);
            font-family: inherit;
            font-size: 0.82rem;
            font-weight: 700;
            padding: 0.35rem 0.8rem;
            border-radius: 8px;
            cursor: pointer;
        }

        .filter-chip.active {
            background: var(--deep-plum);
            color: #fff;
            border-color: var(--deep-plum);
        }

        .table-wrap {
            overflow-x: auto;
            margin-top: 0.5rem;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.9rem;
        }

        th {
            background: var(--deep-plum);
            color: #FFFFFF;
            text-align: left;
            padding: 0.85rem 1rem;
            font-weight: 700;
        }

        td {
            padding: 0.85rem 1rem;
            border-bottom: 1px solid var(--line-soft);
            vertical-align: top;
        }

        tbody tr:nth-child(even) {
            background: var(--pale-lilac);
        }

        .role-tag {
            display: inline-block;
            padding: 0.2rem 0.65rem;
            border-radius: 999px;
            font-size: 0.76rem;
            font-weight: 700;
        }

        .tag-penghuni { background: #EAD9F6; color: var(--deep-plum); }
        .tag-sistem { background: #FDF0CE; color: #634306; }
        .tag-admin { background: var(--royal-purple); color: #FFFFFF; }

        /* Footer Vision */
        .vision-box {
            text-align: center;
            padding: 1.75rem 1rem 0.5rem;
            color: var(--deep-plum);
        }

        .vision-box .tagline {
            font-weight: 800;
            letter-spacing: 0.08em;
            font-size: 1rem;
            margin-bottom: 0.3rem;
        }

        .vision-box .meta {
            font-size: 0.85rem;
            color: var(--ink-muted);
            font-weight: 600;
        }
    </style>
</head>
<body>
<div class="wrapper">

    <!-- Header Tema Sprint 1 -->
    <header class="hero">
        <div class="hero-star">✦ Sprint 2 • Diagram Activity ✦</div>
        <h1>Sistem Informasi Manajemen Kos</h1>
        <p>Alur aktivitas login, pengecekan tagihan, pengiriman bukti pembayaran, hingga validasi pelunasan oleh admin.</p>
        <div class="badge-strip">
            <span class="badge b-purple">Kelompok 7</span>
            <span class="badge b-lavender">Informatika UNSAM 2026</span>
            <span class="badge b-gold">SIM Kos Web App</span>
        </div>
    </header>

    <!-- 01. Diagram Activity -->
    <section class="section-card">
        <div class="section-head">
            <h2 class="section-title"><span class="num-pill">01</span> Diagram Alur Aktivitas</h2>
        </div>
        <div class="diagram-frame">
            <div class="mermaid">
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
            </div>
        </div>
    </section>

    <!-- 02. Penjelasan Interaktif per Tahap -->
    <section class="section-card">
        <div class="section-head">
            <h2 class="section-title"><span class="num-pill">02</span> Bedah Alur Berdasarkan Tahap</h2>
        </div>

        <div class="tab-bar" role="tablist">
            <button class="tab-btn active" onclick="openStage(0, this)">Fase A: Login & Akses</button>
            <button class="tab-btn" onclick="openStage(1, this)">Fase B: Tagihan & Bayar</button>
            <button class="tab-btn" onclick="openStage(2, this)">Fase C: Verifikasi & Lunas</button>
        </div>

        <div class="stage-panel active" id="stage-0">
            <h3>Fase A — Autentikasi Penghuni</h3>
            <p>
                Proses berawal saat penghuni membuka aplikasi dan mengisi <em>username</em> serta <em>password</em>. Sistem memverifikasi akun tersebut; bila gagal, pesan kesalahan muncul dan pengguna kembali ke form login. Jika berhasil, penghuni langsung masuk ke <em>Dashboard</em>.
            </p>
            <div class="flow-chips">
                <span class="flow-chip">Mulai</span>
                <span class="flow-chip">Buka Sistem</span>
                <span class="flow-chip">Input Akun</span>
                <span class="flow-chip">Cek Login</span>
                <span class="flow-chip">Dashboard</span>
            </div>
        </div>

        <div class="stage-panel" id="stage-1">
            <h3>Fase B — Peninjauan Tagihan & Unggah Bukti</h3>
            <p>
                Dari <em>Dashboard</em>, penghuni membuka menu <strong>Tagihan</strong> untuk melihat rincian biaya kos. Setelah melakukan pembayaran, penghuni mengunggah bukti pembayaran agar dapat diperiksa oleh admin.
            </p>
            <div class="flow-chips">
                <span class="flow-chip">Menu Tagihan</span>
                <span class="flow-chip">Lihat Tagihan</span>
                <span class="flow-chip">Bayar Kos</span>
                <span class="flow-chip">Kirim Bukti</span>
            </div>
        </div>

        <div class="stage-panel" id="stage-2">
            <h3>Fase C — Pemeriksaan Admin & Status Lunas</h3>
            <p>
                Admin memeriksa bukti pembayaran yang masuk. Jika tidak valid, pembayaran ditolak dan penghuni kembali ke tahap pembayaran. Jika valid, admin mengonfirmasi, sistem memperbarui status menjadi <strong>Lunas</strong>, dan penghuni melihat status tersebut hingga alur selesai.
            </p>
            <div class="flow-chips">
                <span class="flow-chip">Admin Periksa</span>
                <span class="flow-chip">Validasi Bukti</span>
                <span class="flow-chip">Update Status Lunas</span>
                <span class="flow-chip">Selesai</span>
            </div>
        </div>

        <div class="gate-grid">
            <div class="gate-box">
                <h4>✦ Percabangan 1: Login Berhasil?</h4>
                <ul>
                    <li><strong>Tidak:</strong> Tampil pesan kesalahan, lalu kembali memasukkan <em>username</em> &amp; <em>password</em>.</li>
                    <li><strong>Ya:</strong> Lanjut masuk ke halaman <em>Dashboard</em>.</li>
                </ul>
            </div>
            <div class="gate-box">
                <h4>✦ Percabangan 2: Pembayaran Valid?</h4>
                <ul>
                    <li><strong>Tidak:</strong> Admin menolak pembayaran dan penghuni kembali melakukan pembayaran.</li>
                    <li><strong>Ya:</strong> Admin mengonfirmasi, status diperbarui jadi <strong>Lunas</strong>, lalu penghuni melihatnya.</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- 03. Tabel Rincian Aktivitas dengan Filter Aktor -->
    <section class="section-card">
        <div class="section-head">
            <h2 class="section-title"><span class="num-pill">03</span> Tabel Rincian Aktivitas</h2>
            <div class="filter-row">
                <button class="filter-chip active" onclick="filterRole('all', this)">Semua</button>
                <button class="filter-chip" onclick="filterRole('penghuni', this)">Penghuni</button>
                <button class="filter-chip" onclick="filterRole('sistem', this)">Sistem</button>
                <button class="filter-chip" onclick="filterRole('admin', this)">Admin</button>
            </div>
        </div>

        <div class="table-wrap">
            <table id="activityTable">
                <thead>
                    <tr>
                        <th>Langkah</th>
                        <th>Aktor</th>
                        <th>Aktivitas</th>
                        <th>Penjelasan Singkat</th>
                    </tr>
                </thead>
                <tbody>
                    <tr data-role="penghuni">
                        <td><strong>1–3</strong></td>
                        <td><span class="role-tag tag-penghuni">Penghuni</span></td>
                        <td>Buka Sistem &amp; Input Kredensial</td>
                        <td>Membuka aplikasi lalu memasukkan <em>username</em> dan <em>password</em>.</td>
                    </tr>
                    <tr data-role="sistem">
                        <td><strong>4–5</strong></td>
                        <td><span class="role-tag tag-sistem">Sistem</span></td>
                        <td>Validasi Login &amp; Arahkan Dashboard</td>
                        <td>Menampilkan pesan kesalahan jika gagal, atau mengarahkan ke <em>Dashboard</em> jika berhasil.</td>
                    </tr>
                    <tr data-role="penghuni">
                        <td><strong>6–10</strong></td>
                        <td><span class="role-tag tag-penghuni">Penghuni</span></td>
                        <td>Cek Tagihan, Bayar &amp; Kirim Bukti</td>
                        <td>Membuka menu Tagihan, melihat tagihan kos, membayar, lalu mengirim bukti pembayaran.</td>
                    </tr>
                    <tr data-role="admin">
                        <td><strong>11–14</strong></td>
                        <td><span class="role-tag tag-admin">Admin</span></td>
                        <td>Periksa &amp; Putuskan Validitas Bayar</td>
                        <td>Memeriksa bukti; menolak (kembali ke bayar) jika tidak valid atau mengonfirmasi jika valid.</td>
                    </tr>
                    <tr data-role="sistem">
                        <td><strong>15–17</strong></td>
                        <td><span class="role-tag tag-sistem">Sistem &amp; Penghuni</span></td>
                        <td>Perbarui &amp; Lihat Status Lunas</td>
                        <td>Sistem memperbarui status pembayaran dan penghuni melihat status <strong>Lunas</strong> hingga selesai.</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </section>

    <footer class="vision-box">
        <div class="tagline">ONE TEAM. ONE PROJECT. ONE VISION.</div>
        <div class="meta">KELOMPOK 7 • INFORMATIKA UNSAM • 2026</div>
    </footer>

</div>

<script>
    function openStage(index, btn) {
        document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
        document.querySelectorAll('.stage-panel').forEach(p => p.classList.remove('active'));
        btn.classList.add('active');
        document.getElementById('stage-' + index).classList.add('active');
    }

    function filterRole(role, btn) {
        document.querySelectorAll('.filter-chip').forEach(c => c.classList.remove('active'));
        btn.classList.add('active');
        document.querySelectorAll('#activityTable tbody tr').forEach(row => {
            if (role === 'all') {
                row.style.display = '';
            } else {
                const roles = row.getAttribute('data-role');
                row.style.display = roles.includes(role) ? '' : 'none';
            }
        });
    }
</script>
</body>
</html>
