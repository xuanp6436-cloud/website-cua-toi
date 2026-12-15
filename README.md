
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#ffffff">

  <title>Locket Store - Quản lý Locket</title>

  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Arial, sans-serif;
      background: #f7f8fc;
      color: #20243a;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    .header {
      background: #ffffff;
      border-bottom: 1px solid #e8eaf2;
      padding: 15px 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 10;
    }

    .logo {
      font-size: 21px;
      font-weight: 800;
      color: #6254d9;
    }

    .logo span {
      color: #20243a;
    }

    .header-status {
      font-size: 12px;
      color: #d97706;
      background: #fff7e6;
      padding: 8px 12px;
      border-radius: 20px;
    }

    .layout {
      display: flex;
      min-height: calc(100vh - 60px);
    }

    .sidebar {
      width: 230px;
      background: white;
      border-right: 1px solid #e8eaf2;
      padding: 25px 15px;
      flex-shrink: 0;
    }

    .sidebar h3 {
      font-size: 12px;
      color: #969bad;
      margin: 15px 10px;
      text-transform: uppercase;
    }

    .nav-link {
      display: block;
      padding: 12px;
      border-radius: 10px;
      margin-bottom: 5px;
      font-size: 14px;
      color: #62677a;
    }

    .nav-link:hover,
    .nav-link.active {
      background: #eeecff;
      color: #6254d9;
      font-weight: bold;
    }

    .main {
      flex: 1;
      min-width: 0;
      padding: 30px;
      max-width: 1400px;
    }

    .welcome {
      margin-bottom: 25px;
    }

    .welcome h1 {
      font-size: 26px;
      margin-bottom: 8px;
    }

    .welcome p {
      color: #85899b;
      font-size: 14px;
    }

    .banner {
      background: linear-gradient(120deg, #6254d9, #8c7cf5);
      color: white;
      border-radius: 18px;
      padding: 25px;
      margin-bottom: 25px;
    }

    .banner h2 {
      font-size: 21px;
      margin-bottom: 10px;
    }

    .banner p {
      font-size: 14px;
      line-height: 1.6;
      color: #eeecff;
    }

    .section-title {
      font-size: 18px;
      margin: 25px 0 15px;
    }

    .stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 15px;
    }

    .stat-card {
      background: white;
      border: 1px solid #e8eaf2;
      border-radius: 14px;
      padding: 18px;
    }

    .stat-card .icon {
      font-size: 23px;
      margin-bottom: 12px;
    }

    .stat-card p {
      color: #85899b;
      font-size: 13px;
      margin-bottom: 8px;
    }

    .stat-card h3 {
      font-size: 18px;
    }

    .modules {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 15px;
    }

    .module-card {
      background: white;
      border: 1px solid #e8eaf2;
      border-radius: 15px;
      padding: 20px;
      transition: 0.2s;
      display: block;
    }

    .module-card:hover {
      border-color: #8c7cf5;
      transform: translateY(-3px);
      box-shadow: 0 8px 20px #3333330d;
    }

    .module-icon {
      font-size: 28px;
      margin-bottom: 13px;
    }

    .module-card h3 {
      font-size: 15px;
      margin-bottom: 8px;
    }

    .module-card p {
      color: #85899b;
      font-size: 12px;
      line-height: 1.5;
      min-height: 36px;
    }

    .tag {
      display: inline-block;
      margin-top: 13px;
      background: #fff7e6;
      color: #b7791f;
      padding: 5px 9px;
      border-radius: 20px;
      font-size: 11px;
    }

    .info {
      background: white;
      border: 1px solid #e8eaf2;
      border-radius: 14px;
      padding: 20px;
      margin-top: 25px;
    }

    .info h3 {
      margin-bottom: 10px;
    }

    .info p {
      color: #85899b;
      font-size: 13px;
      line-height: 1.7;
    }

    .footer {
      text-align: center;
      padding: 25px;
      color: #969bad;
      font-size: 12px;
    }

    @media (max-width: 850px) {
      .sidebar {
        display: none;
      }

      .main {
        padding: 20px 15px;
      }

      .modules {
        grid-template-columns: repeat(2, 1fr);
      }

      .stats {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 420px) {
      .modules {
        grid-template-columns: 1fr;
      }

      .stats {
        grid-template-columns: 1fr;
      }

      .welcome h1 {
        font-size: 22px;
      }
    }
  </style>
</head>

<body>

  <!-- HEADER -->
  <header class="header">
    <a href="#" class="logo">
      Locket<span>Store</span>
    </a>

    <div class="header-status">
      ● Đang thiết lập
    </div>
  </header>

  <div class="layout">

    <!-- SIDEBAR -->
    <aside class="sidebar">

      <h3>Tổng quan</h3>

      <a href="#home" class="nav-link active">🏠 Dashboard</a>

      <h3>Quản lý dịch vụ</h3>

      <a href="#store" class="nav-link">🛍️ Cửa hàng</a>
      <a href="#lookup" class="nav-link">🔍 Tra cứu</a>
      <a href="#wallet" class="nav-link">💰 Ví tiền</a>
      <a href="#accounts" class="nav-link">👤 Tài khoản</a>

      <h3>Cá nhân hóa</h3>

      <a href="#notes" class="nav-link">📝 Ghi chú</a>
      <a href="#frames" class="nav-link">📸 Photobooth</a>
      <a href="#preferences" class="nav-link">🎨 Widget</a>
      <a href="#music" class="nav-link">🎵 Đĩa nhạc</a>
      <a href="#bonus" class="nav-link">📱 App tặng kèm</a>

      <h3>Khác</h3>

      <a href="#fun" class="nav-link">🎮 Góc vui & XP</a>
      <a href="#diagnose" class="nav-link">🩺 Kiểm tra lỗi</a>

    </aside>

    <!-- MAIN -->
    <main class="main" id="home">

      <div class="welcome">
        <h1>Xin chào! 👋</h1>
        <p>Chào mừng đến với hệ thống quản lý Locket Store.</p>
      </div>

      <section class="banner">
        <h2>✨ Locket Store</h2>
        <p>
          Hệ thống quản lý tài khoản, dịch vụ,
          cá nhân hóa và tiện ích Locket.
          Tất cả trong một giao diện.
        </p>
      </section>

      <!-- STATS -->
      <h2 class="section-title">Tổng quan hệ thống</h2>

      <section class="stats">

        <div class="stat-card">
          <div class="icon">👤</div>
          <p>Tài khoản API</p>
          <h3>Chưa kết nối</h3>
        </div>

        <div class="stat-card">
          <div class="icon">💰</div>
          <p>Số dư ví</p>
          <h3>Chưa kết nối</h3>
        </div>

        <div class="stat-card">
          <div class="icon">📦</div>
          <p>Đơn hàng</p>
          <h3>Chưa kết nối</h3>
        </div>

      </section>

      <!-- MODULES -->
      <h2 class="section-title">Chức năng hệ thống</h2>

      <section class="modules">

        <a href="#store" class="module-card" id="store">
          <div class="module-icon">🛍️</div>
          <h3>Cửa hàng</h3>
          <p>Danh sách gói dịch vụ và đặt hàng.</p>
          <span class="tag">Chờ kết nối API</span>
        </a>

        <a href="#lookup" class="module-card" id="lookup">
          <div class="module-icon">🔍</div>
          <h3>Tra cứu Locket</h3>
          <p>Tra cứu username và thông tin trước khi mua.</p>
          <span class="tag">Chờ kết nối API</span>
        </a>

        <a href="#wallet" class="module-card" id="wallet">
          <div class="module-icon">💳</div>
          <h3>Ví & giao dịch</h3>
          <p>Quản lý số dư, mã nạp và lịch sử.</p>
          <span class="tag">Chờ kết nối API</span>
        </a>

        <a href="#accounts" class="module-card" id="accounts">
          <div class="module-icon">👤</div>
          <h3>Tài khoản</h3>
          <p>Tìm kiếm và quản lý tài khoản Locket.</p>
          <span class="tag">Chờ kết nối API</span>
        </a>

        <a href="#notes" class="module-card" id="notes">
          <div class="module-icon">❄️</div>
          <h3>Notes & Tuyết</h3>
          <p>Ghi chú ghim, ghi chú riêng và hiệu ứng.</p>
          <span class="tag">Chờ kết nối API</span>
        </a>

        <a href="#frames" class="module-card" id="frames">
          <div class="module-icon">📸</div>
          <h3>Photobooth</h3>
          <p>Upload và quản lý khung ảnh riêng.</p>
          <span class="tag">Chờ kết nối API</span>
        </a>

        <a href="#preferences" class="module-card" id="preferences">
          <div class="module-icon">🎨</div>
          <h3>Cá nhân hóa</h3>
          <p>Gold, ngày kỷ niệm và Widget iOS.</p>
          <span class="tag">Chờ kết nối API</span>
        </a>

        <a href="#bonus" class="module-card" id="bonus">
          <div class="module-icon">📱</div>
          <h3>App tặng kèm</h3>
          <p>YouTube, Spotify, Wink và các ứng dụng khác.</p>
          <span class="tag">Chờ kết nối API</span>
        </a>

        <a href="#music" class="module-card" id="music">
          <div class="module-icon">🎵</div>
          <h3>Đĩa nhạc</h3>
          <p>Quản lý Music Note, ảnh đĩa và âm thanh.</p>
          <span class="tag">Chờ kết nối API</span>
        </a>

        <a href="#fun" class="module-card" id="fun">
          <div class="module-icon">🎮</div>
          <h3>Góc vui & XP</h3>
          <p>Điểm danh, Quiz và đổi thưởng.</p>
          <span class="tag">Chờ kết nối API</span>
        </a>

        <a href="#diagnose" class="module-card" id="diagnose">
          <div class="module-icon">🩺</div>
          <h3>Tự kiểm tra lỗi</h3>
          <p>Kiểm tra trạng thái và đề xuất khắc phục.</p>
          <span class="tag">Chờ kết nối API</span>
        </a>

      </section>

      <section class="info">
        <h3>ℹ️ Thông tin hệ thống</h3>
        <p>
          Phiên bản giao diện: 1.0.0<br>
          Chế độ: Light Mode<br>
          Backend: Chưa kết nối<br>
          API: caidat.xyz v1<br>
          Trạng thái: Đang thiết lập
        </p>
      </section>

      <footer class="footer">
        © 2026 Locket Store. All rights reserved.
      </footer>

    </main>
  </div>

</body>
</html>

