# WEB-viendra<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>UINStudent - Portal Akademik Mahasiswa</title>
  <style>
    :root {
      --green: #0b7a38;
      --green-dark: #075827;
      --gold: #c59b17;
      --gold-light: #fef3c7;
      --blue: #0369a1;
      --blue-bright: #0284c7;
      --bg: #f2f7f5;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #526071;
      --border: #d9e5df;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", Roboto, Arial, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
    }

    /* ================= HALAMAN LOGIN ================= */
    #login-view {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      background: linear-gradient(135deg, var(--green-dark) 0%, var(--blue) 58%, #075985 100%);
    }

    .login-card {
      width: 100%;
      max-width: 420px;
      background: var(--card);
      border-radius: 18px;
      padding: 32px 28px;
      border-top: 5px solid var(--gold);
      box-shadow: 0 22px 48px rgba(7, 88, 39, 0.28);
    }

    .login-brand {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 20px;
    }

    .logo-uin-img {
      width: 48px;
      height: 48px;
      object-fit: contain;
      border-radius: 10px;
      background: #fff;
      padding: 3px;
      border: 1.5px solid var(--gold);
      flex-shrink: 0;
    }

    .login-brand h1 {
      font-size: 21px;
      color: var(--green-dark);
    }

    .login-brand p {
      font-size: 12px;
      color: var(--blue);
      font-weight: 600;
    }

    .login-title {
      font-size: 18px;
      font-weight: 700;
      margin-bottom: 6px;
      color: var(--text);
    }

    .login-subtitle {
      font-size: 13px;
      color: var(--muted);
      margin-bottom: 20px;
    }

    .form-group {
      margin-bottom: 14px;
    }

    .form-group label {
      display: block;
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 6px;
      color: var(--green-dark);
    }

    .form-group input,
    .form-group select {
      width: 100%;
      padding: 11px 13px;
      border: 1px solid #cbd5e1;
      border-radius: 10px;
      font-size: 14px;
      outline: none;
      background: #fff;
    }

    .form-group input:focus,
    .form-group select:focus {
      border-color: var(--blue-bright);
      box-shadow: 0 0 0 3px rgba(2, 132, 199, 0.16);
    }

    .btn-primary {
      width: 100%;
      padding: 12px;
      border: none;
      border-radius: 10px;
      background: linear-gradient(90deg, var(--green) 0%, var(--blue) 100%);
      color: #fff;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
      border-bottom: 2px solid var(--gold);
      transition: filter 0.2s;
    }

    .btn-primary:hover {
      filter: brightness(1.06);
    }

    .login-hint {
      margin-top: 14px;
      padding: 10px 12px;
      background: #f0fdf4;
      border: 1px solid #bbf7d0;
      border-left: 4px solid var(--gold);
      border-radius: 10px;
      font-size: 12px;
      color: var(--green-dark);
      line-height: 1.5;
    }

    .error-msg {
      color: var(--green-dark);
      background: var(--gold-light);
      border: 1px solid var(--gold);
      padding: 8px 10px;
      border-radius: 8px;
      font-size: 12px;
      margin-bottom: 10px;
      display: none;
    }

    /* ================= LAYOUT DASHBOARD ================= */
    #dashboard-view {
      display: none;
      min-height: 100vh;
    }

    .app-shell {
      display: flex;
      min-height: 100vh;
    }

    .sidebar {
      width: 250px;
      background: var(--card);
      border-right: 2px solid var(--border);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 18px 14px;
      flex-shrink: 0;
    }

    .sidebar-logo {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 6px 8px 16px;
      border-bottom: 2px solid var(--gold-light);
      margin-bottom: 14px;
    }

    .sidebar-logo .title {
      font-weight: 800;
      color: var(--green-dark);
      font-size: 17px;
    }

    .sidebar-logo .sub {
      font-size: 10px;
      letter-spacing: 0.6px;
      color: var(--blue);
      font-weight: 700;
    }

    .menu-label {
      font-size: 11px;
      font-weight: 800;
      color: var(--gold);
      padding: 8px 10px;
      letter-spacing: 0.6px;
    }

    .nav-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 12px;
      border-radius: 10px;
      color: var(--text);
      font-size: 14px;
      font-weight: 600;
      margin-bottom: 5px;
      cursor: pointer;
      border: 1px solid transparent;
      background: transparent;
      width: 100%;
      text-align: left;
    }

    .nav-item:hover {
      background: #f0fdf4;
      color: var(--green-dark);
    }

    .nav-item.active {
      background: linear-gradient(90deg, #dcfce7 0%, #e0f2fe 100%);
      color: var(--green-dark);
      border-color: var(--gold);
      font-weight: 700;
    }

    .logout-btn {
      margin-top: 16px;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid var(--gold);
      background: var(--gold-light);
      color: var(--green-dark);
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      width: 100%;
    }

    .logout-btn:hover {
      background: #fde68a;
    }

    .main-area {
      flex: 1;
      display: flex;
      flex-direction: column;
      min-width: 0;
    }

    .topbar {
      background: var(--card);
      border-bottom: 3px solid var(--gold);
      padding: 12px 22px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .topbar-left {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .menu-toggle {
      display: none;
      border: 1px solid var(--green);
      background: #f0fdf4;
      color: var(--green-dark);
      padding: 7px 10px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 16px;
    }

    .univ-badge {
      font-size: 11px;
      color: var(--green);
      font-weight: 700;
    }

    .univ-name {
      font-size: 14px;
      font-weight: 800;
      color: var(--blue);
    }

    .topbar-right {
      display: flex;
      align-items: center;
      gap: 10px;
      cursor: pointer;
      padding: 5px 10px;
      border-radius: 10px;
      border: 1px solid transparent;
    }

    .topbar-right:hover {
      background: #f0fdf4;
      border-color: var(--gold);
    }

    .user-meta {
      text-align: right;
    }

    .user-meta .name {
      font-size: 13px;
      font-weight: 700;
      color: var(--text);
    }

    .user-meta .nim {
      font-size: 11px;
      color: var(--blue);
      font-weight: 600;
    }

    .avatar-circle {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--green) 0%, var(--blue) 100%);
      border: 2px solid var(--gold);
      color: #fff;
      font-weight: 800;
      font-size: 13px;
      display: grid;
      place-items: center;
    }

    .content {
      padding: 20px 22px 36px;
      max-width: 1280px;
      width: 100%;
      margin: 0 auto;
    }

    .welcome-banner {
      background: linear-gradient(100deg, var(--green-dark) 0%, var(--green) 45%, var(--blue) 100%);
      color: #fff;
      border-radius: 16px;
      padding: 18px 22px;
      border-bottom: 4px solid var(--gold);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 18px;
    }

    .welcome-banner h2 {
      font-size: 18px;
      margin-bottom: 4px;
    }

    .welcome-banner p {
      font-size: 13px;
      opacity: 0.95;
    }

    .btn-light {
      background: var(--gold-light);
      color: var(--green-dark);
      border: 1.5px solid var(--gold);
      padding: 9px 14px;
      border-radius: 9px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
    }

    .btn-light:hover {
      background: #fde68a;
    }

    .grid-main {
      display: grid;
      grid-template-columns: 310px 1fr;
      gap: 18px;
      align-items: start;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      overflow: hidden;
    }

    .profile-header-bg {
      height: 78px;
      background: linear-gradient(90deg, var(--green) 0%, var(--blue) 100%);
      border-bottom: 3px solid var(--gold);
    }

    .profile-body {
      padding: 0 18px 18px;
      text-align: center;
    }

    .big-avatar {
      width: 74px;
      height: 74px;
      border-radius: 50%;
      background: var(--green-dark);
      color: #fff;
      font-size: 24px;
      font-weight: 800;
      display: grid;
      place-items: center;
      margin: -37px auto 10px;
      border: 4px solid var(--gold);
    }

    .profile-name {
      font-size: 16px;
      font-weight: 800;
      color: var(--text);
    }

    .profile-email {
      font-size: 12px;
      color: var(--muted);
      margin: 3px 0 10px;
    }

    .nim-pill {
      display: inline-block;
      background: #e0f2fe;
      color: var(--blue);
      border: 1px solid #bae6fd;
      font-size: 12px;
      font-weight: 700;
      padding: 5px 12px;
      border-radius: 999px;
    }

    .btn-outline-sm {
      margin-top: 10px;
      padding: 6px 12px;
      border-radius: 8px;
      border: 1px solid var(--green);
      background: #f0fdf4;
      color: var(--green-dark);
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
    }

    .btn-outline-sm:hover {
      background: #dcfce7;
    }

    .guide-box {
      text-align: left;
      margin-top: 18px;
      padding-top: 14px;
      border-top: 1px solid var(--border);
    }

    .guide-title {
      font-size: 12px;
      font-weight: 800;
      color: var(--green-dark);
      margin-bottom: 10px;
    }

    .guide-item {
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-left: 3px solid var(--gold);
      border-radius: 10px;
      margin-bottom: 8px;
      font-size: 13px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      cursor: pointer;
      background: #fff;
      width: 100%;
      text-align: left;
    }

    .guide-item:hover {
      background: #f0fdf4;
    }

    .guide-item small {
      display: block;
      font-size: 11px;
      color: var(--muted);
    }

    .service-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
      margin-bottom: 18px;
    }

    .service-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-top: 4px solid var(--green);
      border-radius: 16px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
      cursor: pointer;
      transition: transform 0.15s, box-shadow 0.15s, border-color 0.15s;
      text-align: left;
      width: 100%;
    }

    .service-card:nth-child(2) {
      border-top-color: var(--gold);
    }

    .service-card:nth-child(3) {
      border-top-color: var(--blue-bright);
    }

    .service-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 22px rgba(3, 105, 161, 0.1);
    }

    .service-card h3 {
      font-size: 15px;
      margin-bottom: 4px;
      color: var(--text);
    }

    .service-card p {
      font-size: 12px;
      color: var(--muted);
      line-height: 1.45;
    }

    .service-link {
      font-size: 13px;
      font-weight: 700;
      color: var(--blue);
    }

    .panel-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 18px;
      margin-bottom: 18px;
    }

    .panel-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
      flex-wrap: wrap;
    }

    .panel-header h3 {
      font-size: 15px;
      color: var(--green-dark);
    }

    .badge-wajib {
      background: var(--gold-light);
      color: #854d0e;
      border: 1px solid var(--gold);
      font-size: 11px;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 999px;
    }

    .badge-info {
      background: #e0f2fe;
      color: var(--blue);
      border: 1px solid #bae6fd;
      font-size: 11px;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 999px;
    }

    .rule-row {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      padding: 11px 12px;
      border-radius: 10px;
      background: #f8fafc;
      border-left: 3px solid var(--green);
      margin-bottom: 8px;
      font-size: 13px;
    }

    .rule-num {
      width: 24px;
      height: 24px;
      border-radius: 50%;
      background: var(--blue);
      color: #fff;
      font-size: 12px;
      font-weight: 700;
      display: grid;
      place-items: center;
      flex-shrink: 0;
    }

    .data-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }

    .data-table th,
    .data-table td {
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
      text-align: left;
    }

    .data-table th {
      background: #f0fdf4;
      font-weight: 700;
      color: var(--green-dark);
      font-size: 12px;
    }

    .clickable-row {
      cursor: pointer;
    }

    .clickable-row:hover {
      background: #f0f9ff;
    }

    .status-pill {
      display: inline-block;
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
    }

    .status-open {
      background: #dcfce7;
      color: var(--green-dark);
      border: 1px solid #86efac;
    }

    .status-wait {
      background: var(--gold-light);
      color: #854d0e;
      border: 1px solid var(--gold);
    }

    .btn-action {
      padding: 6px 11px;
      border-radius: 8px;
      border: none;
      background: var(--green);
      color: #fff;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
    }

    .btn-action:hover {
      background: var(--blue);
    }

    .form-grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    .day-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 12px;
    }

    .day-btn {
      padding: 6px 12px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: #fff;
      color: var(--text);
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
    }

    .day-btn.active {
      background: linear-gradient(90deg, var(--green) 0%, var(--blue) 100%);
      color: #fff;
      border-color: var(--gold);
    }

    .toast-banner {
      display: none;
      margin-bottom: 14px;
      padding: 10px 14px;
      border-radius: 10px;
      background: #dcfce7;
      border-left: 4px solid var(--gold);
      color: var(--green-dark);
      font-size: 13px;
      font-weight: 700;
    }

    @media (max-width: 960px) {
      .grid-main {
        grid-template-columns: 1fr;
      }
      .service-grid {
        grid-template-columns: 1fr;
      }
      .form-grid-2 {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 768px) {
      .menu-toggle {
        display: inline-block;
      }
      .sidebar {
        position: fixed;
        left: -265px;
        top: 0;
        bottom: 0;
        z-index: 50;
        transition: left 0.25s ease;
      }
      .sidebar.open {
        left: 0;
      }
    }
  </style>
</head>
<body>

  <!-- ================= LOGIN VIEW ================= -->
  <section id="login-view">
    <div class="login-card">
      <div class="login-brand">
        <img
          src="https://i.pinimg.com/736x/df/19/c3/df19c3aa9073f0894d3a0f22468888f0.jpg"
          alt="Logo UIN"
          class="logo-uin-img"
        />
        <div>
          <h1>UINStudent</h1>
          <p>Portal Akademik Mahasiswa</p>
        </div>
      </div>

      <div class="login-title">Masuk ke Akun Mahasiswa</div>
      <div class="login-subtitle">Gunakan email atau NIM dan kata sandi Anda.</div>

      <form id="login-form">
        <div class="form-group">
          <label for="login-identity">Email atau NIM</label>
          <input
            type="text"
            id="login-identity"
            value="157257527@uinscc.id"
            placeholder="Contoh: 157257527@uinscc.id atau 157257527"
            required
          />
        </div>

        <div class="form-group">
          <label for="login-password">Kata Sandi</label>
          <input
            type="password"
            id="login-password"
            value="123456"
            placeholder="Masukkan kata sandi"
            required
          />
        </div>

        <div class="error-msg" id="login-error">Email/NIM atau kata sandi tidak boleh kosong.</div>
        <button type="submit" class="btn-primary">Log In</button>
      </form>

      <div class="login-hint">
        <strong>Akun Demo:</strong><br />
        Email/NIM: <code>157257527@uinscc.id</code> atau <code>157257527</code><br />
        Password: apa saja (minimal 1 karakter)
      </div>
    </div>
  </section>

  <!-- ================= DASHBOARD VIEW ================= -->
  <section id="dashboard-view">
    <div class="app-shell">
      <aside class="sidebar" id="sidebar">
        <div>
          <div class="sidebar-logo">
            <img
              src="https://i.pinimg.com/736x/df/19/c3/df19c3aa9073f0894d3a0f22468888f0.jpg"
              alt="Logo UIN"
              class="logo-uin-img"
            />
            <div>
              <div class="title">UINStudent</div>
              <div class="sub">PORTAL MAHASISWA</div>
            </div>
          </div>

          <div class="menu-label">MENU UTAMA</div>
          <button class="nav-item active" data-menu="dashboard" onclick="selectMenu('dashboard', this)">
            <span>Dashboard</span><span>›</span>
          </button>
          <button class="nav-item" data-menu="profil" onclick="selectMenu('profil', this)">
            <span>Profil</span><span>›</span>
          </button>
          <button class="nav-item" data-menu="ujian" onclick="selectMenu('ujian', this)">
            <span>Ujian</span><span>›</span>
          </button>
          <button class="nav-item" data-menu="jadwal" onclick="selectMenu('jadwal', this)">
            <span>Jadwal Kuliah</span><span>›</span>
          </button>
        </div>

        <button class="logout-btn" onclick="logout()">Keluar</button>
      </aside>

      <div class="main-area">
        <header class="topbar">
          <div class="topbar-left">
            <button class="menu-toggle" onclick="toggleSidebar()">☰</button>
            <div>
              <div class="univ-badge">PORTAL AKADEMIK MAHASISWA</div>
              <div class="univ-name">UINStudent</div>
            </div>
          </div>

          <div class="topbar-right" onclick="selectMenu('profil')" title="Klik untuk buka Profil">
            <div class="user-meta">
              <div class="name" id="top-name">VIENDRA PRATAMA</div>
              <div class="nim" id="top-nim">NIM 157257527</div>
            </div>
            <div class="avatar-circle" id="top-avatar">VP</div>
          </div>
        </header>

        <main class="content">
          <div class="toast-banner" id="toast-banner"></div>

          <div class="welcome-banner">
            <div>
              <h2 id="welcome-title">Selamat Datang, VIENDRA PRATAMA</h2>
              <p id="welcome-sub">Email: 157257527@uinscc.id • NIM: 157257527</p>
            </div>
            <button class="btn-light" onclick="selectMenu('profil')">Buka &amp; Edit Profil</button>
          </div>

          <div class="grid-main">
            <!-- Kartu Profil & Panduan -->
            <div class="card">
              <div class="profile-header-bg"></div>
              <div class="profile-body">
                <div class="big-avatar" id="card-avatar">VP</div>
                <div class="profile-name" id="card-name">VIENDRA PRATAMA</div>
                <div class="profile-email" id="card-email">157257527@uinscc.id</div>
                <span class="nim-pill" id="card-nim">NIM: 157257527</span>
                <div>
                  <button class="btn-outline-sm" onclick="selectMenu('profil')">Kelola Profil ›</button>
                </div>

                <div class="guide-box">
                  <div class="guide-title">PANDUAN MAHASISWA</div>
                  <button class="guide-item" onclick="showToast('Panduan UINStudent (PDF) dibuka.')">
                    <div>
                      <strong>Panduan UINStudent</strong>
                      <small>Dokumen PDF</small>
                    </div>
                    <span>›</span>
                  </button>
                  <button class="guide-item" onclick="showToast('Panduan Ujian Online dibuka.')">
                    <div>
                      <strong>Ujian Online</strong>
                      <small>Panduan Ujian Mhs</small>
                    </div>
                    <span>›</span>
                  </button>
                  <button class="guide-item" onclick="showToast('Panduan Kuis Online dibuka.')">
                    <div>
                      <strong>Panduan Kuis</strong>
                      <small>Kuis Online Mhs</small>
                    </div>
                    <span>›</span>
                  </button>
                </div>
              </div>
            </div>

            <!-- Area Utama Dashboard -->
            <div>
              <div class="service-grid">
                <button class="service-card" onclick="selectMenu('profil')">
                  <div>
                    <h3>Profil Mahasiswa</h3>
                    <p>Lihat biodata, prodi, semester, dan perbarui informasi akun Anda.</p>
                  </div>
                  <span class="service-link">Buka Profil →</span>
                </button>

                <button class="service-card" onclick="selectMenu('ujian')">
                  <div>
                    <h3>Halaman Ujian</h3>
                    <p>Pilih jadwal UTS, UAS, atau HER dan mulai kerjakan soal ujian.</p>
                  </div>
                  <span class="service-link">Buka Ujian →</span>
                </button>

                <button class="service-card" onclick="selectMenu('jadwal')">
                  <div>
                    <h3>Jadwal Kuliah</h3>
                    <p>Cek hari, jam, ruang kelas, dan dosen pengampu mata kuliah.</p>
                  </div>
                  <span class="service-link">Buka Jadwal Kuliah →</span>
                </button>
              </div>

              <!-- Panel Interaktif Sesuai Fitur yang Dipencet -->
              <div class="panel-box" id="feature-panel" style="display: none;"></div>

              <!-- Aturan Ujian -->
              <div class="panel-box">
                <div class="panel-header">
                  <h3>Aturan Ujian Terbaru UTS / UAS / HER</h3>
                  <span class="badge-wajib">Wajib</span>
                </div>

                <div class="rule-row">
                  <span class="rule-num">1</span>
                  <div>Perangkat ujian hanya diperbolehkan menggunakan notebook atau laptop.</div>
                </div>
                <div class="rule-row">
                  <span class="rule-num">2</span>
                  <div>Koneksi menggunakan Wi-Fi atau paket data pribadi yang stabil.</div>
                </div>
                <div class="rule-row">
                  <span class="rule-num">3</span>
                  <div>KRS tidak perlu dicetak kembali saat ujian (cukup diabsen BAP oleh dosen melalui sistem KampusOnline).</div>
                </div>
                <div class="rule-row">
                  <span class="rule-num">4</span>
                  <div>Saat ujian berlangsung, di atas meja hanya ada identitas pribadi &amp; notebook/laptop (jika menggunakan kuota HP, HP ditaruh di dalam tas).</div>
                </div>
              </div>
            </div>
          </div>
        </main>
      </div>
    </div>
  </section>

  <script>
    const loginView = document.getElementById("login-view");
    const dashboardView = document.getElementById("dashboard-view");
    const loginForm = document.getElementById("login-form");
    const loginError = document.getElementById("login-error");
    const featurePanel = document.getElementById("feature-panel");
    const toastBanner = document.getElementById("toast-banner");

    let studentData = {
      nama: "VIENDRA PRATAMA",
      nim: "157257527",
      email: "157257527@uinscc.id",
      prodi: "Sistem Informasi",
      semester: "4",
      noHp: "0812-3456-7890"
    };

    const ujianList = [
      { kode: "SI-401", matkul: "Rekayasa Perangkat Lunak", jenis: "UTS", waktu: "Senin, 08:00 - 09:40 WIB", status: "Terbuka" },
      { kode: "SI-405", matkul: "Basis Data Lanjut", jenis: "UTS", waktu: "Rabu, 10:00 - 11:40 WIB", status: "Terbuka" },
      { kode: "SI-409", matkul: "Pemrograman Web", jenis: "HER", waktu: "Jumat, 13:00 - 14:40 WIB", status: "Menunggu" }
    ];

    const jadwalList = [
      { hari: "Senin", jam: "08:00 - 10:30", matkul: "Rekayasa Perangkat Lunak", ruang: "Lab 302", dosen: "Budi Santoso, M.Kom" },
      { hari: "Senin", jam: "13:00 - 15:30", matkul: "Interaksi Manusia & Komputer", ruang: "R. 204", dosen: "Rina Wijaya, M.T" },
      { hari: "Selasa", jam: "10:00 - 12:30", matkul: "Sistem Operasi", ruang: "Lab 201", dosen: "Agus Pratama, M.Kom" },
      { hari: "Rabu", jam: "10:00 - 12:30", matkul: "Basis Data Lanjut", ruang: "Lab 305", dosen: "Dewi Lestari, M.Kom" },
      { hari: "Kamis", jam: "08:00 - 10:30", matkul: "Manajemen Proyek TI", ruang: "R. 301", dosen: "Hendra Kusuma, M.M" },
      { hari: "Jumat", jam: "13:00 - 15:30", matkul: "Pemrograman Web", ruang: "Lab 104", dosen: "Nadia Putri, M.Kom" }
    ];

    function showToast(msg) {
      toastBanner.textContent = msg;
      toastBanner.style.display = "block";
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        toastBanner.style.display = "none";
      }, 3000);
    }

    function getInitials(name) {
      const parts = name.trim().split(/\s+/);
      return ((parts[0]?.[0] || "") + (parts[1]?.[0] || parts[0]?.[1] || "")).toUpperCase() || "VP";
    }

    function syncProfileUI() {
      const initials = getInitials(studentData.nama);
      document.getElementById("top-name").textContent = studentData.nama;
      document.getElementById("top-nim").textContent = `NIM ${studentData.nim}`;
      document.getElementById("top-avatar").textContent = initials;

      document.getElementById("welcome-title").textContent = `Selamat Datang, ${studentData.nama}`;
      document.getElementById("welcome-sub").textContent = `Email: ${studentData.email} • NIM: ${studentData.nim}`;

      document.getElementById("card-avatar").textContent = initials;
      document.getElementById("card-name").textContent = studentData.nama;
      document.getElementById("card-email").textContent = studentData.email;
      document.getElementById("card-nim").textContent = `NIM: ${studentData.nim}`;
    }

    loginForm.addEventListener("submit", function (e) {
      e.preventDefault();
      const identity = document.getElementById("login-identity").value.trim();
      const password = document.getElementById("login-password").value.trim();

      if (!identity || !password) {
        loginError.style.display = "block";
        return;
      }

      loginError.style.display = "none";

      const isNimOnly = !identity.includes("@");
      const nim = isNimOnly ? identity : identity.split("@")[0];
      const email = isNimOnly ? `${identity}@uinscc.id` : identity;
      const nama = (identity === "157257527@uinscc.id" || identity === "157257527")
        ? "VIENDRA PRATAMA"
        : nim.toUpperCase();

      studentData.nim = nim;
      studentData.email = email;
      studentData.nama = nama;

      syncProfileUI();
      selectMenu("dashboard");

      loginView.style.display = "none";
      dashboardView.style.display = "block";
    });

    function logout() {
      dashboardView.style.display = "none";
      loginView.style.display = "flex";
    }

    function selectMenu(menuName, clickedBtn) {
      document.querySelectorAll(".nav-item").forEach((btn) => {
        btn.classList.toggle("active", btn.dataset.menu === menuName);
      });
      if (clickedBtn) {
        document.querySelectorAll(".nav-item").forEach((btn) => btn.classList.remove("active"));
        clickedBtn.classList.add("active");
      }

      if (menuName === "dashboard") {
        featurePanel.style.display = "none";
        featurePanel.innerHTML = "";
      } else if (menuName === "profil") {
        renderProfilPanel();
      } else if (menuName === "ujian") {
        renderUjianPanel();
      } else if (menuName === "jadwal") {
        renderJadwalPanel("Semua");
      }

      document.getElementById("sidebar").classList.remove("open");
    }

    function renderProfilPanel() {
      featurePanel.style.display = "block";
      featurePanel.innerHTML = `
        <div class="panel-header">
          <h3>Profil Mahasiswa</h3>
          <span class="badge-info">Dapat Diubah</span>
        </div>
        <form id="profil-form" onsubmit="saveProfil(event)">
          <div class="form-grid-2">
            <div class="form-group">
              <label>Nama Lengkap</label>
              <input type="text" id="edit-nama" value="${studentData.nama}" required />
            </div>
            <div class="form-group">
              <label>NIM</label>
              <input type="text" id="edit-nim" value="${studentData.nim}" required />
            </div>
            <div class="form-group">
              <label>Email</label>
              <input type="email" id="edit-email" value="${studentData.email}" required />
            </div>
            <div class="form-group">
              <label>No. HP / WhatsApp</label>
              <input type="text" id="edit-hp" value="${studentData.noHp}" required />
            </div>
            <div class="form-group">
              <label>Program Studi</label>
              <input type="text" id="edit-prodi" value="${studentData.prodi}" required />
            </div>
            <div class="form-group">
              <label>Semester</label>
              <select id="edit-semester">
                ${[1,2,3,4,5,6,7,8].map(s => `<option value="${s}" ${String(studentData.semester) === String(s) ? "selected" : ""}>Semester ${s}</option>`).join("")}
              </select>
            </div>
          </div>
          <button type="submit" class="btn-primary" style="max-width: 220px;">Simpan Perubahan Profil</button>
        </form>
      `;
      featurePanel.scrollIntoView({ behavior: "smooth", block: "nearest" });
    }

    function saveProfil(e) {
      e.preventDefault();
      studentData.nama = document.getElementById("edit-nama").value.trim().toUpperCase();
      studentData.nim = document.getElementById("edit-nim").value.trim();
      studentData.email = document.getElementById("edit-email").value.trim();
      studentData.noHp = document.getElementById("edit-hp").value.trim();
      studentData.prodi = document.getElementById("edit-prodi").value.trim();
      studentData.semester = document.getElementById("edit-semester").value;
      syncProfileUI();
      showToast("Profil mahasiswa berhasil diperbarui.");
    }

    function renderUjianPanel() {
      featurePanel.style.display = "block";
      featurePanel.innerHTML = `
        <div class="panel-header">
          <h3>Daftar Ujian (UTS / UAS / HER)</h3>
          <span class="badge-info">Klik Tombol untuk Masuk</span>
        </div>
        <div style="overflow-x:auto;">
          <table class="data-table">
            <thead>
              <tr>
                <th>Kode</th>
                <th>Mata Kuliah</th>
                <th>Jenis</th>
                <th>Jadwal</th>
                <th>Status</th>
                <th>Aksi</th>
              </tr>
            </thead>
            <tbody>
              ${ujianList.map((u, idx) => `
                <tr class="clickable-row" onclick="mulaiUjian(${idx})">
                  <td><strong>${u.kode}</strong></td>
                  <td>${u.matkul}</td>
                  <td>${u.jenis}</td>
                  <td>${u.waktu}</td>
                  <td>
                    <span class="status-pill ${u.status === "Terbuka" ? "status-open" : "status-wait"}">${u.status}</span>
                  </td>
                  <td>
                    <button class="btn-action" onclick="event.stopPropagation(); mulaiUjian(${idx})">
                      ${u.status === "Terbuka" ? "Mulai Ujian" : "Detail"}
                    </button>
                  </td>
                </tr>
              `).join("")}
            </tbody>
          </table>
        </div>
      `;
      featurePanel.scrollIntoView({ behavior: "smooth", block: "nearest" });
    }

    function mulaiUjian(idx) {
      const u = ujianList[idx];
      if (u.status !== "Terbuka") {
        showToast(`Ujian ${u.matkul} (${u.jenis}) dijadwalkan pada ${u.waktu}.`);
        return;
      }
      showToast(`Sesi ujian ${u.matkul} (${u.jenis}) siap dibuka. Pastikan hanya laptop/notebook di meja.`);
    }

    function renderJadwalPanel(hariFilter) {
      const days = ["Semua", "Senin", "Selasa", "Rabu", "Kamis", "Jumat"];
      const filtered = hariFilter === "Semua"
        ? jadwalList
        : jadwalList.filter((j) => j.hari === hariFilter);

      featurePanel.style.display = "block";
      featurePanel.innerHTML = `
        <div class="panel-header">
          <h3>Jadwal Kuliah</h3>
          <span class="badge-info">Filter Hari Dapat Dipencet</span>
        </div>
        <div class="day-tabs">
          ${days.map((d) => `
            <button class="day-btn ${hariFilter === d ? "active" : ""}" onclick="renderJadwalPanel('${d}')">${d}</button>
          `).join("")}
        </div>
        <div style="overflow-x:auto;">
          <table class="data-table">
            <thead>
              <tr>
                <th>Hari</th>
                <th>Jam</th>
                <th>Mata Kuliah</th>
                <th>Ruang</th>
                <th>Dosen</th>
              </tr>
            </thead>
            <tbody>
              ${filtered.map((j) => `
                <tr class="clickable-row" onclick="showToast('${j.hari}, ${j.jam} • ${j.matkul} di ${j.ruang}')">
                  <td><strong>${j.hari}</strong></td>
                  <td>${j.jam}</td>
                  <td>${j.matkul}</td>
                  <td>${j.ruang}</td>
                  <td>${j.dosen}</td>
                </tr>
              `).join("")}
            </tbody>
          </table>
        </div>
      `;
      featurePanel.scrollIntoView({ behavior: "smooth", block: "nearest" });
    }

    function toggleSidebar() {
      document.getElementById("sidebar").classList.toggle("open");
    }
  </script>
</body>
</html>
