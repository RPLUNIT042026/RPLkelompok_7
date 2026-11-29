<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Project Charter — Sistem Informasi Manajemen Kos Berbasis Web</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Space+Grotesk:wght@600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #0e0b16;
      --bg-card: rgba(24, 19, 38, 0.8);
      --bg-card-hover: rgba(35, 27, 56, 0.94);
      --border: rgba(173, 134, 224, 0.22);
      --accent-purple: #9b6dff;
      --accent-lilac: #d2adff;
      --accent-gold: #f4c150;
      --accent-teal: #5fd3b3;
      --accent-blue: #70a1ff;
      --accent-rose: #ff7b9c;
      --text-main: #f6f3fd;
      --text-muted: #b8aed0;
      --shadow: 0 22px 54px rgba(0, 0, 0, 0.48);
      --radius-lg: 24px;
      --radius-md: 16px;
      --radius-sm: 10px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      background:
        radial-gradient(circle at 14% 12%, rgba(155, 109, 255, 0.22), transparent 36%),
        radial-gradient(circle at 86% 16%, rgba(95, 211, 179, 0.12), transparent 34%),
        radial-gradient(circle at 50% 88%, rgba(244, 193, 80, 0.11), transparent 42%),
        var(--bg-dark);
      color: var(--text-main);
      line-height: 1.65;
      min-height: 100vh;
    }

    /* Sticky Topbar */
    .topbar {
      position: sticky;
      top: 0;
      z-index: 50;
      backdrop-filter: blur(16px);
      background: rgba(14, 11, 22, 0.8);
      border-bottom: 1px solid var(--border);
    }

    .topbar-inner {
      max-width: 1140px;
      margin: 0 auto;
      padding: 14px 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      flex-wrap: wrap;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      text-decoration: none;
      color: var(--text-main);
      font-family: 'Space Grotesk', sans-serif;
      font-weight: 700;
      letter-spacing: 0.4px;
    }

    .brand img {
      width: 38px;
      height: 38px;
      border-radius: 10px;
      object-fit: contain;
      padding: 4px;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid var(--border);
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }

    .nav-links a {
      color: var(--text-muted);
      text-decoration: none;
      font-size: 0.84rem;
      font-weight: 600;
      padding: 7px 11px;
      border-radius: var(--radius-sm);
      transition: all 0.2s ease;
    }

    .nav-links a:hover {
      color: var(--text-main);
      background: rgba(155, 109, 255, 0.16);
    }

    .container {
      max-width: 1140px;
      margin: 0 auto;
      padding: 40px 24px 76px;
    }

    /* Hero */
    .hero {
      text-align: center;
      padding: 46px 28px 42px;
      border-radius: var(--radius-lg);
      background: linear-gradient(145deg, rgba(155, 109, 255, 0.16), rgba(24, 19, 38, 0.9));
      border: 1px solid var(--border);
      box-shadow: var(--shadow);
      margin-bottom: 48px;
    }

    .hero-logo {
      width: 108px;
      height: 108px;
      object-fit: contain;
      border-radius: 24px;
      padding: 8px;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(210, 173, 255, 0.32);
      margin-bottom: 18px;
    }

    .hero h1 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: clamp(2.1rem, 4.6vw, 3.2rem);
      letter-spacing: 2px;
      margin-bottom: 14px;
      background: linear-gradient(90deg, #ffffff, var(--accent-lilac), var(--accent-gold));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .badges {
      display: flex;
      justify-content: center;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 18px;
    }

    .badge {
      font-size: 0.74rem;
      font-weight: 700;
      letter-spacing: 0.8px;
      text-transform: uppercase;
      padding: 6px 14px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.14);
    }

    .badge-charter { background: rgba(123, 75, 148, 0.42); color: #f2e2ff; }
    .badge-team    { background: rgba(201, 160, 220, 0.22); color: #ebd5f7; }
    .badge-year    { background: rgba(214, 168, 79, 0.22); color: #ffe5a3; }

    .hero-subtitle {
      max-width: 740px;
      margin: 0 auto 26px;
      color: var(--text-muted);
      font-size: 1.02rem;
    }

    .cta-group {
      display: flex;
      justify-content: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 11px 20px;
      border-radius: var(--radius-sm);
      font-weight: 700;
      font-size: 0.9rem;
      text-decoration: none;
      transition: transform 0.2s ease, background 0.2s ease, border-color 0.2s ease;
    }

    .btn-primary {
      background: linear-gradient(135deg, #8b5cf6, #6d28d9);
      color: #fff;
      box-shadow: 0 10px 24px rgba(109, 40, 217, 0.35);
    }

    .btn-primary:hover {
      transform: translateY(-2px);
    }

    .btn-secondary {
      background: rgba(255, 255, 255, 0.05);
      color: var(--text-main);
      border: 1px solid var(--border);
    }

    .btn-secondary:hover {
      background: rgba(255, 255, 255, 0.1);
      transform: translateY(-2px);
    }

    /* Sections */
    section {
      margin-bottom: 52px;
    }

    .section-header {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 18px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border);
    }

    .section-tag {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 0.85rem;
      font-weight: 700;
      padding: 5px 11px;
      border-radius: 8px;
      background: rgba(155, 109, 255, 0.18);
      color: var(--accent-lilac);
    }

    .section-header h2 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 1.42rem;
      letter-spacing: 0.4px;
    }

    .section-caption {
      color: var(--text-muted);
      font-size: 0.95rem;
      margin-bottom: 18px;
    }

    /* Cards & Grids */
    .card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 24px;
      box-shadow: var(--shadow);
      transition: transform 0.2s ease, background 0.2s ease, border-color 0.2s ease;
    }

    .card:hover {
      background: var(--bg-card-hover);
      border-color: rgba(210, 173, 255, 0.4);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 20px;
    }

    .grid-4 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 18px;
    }

    /* Info Grid */
    .info-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 16px;
    }

    .info-box {
      background: rgba(255, 255, 255, 0.025);
      border: 1px solid rgba(173, 134, 224, 0.16);
      border-radius: var(--radius-sm);
      padding: 16px 18px;
    }

    .info-label {
      font-size: 0.74rem;
      text-transform: uppercase;
      letter-spacing: 0.9px;
      font-weight: 700;
      color: var(--accent-lilac);
      margin-bottom: 6px;
    }

    .info-value {
      font-weight: 600;
      color: var(--text-main);
      font-size: 0.96rem;
    }

    /* Details / Accordion */
    details {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 20px 24px;
      box-shadow: var(--shadow);
    }

    summary {
      cursor: pointer;
      font-family: 'Space Grotesk', sans-serif;
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--accent-gold);
      list-style: none;
    }

    summary::-webkit-details-marker {
      display: none;
    }

    .details-body {
      margin-top: 14px;
      color: var(--text-muted);
      display: grid;
      gap: 12px;
    }

    .details-body p strong {
      color: var(--text-main);
    }

    /* Tables */
    .table-wrap {
      overflow-x: auto;
      border-radius: var(--radius-md);
      border: 1px solid var(--border);
      background: var(--bg-card);
      box-shadow: var(--shadow);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
    }

    th, td {
      padding: 15px 18px;
      border-bottom: 1px solid rgba(173, 134, 224, 0.14);
      vertical-align: top;
      font-size: 0.94rem;
    }

    th {
      background: rgba(155, 109, 255, 0.16);
      color: #fff;
      font-family: 'Space Grotesk', sans-serif;
      font-size: 0.85rem;
      text-transform: uppercase;
      letter-spacing: 0.6px;
    }

    tr:last-child td {
      border-bottom: none;
    }

    tr:hover td {
      background: rgba(255, 255, 255, 0.025);
    }

    .pill {
      display: inline-block;
      font-family: 'Space Grotesk', sans-serif;
      font-size: 0.8rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 999px;
      background: rgba(244, 193, 80, 0.16);
      color: var(--accent-gold);
    }

    /* Lists & Cards */
    .list-clean {
      list-style: none;
      display: grid;
      gap: 10px;
    }

    .list-clean li {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      color: var(--text-muted);
      font-size: 0.94rem;
    }

    .list-clean li strong {
      color: var(--text-main);
    }

    .scope-in-title {
      color: var(--accent-teal);
      font-family: 'Space Grotesk', sans-serif;
      margin-bottom: 14px;
      font-size: 1.05rem;
    }

    .scope-out-title {
      color: var(--accent-rose);
      font-family: 'Space Grotesk', sans-serif;
      margin-bottom: 14px;
      font-size: 1.05rem;
    }

    .role-card {
      text-align: center;
      padding: 24px 18px;
    }

    .role-icon {
      font-size: 2rem;
      margin-bottom: 10px;
      display: block;
    }

    .role-badge {
      display: inline-block;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.7px;
      text-transform: uppercase;
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 12px;
      background: rgba(155, 109, 255, 0.2);
      color: var(--accent-lilac);
    }

    .role-card h3 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 1rem;
      margin-bottom: 8px;
      color: #fff;
    }

    .role-card p {
      font-size: 0.9rem;
      color: var(--text-muted);
    }

    .note-muted {
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-top: 10px;
      font-style: italic;
    }

    /* Footer */
    .footer {
      text-align: center;
      padding: 38px 24px;
      border-radius: var(--radius-lg);
      background: var(--bg-card);
      border: 1px solid var(--border);
      box-shadow: var(--shadow);
    }

    .footer img {
      width: 84px;
      height: 84px;
      object-fit: contain;
      border-radius: 18px;
      padding: 6px;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid var(--border);
      margin-bottom: 14px;
    }

    .footer-tagline {
      font-family: 'Space Grotesk', sans-serif;
      letter-spacing: 2px;
      font-size: 0.98rem;
      color: var(--accent-lilac);
      margin-bottom: 8px;
    }

    .footer-meta {
      color: var(--text-muted);
      font-size: 0.9rem;
      margin-bottom: 18px;
    }
  </style>
</head>
<body>

  <header class="topbar">
    <div class="topbar-inner">
      <a class="brand" href="#top">
        <img src="logo.png" alt="Logo Proyek">
        <span>CHARTER • KELOMPOK 07</span>
      </a>
      <nav class="nav-links">
        <a href="#info-umum">01. Info Umum</a>
        <a href="#latar-belakang">02. Latar Belakang</a>
        <a href="#tujuan">03. Tujuan</a>
        <a href="#ruang-lingkup">04. Ruang Lingkup</a>
        <a href="#deliverables">05. Deliverables</a>
        <a href="#tim">06. Tim & Peran</a>
        <a href="#teknologi">07. Teknologi</a>
        <a href="#sumber-daya">08. Sumber Daya</a>
        <a href="#persetujuan">09. Persetujuan</a>
      </nav>
    </div>
  </header>

  <main class="container" id="top">

    <!-- HERO -->
    <section class="hero">
      <img class="hero-logo" src="logo.png" alt="Logo Sistem Informasi Manajemen Kos">
      <h1>✦ PROJECT CHARTER ✦</h1>
      <div class="badges">
        <span class="badge badge-charter">Project Charter • v1.0</span>
        <span class="badge badge-team">Team 07 • Informatika Unsam</span>
        <span class="badge badge-year">21 November 2026</span>
      </div>
      <p class="hero-subtitle">
        <strong>Sistem Informasi Manajemen Kos Berbasis Web</strong> — <em>Our Blueprint, Our Journey, Our Innovation.</em> Dokumen acuan awal bagi Kelompok Proyek dalam merencanakan dan mengembangkan aplikasi manajemen kos yang terpusat, rapi, dan mudah diakses melalui peramban.
      </p>
      <div class="cta-group">
        <a class="btn btn-primary" href="#tim">Lihat Struktur Tim</a>
        <a class="btn btn-secondary" href="README.md">⌂ Home</a>
        <a class="btn btn-secondary" href="PROJECT_PROFILE.md">← Project Profile</a>
      </div>
    </section>

    <!-- 01. INFORMASI UMUM PROYEK -->
    <section id="info-umum">
      <div class="section-header">
        <span class="section-tag">01</span>
        <h2>🟣 Informasi Umum Proyek</h2>
      </div>
      <div class="card">
        <div class="info-grid">
          <div class="info-box">
            <div class="info-label">Nama Proyek</div>
            <div class="info-value">Sistem Informasi Manajemen Kos Berbasis Web</div>
          </div>
          <div class="info-box">
            <div class="info-label">Jenis Proyek</div>
            <div class="info-value">Pengembangan sistem informasi berbasis web</div>
          </div>
          <div class="info-box">
            <div class="info-label">Dosen Pengampu</div>
            <div class="info-value">Cut Alna Fadhillah, S.Kom., M.Sc.</div>
          </div>
          <div class="info-box">
            <div class="info-label">Ketua / Project Manager</div>
            <div class="info-value">Supendi (24054119)</div>
          </div>
          <div class="info-box">
            <div class="info-label">Tim Proyek</div>
            <div class="info-value">Difa Hani Sakila, Mardhatilla, dan Ridho Agung Sadiva</div>
          </div>
          <div class="info-box">
            <div class="info-label">Organisasi / Institusi</div>
            <div class="info-value">Kelompok Proyek – Program Studi Informatika, Fakultas Sains dan Teknologi, Universitas Samudra Langsa</div>
          </div>
          <div class="info-box">
            <div class="info-label">Tanggal Penyusunan</div>
            <div class="info-value">21 November 2026</div>
          </div>
          <div class="info-box">
            <div class="info-label">Versi Dokumen</div>
            <div class="info-value">1.0</div>
          </div>
        </div>
      </div>
    </section>

    <!-- 02. LATAR BELAKANG -->
    <section id="latar-belakang">
      <div class="section-header">
        <span class="section-tag">02</span>
        <h2>🟣 Latar Belakang Proyek</h2>
      </div>
      <details open>
        <summary>✦ Mengapa sistem ini dibutuhkan & bagaimana usulan solusinya?</summary>
        <div class="details-body">
          <p>
            Pengelolaan rumah kos membutuhkan pencatatan data kamar, penghuni, pembayaran sewa, dan keluhan secara teratur. Jika seluruh proses dilakukan secara manual, pengelola dapat mengalami kesulitan dalam mencari data, memantau ketersediaan kamar, mengetahui status pembayaran, serta menyusun laporan.
          </p>
          <p>
            <strong>Usulan Solusi:</strong> Berdasarkan kebutuhan tersebut, kelompok mengusulkan pengembangan <strong>Sistem Informasi Manajemen Kos Berbasis Web</strong>. Sistem ini diharapkan membantu pengelola kos mengelola informasi secara terpusat, lebih rapi, dan mudah diakses melalui peramban.
          </p>
        </div>
      </details>
    </section>

    <!-- 03. TUJUAN PROYEK -->
    <section id="tujuan">
      <div class="section-header">
        <span class="section-tag">03</span>
        <h2>🟡 Tujuan Proyek</h2>
      </div>
      <p class="section-caption"><em>Our Goals, Our Direction.</em></p>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th style="width: 150px;">Our Goals</th>
              <th>Deskripsi Tujuan</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><span class="pill">🎯 GOAL 01</span></td>
              <td>Membangun aplikasi web untuk membantu pengelolaan data kos.</td>
            </tr>
            <tr>
              <td><span class="pill">🏠 GOAL 02</span></td>
              <td>Mempermudah pencatatan data kamar dan penghuni.</td>
            </tr>
            <tr>
              <td><span class="pill">💳 GOAL 03</span></td>
              <td>Membantu pengelola memantau pembayaran sewa dan status tunggakan.</td>
            </tr>
            <tr>
              <td><span class="pill">📩 GOAL 04</span></td>
              <td>Menyediakan pencatatan keluhan penghuni.</td>
            </tr>
            <tr>
              <td><span class="pill">📊 GOAL 05</span></td>
              <td>Menghasilkan laporan pengelolaan kos secara lebih terstruktur.</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- 04. RUANG LINGKUP PROYEK -->
    <section id="ruang-lingkup">
      <div class="section-header">
        <span class="section-tag">04</span>
        <h2>🟢 Ruang Lingkup Proyek</h2>
      </div>
      <p class="section-caption"><strong>What We Build & What We Manage</strong> — batasan fitur yang masuk dan yang berada di luar cakupan proyek.</p>
      <div class="grid-2">
        <div class="card">
          <h3 class="scope-in-title">✅ Ruang Lingkup yang Termasuk</h3>
          <ul class="list-clean">
            <li><span>🔐</span><span>Autentikasi dan login untuk pengguna yang berwenang.</span></li>
            <li><span>📈</span><span>Dashboard ringkasan informasi kos.</span></li>
            <li><span>🏠</span><span>Pengelolaan data kamar, termasuk status tersedia atau terisi.</span></li>
            <li><span>👥</span><span>Pengelolaan data penghuni.</span></li>
            <li><span>💰</span><span>Pencatatan pembayaran sewa dan status pembayaran.</span></li>
            <li><span>📩</span><span>Pencatatan serta pemantauan keluhan penghuni.</span></li>
            <li><span>📑</span><span>Pembuatan laporan sederhana terkait kamar, penghuni, dan pembayaran.</span></li>
          </ul>
        </div>
        <div class="card">
          <h3 class="scope-out-title">🚫 Di Luar Ruang Lingkup</h3>
          <ul class="list-clean">
            <li><span>📱</span><span>Aplikasi mobile Android atau iOS khusus.</span></li>
            <li><span>🏦</span><span>Integrasi otomatis dengan bank atau payment gateway.</span></li>
            <li><span>🔑</span><span>Integrasi dengan perangkat IoT atau smart lock.</span></li>
            <li><span>🛒</span><span>Layanan pemesanan kamar publik dengan pembayaran daring.</span></li>
          </ul>
        </div>
      </div>
    </section>

    <!-- 05. HASIL / DELIVERABLES PROYEK -->
    <section id="deliverables">
      <div class="section-header">
        <span class="section-tag">05</span>
        <h2>🟢 Hasil / Deliverables Proyek</h2>
      </div>
      <div class="card">
        <ul class="list-clean">
          <li><span>📄</span><span><strong>Dokumen Kebutuhan & Perancangan:</strong> Dokumen kebutuhan dan perancangan sistem.</span></li>
          <li><span>📐</span><span><strong>Diagram Perancangan:</strong> Diagram perancangan, seperti use case, activity diagram, dan class diagram.</span></li>
          <li><span>🌐</span><span><strong>Aplikasi Web:</strong> Aplikasi Sistem Informasi Manajemen Kos Berbasis Web.</span></li>
          <li><span>🗄️</span><span><strong>Basis Data:</strong> Database untuk menyimpan data kamar, penghuni, pembayaran, dan keluhan.</span></li>
          <li><span>🧪</span><span><strong>Dokumentasi & Pengujian:</strong> Dokumentasi penggunaan dan pengujian aplikasi.</span></li>
          <li><span>🐙</span><span><strong>Repositori Kode:</strong> Repositori GitHub yang berisi kode sumber dan riwayat kontribusi anggota.</span></li>
        </ul>
      </div>
    </section>

    <!-- 06. STRUKTUR TIM & TANGGUNG JAWAB -->
    <section id="tim">
      <div class="section-header">
        <span class="section-tag">06</span>
        <h2>🔵 Struktur Tim & Tanggung Jawab</h2>
      </div>
      <p class="section-caption"><em>Different Roles, One Direction.</em></p>

      <div class="table-wrap" style="margin-bottom: 22px;">
        <table>
          <thead>
            <tr>
              <th>Nama / NIM</th>
              <th>Jabatan</th>
              <th>Tanggung Jawab Utama</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>👑 <strong>Supendi</strong><br><span style="color: var(--text-muted); font-size: 0.85rem;">240504119</span></td>
              <td>Ketua Kelompok / Project Manager</td>
              <td>Mengoordinasikan tim, membagi tugas, memantau progres, mengelola komunikasi, dan memastikan target proyek tercapai.</td>
            </tr>
            <tr>
              <td>📝 <strong>Difa Hani Sakila</strong><br><span style="color: var(--text-muted); font-size: 0.85rem;">250504130</span></td>
              <td>Sekretaris / Analis Sistem</td>
              <td>Menyusun dokumen, mengumpulkan kebutuhan pengguna, menganalisis proses bisnis, dan mendokumentasikan hasil analisis.</td>
            </tr>
            <tr>
              <td>💻 <strong>Mardhatilla</strong><br><span style="color: var(--text-muted); font-size: 0.85rem;">250504131</span></td>
              <td>Programmer / Developer</td>
              <td>Mengembangkan fitur aplikasi, membuat dan menghubungkan database, serta melakukan perbaikan program.</td>
            </tr>
            <tr>
              <td>🎨 <strong>Ridho Agung Sadiva</strong><br><span style="color: var(--text-muted); font-size: 0.85rem;">240504117</span></td>
              <td>UI/UX Designer / Dokumentasi</td>
              <td>Merancang tampilan antarmuka, menjaga kemudahan penggunaan, membantu pengujian tampilan, dan menyusun dokumentasi visual.</td>
            </tr>
          </tbody>
        </table>
      </div>

      <div class="grid-4">
        <div class="card role-card">
          <span class="role-icon">👑</span>
          <span class="role-badge">Project Manager</span>
          <h3>Supendi</h3>
          <p>Mengoordinasikan tim, membagi tugas, memantau progres, mengelola komunikasi, dan memastikan target proyek tercapai.</p>
        </div>
        <div class="card role-card">
          <span class="role-icon">📝</span>
          <span class="role-badge">Sekretaris & Analis</span>
          <h3>Difa Hani Sakila</h3>
          <p>Menyusun dokumen, mengumpulkan kebutuhan pengguna, menganalisis proses bisnis, dan mendokumentasikan hasil analisis.</p>
        </div>
        <div class="card role-card">
          <span class="role-icon">💻</span>
          <span class="role-badge">Programmer</span>
          <h3>Mardhatilla</h3>
          <p>Mengembangkan fitur aplikasi, membuat dan menghubungkan database, serta melakukan perbaikan program.</p>
        </div>
        <div class="card role-card">
          <span class="role-icon">🎨</span>
          <span class="role-badge">UI/UX & Dokumentasi</span>
          <h3>Ridho Agung Sadiva</h3>
          <p>Merancang tampilan antarmuka, menjaga kemudahan penggunaan, membantu pengujian tampilan, dan menyusun dokumentasi visual.</p>
        </div>
      </div>
    </section>

    <!-- 07. TEKNOLOGI YANG DIRENCANAKAN -->
    <section id="teknologi">
      <div class="section-header">
        <span class="section-tag">07</span>
        <h2>🟣 Teknologi yang Direncanakan</h2>
      </div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th style="width: 260px;">Komponen</th>
              <th>Teknologi</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>🚀 <strong>Framework</strong></td>
              <td>Laravel</td>
            </tr>
            <tr>
              <td>🐘⚡ <strong>Bahasa Pemrograman</strong></td>
              <td>PHP, JavaScript</td>
            </tr>
            <tr>
              <td>🗄️ <strong>Database</strong></td>
              <td>MySQL</td>
            </tr>
            <tr>
              <td>🎨 <strong>Tampilan</strong></td>
              <td>HTML, CSS, Bootstrap</td>
            </tr>
            <tr>
              <td>💻 <strong>Editor</strong></td>
              <td>Visual Studio Code</td>
            </tr>
            <tr>
              <td>🖥️ <strong>Server Lokal</strong></td>
              <td>XAMPP (terutama MySQL/phpMyAdmin; penggunaan PHP mengikuti versi yang kompatibel)</td>
            </tr>
            <tr>
              <td>🔄 <strong>Kolaborasi & Version Control</strong></td>
              <td>Git dan GitHub</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- 08. KEBUTUHAN DAN SUMBER DAYA -->
    <section id="sumber-daya">
      <div class="section-header">
        <span class="section-tag">08</span>
        <h2>🟠 Kebutuhan dan Sumber Daya</h2>
      </div>
      <div class="card">
        <ul class="list-clean">
          <li><span>💻</span><span>Perangkat komputer atau laptop yang dapat menjalankan lingkungan pengembangan.</span></li>
          <li><span>🧰</span><span>Perangkat lunak: PHP, Composer, Laravel, MySQL, Visual Studio Code, Git, dan browser.</span></li>
          <li><span>🌐</span><span>Koneksi internet untuk kolaborasi dan penggunaan GitHub.</span></li>
          <li><span>🗂️</span><span>Data contoh kamar, penghuni, pembayaran, dan keluhan untuk pengembangan serta pengujian.</span></li>
        </ul>
      </div>
    </section>

    <!-- 09. PERSETUJUAN PROYEK -->
    <section id="persetujuan">
      <div class="section-header">
        <span class="section-tag">09</span>
        <h2>🏆 Persetujuan Proyek</h2>
      </div>
      <details open>
        <summary>✦ Komitmen & Persetujuan Tim Proyek</summary>
        <div class="details-body">
          <p>
            Dengan adanya Project Charter ini, seluruh anggota kelompok menyatakan memahami tujuan, ruang lingkup, tanggung jawab, hasil yang diharapkan, dan rencana pelaksanaan proyek <strong>Sistem Informasi Manajemen Kos Berbasis Web</strong>. Perubahan terhadap ruang lingkup atau jadwal akan dibahas dan disepakati bersama oleh anggota kelompok.
          </p>
        </div>
      </details>
    </section>

    <!-- FOOTER -->
    <footer class="footer">
      <img src="logo.png" alt="Logo Footer">
      <div class="footer-tagline">ONE TEAM. ONE PROJECT. ONE VISION.</div>
      <div class="footer-meta"><strong>KELOMPOK 7</strong> • Program Studi Informatika, Universitas Samudra • 2026</div>
      <div class="cta-group">
        <a class="btn btn-secondary" href="#top">↑ Kembali ke Atas</a>
        <a class="btn btn-secondary" href="README.md">⌂ Home</a>
        <a class="btn btn-secondary" href="PROJECT_PROFILE.md">← Project Profile</a>
      </div>
    </footer>

  </main>

</body>
</html>
