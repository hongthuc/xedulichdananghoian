<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Dịch Vụ Xe Du Lịch Giá Rẻ Hội An - Đà Nẵng | xedulichdananghoian.com</title>
  <meta name="description" content="Dịch vụ cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, thuê xe có tài xế 4-29 chỗ, Limousine và đưa đón sân bay Đà Nẵng - Hội An giá rẻ. Hotline: 0906.414.484." />

  <!-- Meta Thumbnail chia sẻ link bằng Logo trang web -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://xedulichdananghoian.com/" />
  <meta property="og:title" content="Dịch Vụ Xe Du Lịch Giá Rẻ Hội An - Đà Nẵng | xedulichdananghoian.com" />
  <meta property="og:description" content="Cho thuê xe tự lái, xe điện VinFast, xe du lịch có tài 4-29 chỗ, đưa đón sân bay Đà Nẵng - Hội An - Bà Nà - Huế giá tốt nhất. Hotline: 0906.414.484." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1r5XpaFAAksErWOZBZCRF_IQk7emUVDKC&sz=w1000" />
  <meta property="og:image:width" content="1000" />
  <meta property="og:image:height" content="1000" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Dịch Vụ Xe Du Lịch Giá Rẻ Hội An - Đà Nẵng" />
  <meta name="twitter:description" content="Thuê xe tự lái & có tài xế Đà Nẵng - Hội An uy tín, xe đời mới. Hotline: 0906.414.484" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1r5XpaFAAksErWOZBZCRF_IQk7emUVDKC&sz=w1000" />
  <link rel="icon" href="https://drive.google.com/thumbnail?id=1r5XpaFAAksErWOZBZCRF_IQk7emUVDKC&sz=w200" type="image/png" />

  <!-- Fonts & Tailwind CSS -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com"></script>

  <style>
    /* =========================================================
       BIẾN MÀU CHỦ ĐẠO THEO PHONG CÁCH LOGO & THEME FLATSOME
       (Có thể chỉnh 2 dòng màu dưới để đồng bộ nhanh trong UX Builder)
       ========================================================= */
    :root {
      --brand-primary: #0b5394;       /* Xanh dương du lịch chuẩn logo */
      --brand-primary-dark: #073763;  /* Xanh đậm hover / header nav */
      --brand-accent: #f26522;        /* Cam nổi bật giảm giá & CTA */
      --brand-accent-dark: #d95212;
      --brand-bg: #f6f8fb;
      --text-main: #222222;
      --text-muted: #5f6c7b;
      --border-soft: #e5e9f0;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      color: var(--text-main);
      background-color: #ffffff;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang chuẩn 98% màn hình máy tính, không tràn viền / không lệch phải */
    .flatsome-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* =========================================================
       MENU DANH MỤC 1 HÀNG CHUẨN MÁY TÍNH - KHÔNG XUỐNG DÒNG CHỮ
       ========================================================= */
    .desktop-nav-list {
      display: flex;
      flex-wrap: nowrap;
      align-items: center;
      justify-content: center;
      gap: 4px;
      list-style: none;
      margin: 0;
      padding: 0;
      width: 100%;
    }

    .desktop-nav-item {
      position: relative;
      flex-shrink: 0;
    }

    .desktop-nav-link {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      white-space: nowrap;
      font-size: 12.5px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.01em;
      color: #ffffff;
      padding: 11px 10px;
      text-decoration: none;
      transition: background-color 0.2s ease, color 0.2s ease;
      border-radius: 4px;
    }

    @media (min-width: 1280px) {
      .desktop-nav-link {
        font-size: 13px;
        padding: 12px 14px;
      }
      .desktop-nav-list {
        gap: 6px;
      }
    }

    .desktop-nav-link:hover,
    .desktop-nav-item:hover > .desktop-nav-link {
      background-color: rgba(255, 255, 255, 0.14);
      color: #ffd166;
    }

    /* Dropdown Flatsome gọn gàng */
    .desktop-dropdown {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 240px;
      background: #ffffff;
      border: 1px solid var(--border-soft);
      border-top: 3px solid var(--brand-accent);
      border-radius: 0 0 8px 8px;
      box-shadow: 0 12px 28px rgba(11, 83, 148, 0.14);
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }

    .desktop-nav-item:hover .desktop-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .desktop-dropdown a {
      display: block;
      padding: 9px 16px;
      font-size: 13px;
      font-weight: 500;
      color: #2d3748;
      text-decoration: none;
      white-space: nowrap;
      transition: background-color 0.15s ease, color 0.15s ease;
    }

    .desktop-dropdown a:hover {
      background-color: #f0f6fc;
      color: var(--brand-primary);
    }

    /* Thanh danh mục cuộn gọn trên điện thoại */
    .mobile-cat-strip {
      display: flex;
      gap: 6px;
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
      scrollbar-width: none;
      padding: 8px 10px;
    }
    .mobile-cat-strip::-webkit-scrollbar {
      display: none;
    }
    .mobile-cat-pill {
      flex-shrink: 0;
      white-space: nowrap;
      font-size: 12px;
      font-weight: 600;
      padding: 6px 12px;
      border-radius: 999px;
      background: #f1f5f9;
      color: var(--brand-primary-dark);
      border: 1px solid #dbe4ef;
      text-decoration: none;
    }
    .mobile-cat-pill.active,
    .mobile-cat-pill:hover {
      background: var(--brand-primary);
      color: #ffffff;
      border-color: var(--brand-primary);
    }

    /* =========================================================
       BANNER SLIDER TỰ TRƯỢT 3 GIÂY
       - Máy tính: tỷ lệ chuẩn 1920 x 1000 px
       - Điện thoại: kích thước chuẩn 300 x 250 px
       - Chữ & hình ảnh nằm trọn bên trong, cách xa viền
       ========================================================= */
    .hero-slider-wrapper {
      position: relative;
      overflow: hidden;
      border-radius: 10px;
      background: var(--brand-primary-dark);
      margin-left: auto;
      margin-right: auto;
      /* Điện thoại: 300 x 250 px (tỷ lệ 6:5, căn giữa gọn đẹp không thiếu chữ) */
      width: 300px;
      height: 250px;
      max-width: 100%;
    }

    @media (min-width: 480px) and (max-width: 767px) {
      .hero-slider-wrapper {
        width: 100%;
        max-width: 420px;
        height: auto;
        aspect-ratio: 300 / 250;
      }
    }

    @media (min-width: 768px) {
      .hero-slider-wrapper {
        width: 100%;
        max-width: 1920px;
        height: auto;
        aspect-ratio: 1920 / 1000;
      }
    }

    .hero-slides-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .hero-slide {
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      position: relative;
      overflow: hidden;
      display: flex;
      align-items: center;
    }

    /* Vùng đệm an toàn bên trong banner giúp chữ luôn cách xa viền */
    .hero-safe-area {
      position: relative;
      z-index: 10;
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 18px 26px; /* Điện thoại: cách xa viền 300x250 */
      gap: 12px;
    }

    @media (min-width: 768px) {
      .hero-safe-area {
        padding: 40px 76px; /* Máy tính: cách xa viền và nút mũi tên */
        gap: 32px;
      }
    }

    @media (min-width: 1280px) {
      .hero-safe-area {
        padding: 64px 110px;
        gap: 48px;
      }
    }

    /* =========================================================
       TIÊU ĐỀ DANH MỤC & THẺ SẢN PHẨM CHUẨN FLATSOME
       ========================================================= */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid var(--border-soft);
      margin-bottom: 14px;
      padding-bottom: 8px;
      gap: 8px;
    }

    .flatsome-section-title h2 {
      position: relative;
      margin: 0;
      font-size: 14px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--brand-primary-dark);
      padding-bottom: 8px;
      margin-bottom: -10px;
      border-bottom: 2px solid var(--brand-primary);
      line-height: 1.3;
    }

    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 16px;
      }
    }

    .product-card {
      background: #ffffff;
      border: 1px solid var(--border-soft);
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
      height: 100%;
    }

    .product-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 22px rgba(11, 83, 148, 0.1);
      border-color: #cbd8e6;
    }

    .product-thumb-wrap {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      background-color: #f3f6fa;
      overflow: hidden;
    }

    .product-thumb-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.35s ease;
      display: block;
    }

    .product-card:hover .product-thumb-wrap img {
      transform: scale(1.04);
    }

    /* % giảm giá góc trái bên trên chuẩn Flatsome */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 5;
      background-color: var(--brand-accent);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      width: 38px;
      height: 38px;
      border-radius: 999px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(242, 101, 34, 0.35);
      line-height: 1;
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền hay thiếu chữ */
    .flatsome-product-title {
      font-size: 12.5px;
      font-weight: 600;
      line-height: 1.38;
      color: #1f2937;
      margin: 0 0 6px 0;
      word-break: break-word;
      overflow-wrap: break-word;
    }

    @media (min-width: 768px) {
      .flatsome-product-title {
        font-size: 13.5px;
      }
    }

    .flatsome-price-old {
      font-size: 11px;
      color: #94a3b8;
      text-decoration: line-through;
      margin-right: 5px;
      white-space: nowrap;
    }

    .flatsome-price-sale {
      font-size: 13px;
      font-weight: 700;
      color: #d92d20;
      white-space: nowrap;
    }

    @media (min-width: 768px) {
      .flatsome-price-old {
        font-size: 12px;
      }
      .flatsome-price-sale {
        font-size: 14px;
      }
    }

    /* =========================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       ========================================================= */
    .floating-contact-group {
      position: fixed;
      right: 12px;
      bottom: 16px;
      z-index: 80;
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 10px;
    }

    @media (min-width: 768px) {
      .floating-contact-group {
        right: 18px;
        bottom: 24px;
        gap: 12px;
      }
    }

    .contact-fab {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      border-radius: 999px;
      color: #ffffff;
      text-decoration: none;
      font-weight: 700;
      font-size: 13px;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.22);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
      padding: 8px;
    }

    @media (min-width: 768px) {
      .contact-fab {
        padding: 8px 14px 8px 10px;
      }
    }

    .contact-fab:hover {
      transform: scale(1.06);
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.28);
    }

    .contact-fab-label {
      display: none;
    }

    @media (min-width: 768px) {
      .contact-fab-label {
        display: inline;
      }
    }

    .fab-zalo {
      background: linear-gradient(135deg, #0068ff, #0091ff);
    }

    .fab-fb {
      background: linear-gradient(135deg, #1877f2, #0d5bd9);
    }

    .fab-hotline {
      background: linear-gradient(135deg, #e53935, #f26522);
      animation: hotlinePulse 2s infinite;
    }

    @keyframes hotlinePulse {
      0% { box-shadow: 0 0 0 0 rgba(229, 57, 53, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(229, 57, 53, 0); }
      100% { box-shadow: 0 0 0 0 rgba(229, 57, 53, 0); }
    }

    /* Tab lọc phụ chuẩn Flatsome */
    .sub-filter-btn {
      font-size: 12px;
      font-weight: 600;
      padding: 6px 12px;
      border-radius: 6px;
      border: 1px solid var(--border-soft);
      background: #ffffff;
      color: #334155;
      cursor: pointer;
      transition: all 0.2s ease;
      white-space: nowrap;
    }
    .sub-filter-btn.active,
    .sub-filter-btn:hover {
      background: var(--brand-primary);
      color: #ffffff;
      border-color: var(--brand-primary);
    }
  </style>
</head>

<body>
  <!-- =========================================================
       HEADER 2 HÀNG CHUẨN FLATSOME:
       - Hàng trên: Logo gọn nhỏ, Ô tìm kiếm, Giỏ hàng (KHÔNG có nút Gọi ngay)
       - Hàng dưới: Danh mục 1 hàng liền mạch trên máy tính
       ========================================================= -->
  <header id="trang-chu" class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200 w-full">
    <!-- Hàng trên: Logo + Tìm kiếm + Giỏ hàng -->
    <div class="flatsome-container py-2 md:py-2.5">
      <div class="flex items-center justify-between gap-2 md:gap-4">
        <!-- Nút mở menu mobile + Logo gọn nhỏ -->
        <div class="flex items-center gap-2 shrink-0">
          <button
            id="mobileMenuBtn"
            type="button"
            aria-label="Mở danh mục"
            class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </button>

          <a href="#trang-chu" class="flex items-center gap-2 no-underline group">
            <img
              id="siteLogoImg"
              src="https://drive.google.com/thumbnail?id=1r5XpaFAAksErWOZBZCRF_IQk7emUVDKC&sz=w400"
              data-fallback="https://lh3.googleusercontent.com/d/1r5XpaFAAksErWOZBZCRF_IQk7emUVDKC"
              alt="Logo Xe Du Lịch Đà Nẵng Hội An"
              class="h-9 md:h-11 w-auto max-w-[115px] md:max-w-[140px] object-contain rounded"
              onerror="handleImgError(this, 'LOGO')"
            />
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-xs md:text-sm font-extrabold tracking-tight" style="color: var(--brand-primary-dark);">
                XE DU LỊCH ĐÀ NẴNG - HỘI AN
              </span>
              <span class="text-[11px] font-medium text-slate-500">xedulichdananghoian.com</span>
            </div>
          </a>
        </div>

        <!-- Ô tìm kiếm ở giữa -->
        <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 md:mx-4 relative" onsubmit="handleSearchSubmit(event)">
          <div class="flex items-center w-full rounded-full border border-slate-300 bg-slate-50 focus-within:bg-white focus-within:border-[#0b5394] overflow-hidden transition">
            <input
              id="searchInput"
              type="text"
              placeholder="Tìm xe: Vios, CX5, Xpander, VinFast VF5..."
              class="w-full bg-transparent px-3 md:px-4 py-1.5 md:py-2 text-xs md:text-sm text-slate-800 placeholder-slate-400 focus:outline-none"
              autocomplete="off"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="px-3 md:px-4 py-1.5 md:py-2 text-white flex items-center justify-center shrink-0 transition"
              style="background-color: var(--brand-primary);"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M10.5 18a7.5 7.5 0 100-15 7.5 7.5 0 000 15z" />
              </svg>
            </button>
          </div>
          <!-- Kết quả tìm kiếm nhanh -->
          <div
            id="searchResultsDropdown"
            class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-lg shadow-xl z-50 max-h-80 overflow-y-auto"
          ></div>
        </form>

        <!-- Giỏ hàng (không đặt nút Gọi ngay trên header) -->
        <div class="flex items-center shrink-0">
          <button
            id="cartToggleBtn"
            type="button"
            onclick="openCartDrawer()"
            class="relative inline-flex items-center gap-1.5 px-2.5 md:px-3.5 py-2 rounded-lg border border-slate-200 hover:border-[#0b5394] bg-white text-slate-800 transition"
            aria-label="Giỏ đặt xe"
          >
            <svg class="w-5 h-5" style="color: var(--brand-primary);" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
            <span class="hidden sm:inline text-xs font-semibold">Giỏ xe</span>
            <span
              id="cartCountBadge"
              class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 rounded-full text-[11px] font-bold text-white"
              style="background-color: var(--brand-accent);"
            >0</span>
          </button>
        </div>
      </div>
    </div>

    <!-- Hàng dưới: Thanh danh mục máy tính (1 hàng gọn đẹp, không xuống dòng) -->
    <nav class="hidden lg:block w-full" style="background-color: var(--brand-primary);" aria-label="Danh mục chính">
      <div class="flatsome-container">
        <ul class="desktop-nav-list">
          <li class="desktop-nav-item">
            <a href="#trang-chu" class="desktop-nav-link">Trang chủ</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#gioi-thieu" class="desktop-nav-link">Giới thiệu</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#thue-xe-tu-lai" class="desktop-nav-link">
              Thuê xe tự lái
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <div class="desktop-dropdown">
              <a href="#xe-4-cho-tu-lai">Thuê xe 4 chỗ tự lái</a>
              <a href="#xe-5-cho-tu-lai">Thuê xe 5 chỗ tự lái</a>
              <a href="#xe-7-cho-tu-lai">Thuê xe 7 chỗ tự lái</a>
              <a href="#xe-dien-vinfast">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
              <a href="#xe-so-san-tu-dong" onclick="filterTransmission('all')">Thuê xe số sàn / Số tự động</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#thue-xe-co-tai" class="desktop-nav-link">
              Thuê xe có tài xế
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <div class="desktop-dropdown">
              <a href="#thue-xe-co-tai">Thuê xe 4 chỗ có tài</a>
              <a href="#thue-xe-co-tai">Thuê xe 7 chỗ có tài</a>
              <a href="#thue-xe-co-tai">Thuê xe 16 chỗ</a>
              <a href="#thue-xe-co-tai">Thuê xe 29 chỗ</a>
              <a href="#thue-xe-co-tai">Thuê xe Limousine cao cấp</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#dich-vu-tuyen-diem" class="desktop-nav-link">
              Dịch vụ &amp; Tuyến điểm
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <div class="desktop-dropdown">
              <a href="#dich-vu-tuyen-diem">Đưa đón sân bay Đà Nẵng</a>
              <a href="#dich-vu-tuyen-diem">Thuê xe đi Hội An – Cù Lao Chàm</a>
              <a href="#dich-vu-tuyen-diem">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
              <a href="#dich-vu-tuyen-diem">Thuê xe đi Huế – Lăng Cô</a>
              <a href="#dich-vu-tuyen-diem">Thuê xe cưới hỏi / Sự kiện</a>
              <a href="#dich-vu-tuyen-diem">Thuê xe theo tháng</a>
            </div>
          </li>
          <li class="desktop-nav-item">
            <a href="#bang-gia" class="desktop-nav-link">Bảng giá</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#tin-tuc" class="desktop-nav-link">Tin tức</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#lien-he" class="desktop-nav-link">Liên hệ</a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Hàng danh mục lướt ngang gọn đẹp trên điện thoại -->
    <div class="lg:hidden border-t border-slate-100 bg-white">
      <div class="mobile-cat-strip">
        <a href="#trang-chu" class="mobile-cat-pill active">Trang chủ</a>
        <a href="#xe-4-cho-tu-lai" class="mobile-cat-pill">Xe 4 chỗ</a>
        <a href="#xe-5-cho-tu-lai" class="mobile-cat-pill">Xe 5 chỗ</a>
        <a href="#xe-7-cho-tu-lai" class="mobile-cat-pill">Xe 7 chỗ</a>
        <a href="#xe-dien-vinfast" class="mobile-cat-pill">Xe điện VinFast</a>
        <a href="#thue-xe-co-tai" class="mobile-cat-pill">Xe có tài xế</a>
        <a href="#dich-vu-tuyen-diem" class="mobile-cat-pill">Tuyến điểm</a>
        <a href="#bang-gia" class="mobile-cat-pill">Bảng giá</a>
        <a href="#tin-tuc" class="mobile-cat-pill">Tin tức</a>
        <a href="#lien-he" class="mobile-cat-pill">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- =========================================================
       MENU DRAWER CHO ĐIỆN THOẠI (ĐẦY ĐỦ DANH MỤC CON)
       ========================================================= -->
  <div id="mobileDrawerOverlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="closeMobileMenu()"></div>
  <aside
    id="mobileDrawer"
    class="fixed top-0 left-0 bottom-0 w-[290px] max-w-[85vw] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col"
  >
    <div class="flex items-center justify-between px-4 py-3 text-white" style="background-color: var(--brand-primary);">
      <span class="font-bold text-sm uppercase">Danh mục dịch vụ</span>
      <button type="button" onclick="closeMobileMenu()" class="p-1 rounded hover:bg-white/15" aria-label="Đóng menu">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-sm">
      <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Trang chủ</a>
      <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Giới thiệu</a>

      <!-- Submenu Thuê xe tự lái -->
      <div>
        <button type="button" onclick="toggleMobileSub('subTuLai')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
          <span>Thuê xe tự lái</span>
          <svg class="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
          </svg>
        </button>
        <div id="subTuLai" class="hidden bg-slate-50 pl-6 pr-4 py-1.5 space-y-1.5 text-[13px] text-slate-700">
          <a href="#xe-4-cho-tu-lai" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe 4 chỗ tự lái</a>
          <a href="#xe-5-cho-tu-lai" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe 5 chỗ tự lái</a>
          <a href="#xe-7-cho-tu-lai" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe 7 chỗ tự lái</a>
          <a href="#xe-dien-vinfast" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
          <a href="#xe-so-san-tu-dong" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe số sàn / Số tự động</a>
        </div>
      </div>

      <!-- Submenu Thuê xe có tài xế -->
      <div>
        <button type="button" onclick="toggleMobileSub('subCoTai')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
          <span>Thuê xe có tài xế</span>
          <svg class="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
          </svg>
        </button>
        <div id="subCoTai" class="hidden bg-slate-50 pl-6 pr-4 py-1.5 space-y-1.5 text-[13px] text-slate-700">
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe 4 chỗ có tài</a>
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe 7 chỗ có tài</a>
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe 16 chỗ</a>
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe 29 chỗ</a>
          <a href="#thue-xe-co-tai" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe Limousine cao cấp</a>
        </div>
      </div>

      <!-- Submenu Dịch vụ & Tuyến điểm -->
      <div>
        <button type="button" onclick="toggleMobileSub('subTuyenDiem')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
          <span>Dịch vụ &amp; Tuyến điểm</span>
          <svg class="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
          </svg>
        </button>
        <div id="subTuyenDiem" class="hidden bg-slate-50 pl-6 pr-4 py-1.5 space-y-1.5 text-[13px] text-slate-700">
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-1.5">+ Đưa đón sân bay Đà Nẵng</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe đi Hội An – Cù Lao Chàm</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe đi Huế – Lăng Cô</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe cưới hỏi / Sự kiện</a>
          <a href="#dich-vu-tuyen-diem" onclick="closeMobileMenu()" class="block py-1.5">+ Thuê xe theo tháng</a>
        </div>
      </div>

      <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Bảng giá</a>
      <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Tin tức</a>
      <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Liên hệ</a>
    </div>
  </aside>

  <!-- =========================================================
       MAIN CONTENT (CHIỀU NGANG 98% TRÊN MÁY TÍNH)
       ========================================================= -->
  <main class="flatsome-container py-3 md:py-5 space-y-7 md:space-y-10">

    <!-- =======================================================
         1. HAI BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
            - Máy tính: 1920 x 1000 px
            - Điện thoại: 300 x 250 px
            - Hình ảnh & chữ nằm trọn bên trong, cách xa viền
         ======================================================= -->
    <section aria-label="Banner nổi bật">
      <div class="hero-slider-wrapper shadow-md" id="heroSlider">
        <div class="hero-slides-track" id="heroSlidesTrack">

          <!-- BANNER 1: Dịch vụ xe du lịch & tự lái Đà Nẵng - Hội An -->
          <div class="hero-slide" style="background: linear-gradient(125deg, #062c54 0%, #0b5394 58%, #1565a8 100%);">
            <!-- Nền trang trí nhẹ bên trong -->
            <div class="absolute inset-0 opacity-15 pointer-events-none" style="background-image: radial-gradient(circle at 80% 25%, #ffffff 0%, transparent 55%);"></div>

            <div class="hero-safe-area">
              <!-- Khối chữ cách xa viền -->
              <div class="w-full md:w-[56%] flex flex-col justify-center space-y-2 md:space-y-4">
                <p class="text-[10px] md:text-sm font-semibold uppercase tracking-wider text-amber-300 m-0">
                  xedulichdananghoian.com
                </p>
                <h1 class="text-[15px] leading-snug sm:text-lg md:text-3xl lg:text-5xl font-extrabold text-white md:leading-tight m-0">
                  Dịch Vụ Xe Du Lịch Giá Rẻ<br class="hidden md:block" /> Hội An – Đà Nẵng
                </h1>
                <p class="text-[11px] leading-relaxed md:text-base lg:text-lg text-blue-100 m-0">
                  Thuê xe tự lái 4–7 chỗ, xe điện VinFast &amp; xe có tài 4–29 chỗ đời mới. Giao xe tận sân bay, khách sạn nhanh chóng.
                </p>
                <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 md:gap-3">
                  <a
                    href="#form-bao-gia"
                    class="inline-flex items-center justify-center px-3 py-1.5 md:px-6 md:py-3 rounded-lg text-[11px] md:text-sm font-bold text-white shadow transition hover:opacity-95"
                    style="background-color: var(--brand-accent);"
                  >
                    Đặt xe báo giá ngay
                  </a>
                  <a
                    href="tel:0906414484"
                    class="inline-flex items-center justify-center px-3 py-1.5 md:px-5 md:py-3 rounded-lg text-[11px] md:text-sm font-bold text-white border border-white/50 hover:bg-white/15 transition"
                  >
                    0906.414.484
                  </a>
                </div>
              </div>

              <!-- Khối ảnh xe đặt gọn bên trong banner (hiển thị trên tablet/desktop để mobile 300x250 thoáng chữ) -->
              <div class="hidden md:flex w-[42%] h-[78%] items-center justify-center">
                <div class="w-full h-full rounded-2xl overflow-hidden border-4 border-white/25 shadow-2xl bg-white/10">
                  <img
                    src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1000"
                    data-fallback="https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T"
                    alt="Xe du lịch Đà Nẵng Hội An đời mới"
                    class="w-full h-full object-cover"
                    onerror="handleImgError(this, 'XE DU LỊCH')"
                  />
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2: Xe điện VinFast & Tuyến du lịch trọn gói -->
          <div class="hero-slide" style="background: linear-gradient(125deg, #0b3b5c 0%, #0f628a 55%, #16809e 100%);">
            <div class="absolute inset-0 opacity-15 pointer-events-none" style="background-image: radial-gradient(circle at 20% 80%, #fbbf24 0%, transparent 50%);"></div>

            <div class="hero-safe-area">
              <!-- Khối chữ cách xa viền -->
              <div class="w-full md:w-[56%] flex flex-col justify-center space-y-2 md:space-y-4">
                <p class="text-[10px] md:text-sm font-semibold uppercase tracking-wider text-amber-300 m-0">
                  Ưu đãi đặt xe sớm 24/7
                </p>
                <h2 class="text-[15px] leading-snug sm:text-lg md:text-3xl lg:text-5xl font-extrabold text-white md:leading-tight m-0">
                  Thuê Xe Điện VinFast &amp;<br class="hidden md:block" /> Tuyến Du Lịch Trọn Gói
                </h2>
                <p class="text-[11px] leading-relaxed md:text-base lg:text-lg text-sky-100 m-0">
                  Đưa đón Sân bay Đà Nẵng, Hội An – Cù Lao Chàm, Bà Nà Hills, Huế – Lăng Cô giá minh bạch, không phát sinh.
                </p>
                <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 md:gap-3">
                  <a
                    href="#bang-gia"
                    class="inline-flex items-center justify-center px-3 py-1.5 md:px-6 md:py-3 rounded-lg text-[11px] md:text-sm font-bold text-white shadow transition hover:opacity-95"
                    style="background-color: var(--brand-accent);"
                  >
                    Xem bảng giá ưu đãi
                  </a>
                  <a
                    href="#xe-dien-vinfast"
                    class="inline-flex items-center justify-center px-3 py-1.5 md:px-5 md:py-3 rounded-lg text-[11px] md:text-sm font-bold text-white border border-white/50 hover:bg-white/15 transition"
                  >
                    Xem xe VinFast
                  </a>
                </div>
              </div>

              <!-- Khối ảnh xe điện đặt gọn trong banner -->
              <div class="hidden md:flex w-[42%] h-[78%] items-center justify-center">
                <div class="w-full h-full rounded-2xl overflow-hidden border-4 border-white/25 shadow-2xl bg-white/10">
                  <img
                    src="https://drive.google.com/thumbnail?id=1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM&sz=w1000"
                    data-fallback="https://lh3.googleusercontent.com/d/1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM"
                    alt="Cho thuê xe điện VinFast Đà Nẵng Hội An"
                    class="w-full h-full object-cover"
                    onerror="handleImgError(this, 'VINFAST')"
                  />
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- Nút chuyển slide trái/phải gọn sát mép (không đè chữ) -->
        <button
          type="button"
          onclick="prevSlide()"
          aria-label="Banner trước"
          class="absolute left-1.5 md:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition"
        >
          <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
          </svg>
        </button>
        <button
          type="button"
          onclick="nextSlide()"
          aria-label="Banner kế tiếp"
          class="absolute right-1.5 md:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition"
        >
          <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
          </svg>
        </button>

        <!-- Dấu chấm chỉ báo slide -->
        <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Slide 1" class="w-6 h-2 rounded-full bg-white transition-all"></button>
          <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Slide 2" class="w-2.5 h-2 rounded-full bg-white/45 transition-all"></button>
        </div>
      </div>
    </section>

    <!-- =======================================================
         2. GIỚI THIỆU NGẮN GỌN (DỄ DỰNG LẠI BẰNG UX BUILDER)
         ======================================================= -->
    <section id="gioi-thieu" class="bg-slate-50 border border-slate-200 rounded-xl p-4 md:p-6">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 md:gap-6 items-center">
        <div class="lg:col-span-7 space-y-2.5">
          <h2 class="text-base md:text-xl font-bold uppercase m-0" style="color: var(--brand-primary-dark);">
            Dịch Vụ Xe Du Lịch Giá Rẻ Hội An – Đà Nẵng
          </h2>
          <p class="text-xs md:text-sm text-slate-600 leading-relaxed m-0">
            <strong>xedulichdananghoian.com</strong> chuyên cung cấp dịch vụ cho thuê xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast và cho thuê xe du lịch có tài xế từ 4 đến 29 chỗ, xe Limousine cao cấp tại khu vực Đà Nẵng – Hội An – Huế. Toàn bộ dàn xe đều là xe đời mới, bảo dưỡng định kỳ, nội thất sạch sẽ cùng đội ngũ tài xế nhiệt tình, am hiểu mọi cung đường miền Trung.
          </p>
        </div>
        <div class="lg:col-span-5 grid grid-cols-2 gap-2.5 md:gap-3">
          <div class="bg-white rounded-lg p-3 border border-slate-200">
            <div class="text-xs md:text-sm font-bold" style="color: var(--brand-primary);">100% Xe Đời Mới</div>
            <div class="text-[11px] md:text-xs text-slate-500 mt-0.5">Sạch sẽ, bảo dưỡng chuẩn hãng</div>
          </div>
          <div class="bg-white rounded-lg p-3 border border-slate-200">
            <div class="text-xs md:text-sm font-bold" style="color: var(--brand-primary);">Giá Trọn Gói</div>
            <div class="text-[11px] md:text-xs text-slate-500 mt-0.5">Minh bạch, không chi phí ẩn</div>
          </div>
          <div class="bg-white rounded-lg p-3 border border-slate-200">
            <div class="text-xs md:text-sm font-bold" style="color: var(--brand-primary);">Giao Xe Tận Nơi</div>
            <div class="text-[11px] md:text-xs text-slate-500 mt-0.5">Sân bay Đà Nẵng &amp; Hội An 24/7</div>
          </div>
          <div class="bg-white rounded-lg p-3 border border-slate-200">
            <div class="text-xs md:text-sm font-bold" style="color: var(--brand-primary);">Hỗ Trợ 0906.414.484</div>
            <div class="text-[11px] md:text-xs text-slate-500 mt-0.5">Thủ tục nhanh gọn trong 5 phút</div>
          </div>
        </div>
      </div>
    </section>

    <!-- =======================================================
         3. DANH MỤC: THUÊ XE TỰ LÁI
         ======================================================= -->
    <div id="thue-xe-tu-lai" class="space-y-8">

      <!-- 3.1 Thuê xe 4 chỗ tự lái -->
      <section id="xe-4-cho-tu-lai">
        <div class="flatsome-section-title">
          <h2>Thuê xe 4 chỗ tự lái</h2>
          <a href="#form-bao-gia" class="text-xs font-semibold hover:underline shrink-0" style="color: var(--brand-primary);">Đặt nhanh &rarr;</a>
        </div>
        <div id="grid-tu-lai-4" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 md:gap-4"></div>
      </section>

      <!-- 3.2 Thuê xe 5 chỗ tự lái -->
      <section id="xe-5-cho-tu-lai">
        <div class="flatsome-section-title">
          <h2>Thuê xe 5 chỗ tự lái</h2>
          <a href="#form-bao-gia" class="text-xs font-semibold hover:underline shrink-0" style="color: var(--brand-primary);">Đặt nhanh &rarr;</a>
        </div>
        <div id="grid-tu-lai-5" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 md:gap-4"></div>
      </section>

      <!-- 3.3 Thuê xe 7 chỗ tự lái -->
      <section id="xe-7-cho-tu-lai">
        <div class="flatsome-section-title">
          <h2>Thuê xe 7 chỗ tự lái</h2>
          <a href="#form-bao-gia" class="text-xs font-semibold hover:underline shrink-0" style="color: var(--brand-primary);">Đặt nhanh &rarr;</a>
        </div>
        <div id="grid-tu-lai-7" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 md:gap-4"></div>
      </section>

      <!-- 3.4 Thuê xe điện (VinFast VF5, VF6, VF7, VF8...) -->
      <section id="xe-dien-vinfast">
        <div class="flatsome-section-title">
          <h2>Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</h2>
          <a href="#form-bao-gia" class="text-xs font-semibold hover:underline shrink-0" style="color: var(--brand-primary);">Đặt nhanh &rarr;</a>
        </div>
        <div id="grid-xe-dien" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 md:gap-4"></div>
      </section>

      <!-- 3.5 Thuê xe số sàn / Số tự động (Bộ lọc nhanh chuẩn Flatsome) -->
      <section id="xe-so-san-tu-dong" class="bg-slate-50 border border-slate-200 rounded-xl p-3.5 md:p-5">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2.5 mb-4 border-b border-slate-200 pb-3">
          <h2 class="text-sm md:text-base font-bold uppercase m-0" style="color: var(--brand-primary-dark);">
            Thuê xe số sàn / Số tự động
          </h2>
          <div class="flex items-center gap-2 overflow-x-auto">
            <button type="button" class="sub-filter-btn active" data-trans="all" onclick="filterTransmission('all', this)">Tất cả</button>
            <button type="button" class="sub-filter-btn" data-trans="AT" onclick="filterTransmission('AT', this)">Số tự động (AT)</button>
            <button type="button" class="sub-filter-btn" data-trans="MT" onclick="filterTransmission('MT', this)">Số sàn (MT)</button>
          </div>
        </div>
        <div id="grid-transmission" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 md:gap-4"></div>
      </section>
    </div>

    <!-- =======================================================
         4. DANH MỤC: THUÊ XE CÓ TÀI XẾ
         ======================================================= -->
    <section id="thue-xe-co-tai">
      <div class="flatsome-section-title">
        <h2>Thuê xe có tài xế</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold hover:underline shrink-0" style="color: var(--brand-primary);">Nhận báo giá &rarr;</a>
      </div>
      <div id="grid-co-tai" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-2.5 md:gap-4"></div>
    </section>

    <!-- =======================================================
         5. DANH MỤC: DỊCH VỤ & TUYẾN ĐIỂM
         ======================================================= -->
    <section id="dich-vu-tuyen-diem">
      <div class="flatsome-section-title">
        <h2>Dịch vụ &amp; Tuyến điểm</h2>
        <a href="#bang-gia" class="text-xs font-semibold hover:underline shrink-0" style="color: var(--brand-primary);">Xem bảng giá &rarr;</a>
      </div>
      <div id="grid-tuyen-diem" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 md:gap-4"></div>
    </section>

    <!-- =======================================================
         6. BẢNG GIÁ THUÊ XE DU LỊCH & TỰ LÁI
         ======================================================= -->
    <section id="bang-gia">
      <div class="flatsome-section-title">
        <h2>Bảng giá thuê xe Đà Nẵng – Hội An</h2>
        <span class="text-xs text-slate-500 hidden sm:inline">Cập nhật mới nhất</span>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 md:gap-5">
        <!-- Bảng giá tuyến điểm có tài xế -->
        <div class="bg-white border border-slate-200 rounded-xl overflow-hidden">
          <div class="px-4 py-2.5 text-white font-bold text-xs md:text-sm uppercase" style="background-color: var(--brand-primary);">
            Bảng giá xe có tài xế theo tuyến phổ biến
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs md:text-sm">
              <thead>
                <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                  <th class="py-2.5 px-3 font-semibold">Tuyến đường</th>
                  <th class="py-2.5 px-2.5 font-semibold text-right">4 chỗ</th>
                  <th class="py-2.5 px-2.5 font-semibold text-right">7 chỗ</th>
                  <th class="py-2.5 px-2.5 font-semibold text-right">16 chỗ</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100">
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Đưa đón sân bay Đà Nẵng (1 chiều)</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">150.000đ</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">200.000đ</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">300.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Đà Nẵng – Hội An (1 chiều)</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">250.000đ</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">300.000đ</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">450.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Đà Nẵng – Bà Nà Hills (2 chiều)</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">580.000đ</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">680.000đ</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">950.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Đà Nẵng – Núi Thần Tài (2 chiều)</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">650.000đ</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">750.000đ</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">1.100.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Đà Nẵng – Huế / Lăng Cô (2 chiều)</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">1.250.000đ</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">1.450.000đ</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">1.950.000đ</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- Bảng giá thuê xe tự lái theo ngày -->
        <div class="bg-white border border-slate-200 rounded-xl overflow-hidden">
          <div class="px-4 py-2.5 text-white font-bold text-xs md:text-sm uppercase" style="background-color: var(--brand-primary-dark);">
            Bảng giá thuê xe tự lái theo ngày
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs md:text-sm">
              <thead>
                <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                  <th class="py-2.5 px-3 font-semibold">Phân khúc xe tự lái</th>
                  <th class="py-2.5 px-2.5 font-semibold">Mẫu tiêu biểu</th>
                  <th class="py-2.5 px-2.5 font-semibold text-right">Giá thuê/ngày</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100">
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Xe 4 chỗ tự lái</td>
                  <td class="py-2.5 px-2.5 text-slate-600">Vios, Cerato, Mazda 3, Elantra</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">600k – 720k</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Xe 5 chỗ gầm cao</td>
                  <td class="py-2.5 px-2.5 text-slate-600">Sonet, CX-3, CX5, Peugeot 3008</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">750k – 1.050k</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Xe 7 chỗ gia đình</td>
                  <td class="py-2.5 px-2.5 text-slate-600">Xpander, Sorento, Sedona, Carnival</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">850k – 1.850k</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Xe điện VinFast</td>
                  <td class="py-2.5 px-2.5 text-slate-600">VF5, VF6, VF7, VF8</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">680k – 1.250k</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-2.5 px-3 font-medium">Thuê xe theo tháng</td>
                  <td class="py-2.5 px-2.5 text-slate-600">Hợp đồng công ty / cá nhân</td>
                  <td class="py-2.5 px-2.5 text-right font-semibold text-red-600">Từ 14.500.000đ</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- =======================================================
         7. DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC)
         ======================================================= -->
    <section id="tin-tuc">
      <div class="flatsome-section-title">
        <h2>Tin tức &amp; Cẩm nang du lịch</h2>
        <span class="text-xs text-slate-500">Kinh nghiệm thuê xe Đà Nẵng – Hội An</span>
      </div>
      <div id="grid-articles" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 md:gap-4"></div>
    </section>

    <!-- =======================================================
         8. FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
         ======================================================= -->
    <section id="form-bao-gia" class="bg-slate-50 border border-slate-200 rounded-xl p-4 md:p-6">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-8 items-start">
        <div class="lg:col-span-5 space-y-3">
          <h2 class="text-base md:text-xl font-bold uppercase m-0" style="color: var(--brand-primary-dark);">
            Gửi Yêu Cầu &amp; Nhận Báo Giá Nhanh
          </h2>
          <p class="text-xs md:text-sm text-slate-600 leading-relaxed m-0">
            Quý khách chỉ cần để lại thông tin lịch trình, loại xe mong muốn và ngày nhận xe. Đội ngũ tư vấn của <strong>xedulichdananghoian.com</strong> sẽ gọi lại báo giá tốt nhất trong vòng 5 phút.
          </p>
          <div class="space-y-2 pt-1 text-xs md:text-sm text-slate-700">
            <div class="flex items-center gap-2">
              <span class="w-2 h-2 rounded-full" style="background-color: var(--brand-accent);"></span>
              <span><strong>Hotline / Zalo:</strong> <a href="tel:0906414484" class="font-bold text-red-600 hover:underline">0906.414.484</a></span>
            </div>
            <div class="flex items-center gap-2">
              <span class="w-2 h-2 rounded-full" style="background-color: var(--brand-accent);"></span>
              <span><strong>Website:</strong> xedulichdananghoian.com</span>
            </div>
            <div class="flex items-center gap-2">
              <span class="w-2 h-2 rounded-full" style="background-color: var(--brand-accent);"></span>
              <span><strong>Địa chỉ:</strong> Đà Nẵng</span>
            </div>
          </div>
        </div>

        <form id="quoteForm" onsubmit="submitQuoteForm(event)" class="lg:col-span-7 bg-white border border-slate-200 rounded-xl p-4 md:p-5 space-y-3 shadow-sm">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
              <input
                type="text"
                id="qName"
                required
                placeholder="Nhập họ tên quý khách"
                class="w-full px-3 py-2 text-xs md:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b5394]"
              />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
              <input
                type="tel"
                id="qPhone"
                required
                placeholder="VD: 0906.414.484"
                class="w-full px-3 py-2 text-xs md:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b5394]"
              />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ cần thuê</label>
              <select
                id="qService"
                class="w-full px-3 py-2 text-xs md:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-[#0b5394]"
              >
                <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái</option>
                <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái</option>
                <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái</option>
                <option value="Thuê xe điện VinFast">Thuê xe điện VinFast (VF5, VF6, VF7...)</option>
                <option value="Thuê xe có tài xế (4-29 chỗ / Limousine)">Thuê xe có tài xế (4-29 chỗ / Limousine)</option>
                <option value="Đưa đón sân bay / Tuyến điểm du lịch">Đưa đón sân bay / Tuyến điểm du lịch</option>
                <option value="Thuê xe cưới hỏi / Thuê theo tháng">Thuê xe cưới hỏi / Thuê theo tháng</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Ngày dự kiến sử dụng</label>
              <input
                type="date"
                id="qDate"
                class="w-full px-3 py-2 text-xs md:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b5394]"
              />
            </div>
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Dòng xe / Lịch trình chi tiết</label>
            <textarea
              id="qNote"
              rows="3"
              placeholder="Ví dụ: Cần thuê xe Xpander 2022 tự lái 3 ngày giao tại sân bay Đà Nẵng hoặc xe 7 chỗ đi Hội An - Bà Nà..."
              class="w-full px-3 py-2 text-xs md:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0b5394]"
            ></textarea>
          </div>

          <button
            type="submit"
            class="w-full sm:w-auto px-6 py-2.5 rounded-lg text-white font-bold text-xs md:text-sm transition shadow hover:opacity-95"
            style="background-color: var(--brand-accent);"
          >
            Gửi yêu cầu báo giá ngay
          </button>
        </form>
      </div>
    </section>

    <!-- =======================================================
         9. GOOGLE MAP ĐÀ NẴNG & FANPAGE FACEBOOK NGOÀI TRANG CHỦ
         ======================================================= -->
    <section id="lien-he">
      <div class="flatsome-section-title">
        <h2>Bản đồ chỉ đường &amp; Fanpage chính thức</h2>
        <span class="text-xs text-slate-500">Đà Nẵng – Hotline: 0906.414.484</span>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 md:gap-6">
        <!-- Google Map Đà Nẵng -->
        <div class="lg:col-span-7 bg-white border border-slate-200 rounded-xl overflow-hidden flex flex-col">
          <div class="px-4 py-2.5 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
            <span class="text-xs md:text-sm font-bold text-slate-800">Vị trí trên Google Map – Đà Nẵng</span>
            <a
              href="https://maps.google.com/?q=Da+Nang,+Vietnam"
              target="_blank"
              rel="noopener noreferrer"
              class="text-xs font-semibold hover:underline"
              style="color: var(--brand-primary);"
            >
              Mở Google Maps &rarr;
            </a>
          </div>
          <div class="w-full h-[320px] md:h-[360px] bg-slate-100">
            <iframe
              title="Google Map Dịch vụ xe du lịch Đà Nẵng Hội An"
              src="https://www.google.com/maps?q=%C4%90%C3%A0%20N%E1%BA%B5ng,%20Vi%E1%BB%87t%20Nam&output=embed"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>

        <!-- Fanpage Facebook ngoài trang chủ -->
        <div class="lg:col-span-5 bg-white border border-slate-200 rounded-xl overflow-hidden flex flex-col">
          <div class="px-4 py-2.5 bg-slate-50 border-b border-slate-200 flex items-center justify-between">
            <span class="text-xs md:text-sm font-bold text-slate-800">Fanpage Facebook Chính Thức</span>
            <a
              href="https://www.facebook.com/profile.php?id=100066825817529"
              target="_blank"
              rel="noopener noreferrer"
              class="text-xs font-semibold text-blue-600 hover:underline"
            >
              Xem trang &rarr;
            </a>
          </div>

          <div class="p-3.5 flex-1 flex flex-col justify-between gap-3">
            <!-- Thẻ Fanpage luôn hiển thị rõ nét ngay cả khi trình duyệt chặn iframe bên thứ 3 -->
            <div class="rounded-lg border border-slate-200 overflow-hidden bg-slate-50">
              <div class="p-3.5 flex items-center gap-3 bg-white border-b border-slate-100">
                <img
                  src="https://drive.google.com/thumbnail?id=1r5XpaFAAksErWOZBZCRF_IQk7emUVDKC&sz=w200"
                  data-fallback="https://lh3.googleusercontent.com/d/1r5XpaFAAksErWOZBZCRF_IQk7emUVDKC"
                  alt="Avatar Fanpage"
                  class="w-12 h-12 rounded-full object-contain border border-slate-200 bg-white p-0.5 shrink-0"
                  onerror="handleImgError(this, 'FB')"
                />
                <div class="min-w-0">
                  <div class="text-xs md:text-sm font-bold text-slate-900 truncate">
                    Dịch Vụ Xe Du Lịch Giá Rẻ Hội An - Đà Nẵng
                  </div>
                  <div class="text-[11px] text-slate-500">Hotline / Zalo: 0906.414.484 • Hoạt động 24/7</div>
                </div>
              </div>
              <!-- Facebook Page Plugin Iframe -->
              <div class="w-full h-[185px] overflow-hidden bg-white">
                <iframe
                  title="Fanpage Dịch vụ xe du lịch giá rẻ Hội An - Đà Nẵng"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100066825817529&tabs=timeline&width=500&height=185&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                  width="100%"
                  height="185"
                  style="border:none;overflow:hidden;"
                  scrolling="no"
                  frameborder="0"
                  allowfullscreen="true"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                ></iframe>
              </div>
            </div>

            <div class="flex flex-wrap items-center gap-2">
              <a
                href="https://www.facebook.com/profile.php?id=100066825817529"
                target="_blank"
                rel="noopener noreferrer"
                class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg text-xs font-bold text-white bg-[#1877f2] hover:bg-[#1465d1] transition"
              >
                <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                  <path d="M22 12a10 10 0 10-11.56 9.88v-6.99H7.9V12h2.54V9.8c0-2.5 1.49-3.89 3.78-3.89 1.09 0 2.24.2 2.24.2v2.46h-1.26c-1.24 0-1.63.77-1.63 1.56V12h2.78l-.44 2.89h-2.34v6.99A10 10 0 0022 12z"/>
                </svg>
                Truy cập Fanpage Facebook
              </a>
              <a
                href="https://zalo.me/0906414484"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center px-4 py-2.5 rounded-lg text-xs font-bold text-white bg-[#0068ff] hover:bg-[#0055d4] transition"
              >
                Chat Zalo
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- =========================================================
       FOOTER CHUẨN FLATSOME ĐƠN GIẢN, SẠCH ĐẸP
       ========================================================= -->
  <footer class="mt-8 text-white" style="background-color: var(--brand-primary-dark);">
    <div class="flatsome-container py-8">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-xs md:text-sm">
        <!-- Cột 1: Thông tin thương hiệu -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1r5XpaFAAksErWOZBZCRF_IQk7emUVDKC&sz=w300"
              data-fallback="https://lh3.googleusercontent.com/d/1r5XpaFAAksErWOZBZCRF_IQk7emUVDKC"
              alt="Logo footer"
              class="h-10 w-auto object-contain bg-white rounded p-1"
              onerror="handleImgError(this, 'LOGO')"
            />
            <span class="font-bold text-sm uppercase">xedulichdananghoian.com</span>
          </div>
          <p class="text-blue-100/90 leading-relaxed text-xs m-0">
            Dịch vụ xe du lịch giá rẻ Hội An – Đà Nẵng uy tín hàng đầu. Chuyên cho thuê xe tự lái, xe điện VinFast, xe hợp đồng 4–29 chỗ &amp; Limousine.
          </p>
          <ul class="space-y-1.5 text-xs text-blue-100 list-none p-0 m-0">
            <li><strong>Địa chỉ:</strong> Đà Nẵng</li>
            <li><strong>Hotline / Zalo:</strong> <a href="tel:0906414484" class="text-amber-300 font-bold hover:underline">0906.414.484</a></li>
            <li><strong>Website:</strong> xedulichdananghoian.com</li>
          </ul>
        </div>

        <!-- Cột 2: Thuê xe tự lái -->
        <div>
          <h3 class="text-xs md:text-sm font-bold uppercase tracking-wide mb-3 pb-1.5 border-b border-white/20">Thuê xe tự lái</h3>
          <ul class="space-y-2 text-xs text-blue-100 list-none p-0 m-0">
            <li><a href="#xe-4-cho-tu-lai" class="hover:text-amber-300 transition">Thuê xe 4 chỗ tự lái</a></li>
            <li><a href="#xe-5-cho-tu-lai" class="hover:text-amber-300 transition">Thuê xe 5 chỗ tự lái</a></li>
            <li><a href="#xe-7-cho-tu-lai" class="hover:text-amber-300 transition">Thuê xe 7 chỗ tự lái</a></li>
            <li><a href="#xe-dien-vinfast" class="hover:text-amber-300 transition">Thuê xe điện VinFast VF5, VF6, VF7</a></li>
            <li><a href="#xe-so-san-tu-dong" class="hover:text-amber-300 transition">Thuê xe số sàn / Số tự động</a></li>
          </ul>
        </div>

        <!-- Cột 3: Xe có tài & Tuyến điểm -->
        <div>
          <h3 class="text-xs md:text-sm font-bold uppercase tracking-wide mb-3 pb-1.5 border-b border-white/20">Xe có tài &amp; Tuyến điểm</h3>
          <ul class="space-y-2 text-xs text-blue-100 list-none p-0 m-0">
            <li><a href="#thue-xe-co-tai" class="hover:text-amber-300 transition">Thuê xe 4 – 7 – 16 – 29 chỗ có tài</a></li>
            <li><a href="#thue-xe-co-tai" class="hover:text-amber-300 transition">Thuê xe Limousine cao cấp</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Đưa đón sân bay Đà Nẵng</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Xe đi Hội An – Bà Nà – Huế</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe cưới hỏi / Theo tháng</a></li>
          </ul>
        </div>

        <!-- Cột 4: Hỗ trợ khách hàng -->
        <div>
          <h3 class="text-xs md:text-sm font-bold uppercase tracking-wide mb-3 pb-1.5 border-b border-white/20">Hỗ trợ nhanh</h3>
          <ul class="space-y-2 text-xs text-blue-100 list-none p-0 m-0">
            <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá thuê xe mới nhất</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Cẩm nang du lịch miền Trung</a></li>
            <li><a href="#form-bao-gia" class="hover:text-amber-300 transition">Form yêu cầu báo giá</a></li>
            <li><a href="https://www.facebook.com/profile.php?id=100066825817529" target="_blank" rel="noopener noreferrer" class="hover:text-amber-300 transition">Fanpage Facebook chính thức</a></li>
          </ul>
        </div>
      </div>
    </div>

    <div class="border-t border-white/15 py-3 text-center text-[11px] md:text-xs text-blue-200 px-3">
      © 2026 xedulichdananghoian.com – Dịch vụ xe du lịch giá rẻ Hội An - Đà Nẵng. Hotline: 0906.414.484.
    </div>
  </footer>

  <!-- =========================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       ========================================================= -->
  <div class="floating-contact-group" aria-label="Liên hệ nhanh">
    <!-- Zalo -->
    <a
      href="https://zalo.me/0906414484"
      target="_blank"
      rel="noopener noreferrer"
      class="contact-fab fab-zalo"
      aria-label="Chat Zalo 0906.414.484"
    >
      <span class="w-8 h-8 rounded-full bg-white text-[#0068ff] font-extrabold text-[11px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="contact-fab-label">Chat Zalo</span>
    </a>

    <!-- Facebook -->
    <a
      href="https://www.facebook.com/profile.php?id=100066825817529"
      target="_blank"
      rel="noopener noreferrer"
      class="contact-fab fab-fb"
      aria-label="Fanpage Facebook"
    >
      <span class="w-8 h-8 rounded-full bg-white text-[#1877f2] flex items-center justify-center shrink-0">
        <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
          <path d="M22 12a10 10 0 10-11.56 9.88v-6.99H7.9V12h2.54V9.8c0-2.5 1.49-3.89 3.78-3.89 1.09 0 2.24.2 2.24.2v2.46h-1.26c-1.24 0-1.63.77-1.63 1.56V12h2.78l-.44 2.89h-2.34v6.99A10 10 0 0022 12z"/>
        </svg>
      </span>
      <span class="contact-fab-label">Facebook</span>
    </a>

    <!-- Hotline -->
    <a
      href="tel:0906414484"
      class="contact-fab fab-hotline"
      aria-label="Gọi Hotline 0906.414.484"
    >
      <span class="w-8 h-8 rounded-full bg-white text-[#e53935] flex items-center justify-center shrink-0">
        <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
          <path d="M6.62 10.79a15.05 15.05 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24 11.36 11.36 0 003.58.57 1 1 0 011 1V20a1 1 0 01-1 1A17 17 0 013 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.25.2 2.45.57 3.58a1 1 0 01-.25 1.01l-2.2 2.2z"/>
        </svg>
      </span>
      <span class="contact-fab-label">0906.414.484</span>
    </a>
  </div>

  <!-- =========================================================
       MODAL CHI TIẾT XE / BÀI VIẾT & NGĂN KÉO GIỎ HÀNG
       ========================================================= -->
  <!-- Modal Chi tiết -->
  <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/55 p-3" onclick="if(event.target===this) closeDetailModal()">
    <div class="bg-white rounded-xl max-w-lg w-full max-h-[90vh] overflow-y-auto shadow-2xl">
      <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200">
        <h3 id="modalTitle" class="text-sm md:text-base font-bold text-slate-900 m-0 pr-4"></h3>
        <button type="button" onclick="closeDetailModal()" class="p-1 rounded-lg hover:bg-slate-100 text-slate-500">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div id="modalBody" class="p-4 space-y-3 text-xs md:text-sm text-slate-700"></div>
    </div>
  </div>

  <!-- Ngăn kéo Giỏ đặt xe -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="closeCartDrawer()"></div>
  <aside
    id="cartDrawer"
    class="fixed top-0 right-0 bottom-0 w-[330px] max-w-[92vw] bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col"
  >
    <div class="flex items-center justify-between px-4 py-3 text-white" style="background-color: var(--brand-primary);">
      <span class="font-bold text-sm uppercase">Giỏ đặt xe của bạn</span>
      <button type="button" onclick="closeCartDrawer()" class="p-1 rounded hover:bg-white/15">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-3.5 space-y-3"></div>

    <div class="border-t border-slate-200 p-4 space-y-3 bg-slate-50">
      <div class="flex items-center justify-between text-sm font-bold">
        <span>Tạm tính:</span>
        <span id="cartTotalPrice" class="text-red-600">0đ</span>
      </div>
      <button
        type="button"
        onclick="checkoutCart()"
        class="w-full py-2.5 rounded-lg text-white font-bold text-xs md:text-sm transition"
        style="background-color: var(--brand-accent);"
      >
        Gửi yêu cầu đặt các xe đã chọn
      </button>
    </div>
  </aside>

  <!-- Hộp thông báo Toast (không dùng alert) -->
  <div
    id="toastBox"
    class="fixed top-4 right-4 z-[100] hidden max-w-xs bg-slate-900 text-white text-xs md:text-sm px-4 py-3 rounded-lg shadow-xl border-l-4 border-amber-400"
  ></div>

  <!-- =========================================================
       JAVASCRIPT QUẢN LÝ DỮ LIỆU XE, SLIDER, TÌM KIẾM & GIỎ HÀNG
       ========================================================= -->
  <script>
    /* Hàm tạo link ảnh Google Drive chuẩn hiển thị nhanh & fallback an toàn */
    function driveImg(id) {
      return `https://drive.google.com/thumbnail?id=${id}&sz=w800`;
    }
    function driveFallback(id) {
      return `https://lh3.googleusercontent.com/d/${id}`;
    }

    function handleImgError(img, label) {
      try {
        if (!img.dataset.triedFallback && img.dataset.fallback) {
          img.dataset.triedFallback = '1';
          img.src = img.dataset.fallback;
          return;
        }
        img.onerror = null;
        const safeText = encodeURIComponent(label || 'Xe Du Lich');
        img.src = `https://placehold.co/600x450/eef3f9/0b5394?text=${safeText}`;
      } catch (e) {
        img.onerror = null;
      }
    }

    /* Dữ liệu sản phẩm bám sát 100% danh mục, tên xe & link Google Drive của khách hàng */
    const PRODUCTS = [
      // 1. Thuê xe 4 chỗ tự lái
      {
        id: 'vios-2021',
        category: 'tu-lai-4',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        name: 'XE VIOS 2021 AT',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        oldPrice: 750000,
        price: 600000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '4 - 5 chỗ',
        desc: 'Toyota Vios 2021 số tự động vận hành êm ái, tiết kiệm nhiên liệu, phù hợp di chuyển phố cổ Hội An và trung tâm Đà Nẵng.'
      },
      {
        id: 'cerato-2020',
        category: 'tu-lai-4',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        name: 'XE KIA CERATO 2020 AT',
        driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
        oldPrice: 850000,
        price: 700000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '4 - 5 chỗ',
        desc: 'Kia Cerato 2020 số tự động kiểu dáng thể thao, khoang nội thất rộng rãi, màn hình giải trí hiện đại.'
      },
      {
        id: 'mazda3-2019',
        category: 'tu-lai-4',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        name: 'XE MAZDA 3 2019',
        driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
        oldPrice: 850000,
        price: 700000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '4 - 5 chỗ',
        desc: 'Mazda 3 2019 thiết kế sang trọng, cảm giác lái chắc chắn, đầy đủ camera lùi và cảm biến an toàn.'
      },
      {
        id: 'elantra-2020',
        category: 'tu-lai-4',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        name: 'XE ELANTRA 2020 AT',
        driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
        oldPrice: 850000,
        price: 720000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '4 - 5 chỗ',
        desc: 'Hyundai Elantra 2020 AT cách âm tốt, điều hòa mát sâu, lựa chọn lý tưởng cho gia đình trẻ và khách công tác.'
      },

      // 2. Thuê xe 5 chỗ tự lái
      {
        id: 'peugeot-3008',
        category: 'tu-lai-5',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        name: 'XE PEUGEOT 3008 2020',
        driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
        oldPrice: 1250000,
        price: 1050000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '5 chỗ SUV',
        desc: 'Peugeot 3008 2020 phong cách châu Âu đẳng cấp, khoang lái i-Cockpit hiện đại, gầm cao đi đường đèo êm ái.'
      },
      {
        id: 'cx5-2021',
        category: 'tu-lai-5',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        name: 'XE CX5 2021',
        driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
        oldPrice: 1150000,
        price: 950000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '5 chỗ SUV',
        desc: 'Mazda CX-5 2021 gầm cao 5 chỗ rộng rãi, cốp lớn chứa nhiều hành lý cho chuyến du lịch Đà Nẵng – Hội An – Huế.'
      },
      {
        id: 'cx3-2023',
        category: 'tu-lai-5',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        name: 'XE MAZDA CX-3 2023',
        driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
        oldPrice: 950000,
        price: 800000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '5 chỗ CUV',
        desc: 'Mazda CX-3 đời 2023 mới tinh, linh hoạt trong đô thị và vững vàng khi leo đèo Hải Vân hay Bán đảo Sơn Trà.'
      },
      {
        id: 'sonet-2023',
        category: 'tu-lai-5',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        name: 'XE KIA SONET 2023',
        driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
        oldPrice: 900000,
        price: 750000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '5 chỗ CUV',
        desc: 'Kia Sonet 2023 nhỏ gọn, gầm cao, tiết kiệm xăng và trang bị đầy đủ tiện nghi công nghệ.'
      },

      // 3. Thuê xe 7 chỗ tự lái
      {
        id: 'sedona-2019',
        category: 'tu-lai-7',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        name: 'XE SEDONA 2019',
        driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
        oldPrice: 1450000,
        price: 1200000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '7 chỗ MPV',
        desc: 'Kia Sedona 2019 cửa lùa điện tiện lợi, 3 hàng ghế cực kỳ rộng rãi cho nhóm gia đình và bạn bè.'
      },
      {
        id: 'xpander-2022',
        category: 'tu-lai-7',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        name: 'XE XPANDER 2022 AT',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        oldPrice: 1050000,
        price: 850000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '7 chỗ MPV',
        desc: 'Mitsubishi Xpander 2022 AT (hỗ trợ cả bản số sàn MT theo yêu cầu), bền bỉ, siêu tiết kiệm nhiên liệu.'
      },
      {
        id: 'carnival-2022',
        category: 'tu-lai-7',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        name: 'XE CARNIVAL 2022',
        driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
        oldPrice: 2200000,
        price: 1850000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '7 chỗ VIP',
        desc: 'Kia Carnival 2022 dòng MPV cao cấp hàng đầu, nội thất thương gia sang trọng, êm ái trên mọi hành trình.'
      },
      {
        id: 'sorento-2021',
        category: 'tu-lai-7',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        name: 'XE KIA SORENTO 2021',
        driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
        oldPrice: 1400000,
        price: 1200000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '7 chỗ SUV',
        desc: 'Kia Sorento 2021 SUV 7 chỗ mạnh mẽ, ngoại thất lịch lãm, an toàn vượt trội khi đi xa.'
      },

      // 4. Thuê xe điện VinFast
      {
        id: 'vinfast-vf5',
        category: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        name: 'Vinfast VF5',
        driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
        oldPrice: 800000,
        price: 680000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '5 chỗ Điện',
        desc: 'VinFast VF5 vận hành êm ái không tiếng ồn, chi phí sạc cực tiết kiệm, trạm sạc phủ khắp Đà Nẵng – Hội An.'
      },
      {
        id: 'vinfast-vf6',
        category: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        name: 'Vinfast VF6',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        oldPrice: 1100000,
        price: 900000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '5 chỗ Điện',
        desc: 'VinFast VF6 kiểu dáng châu Âu hiện đại, quãng đường di chuyển ấn tượng, trợ lý ảo thông minh.'
      },
      {
        id: 'vinfast-vf7',
        category: 'xe-dien',
        categoryLabel: 'Thuê xe điện VinFast',
        name: 'Vinfast VF7',
        driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
        oldPrice: 1350000,
        price: 1100000,
        unit: '/ngày',
        transmission: 'AT',
        seats: '5 chỗ Điện',
        desc: 'VinFast VF7 thiết kế cá tính, động cơ mạnh mẽ, trải nghiệm lái xe điện cao cấp tại Đà Nẵng.'
      },

      // Xe bản số sàn (MT) phục vụ bộ lọc Số sàn / Số tự động dùng ảnh thực tế cùng dàn xe
      {
        id: 'vios-mt',
        category: 'so-san',
        categoryLabel: 'Thuê xe số sàn / Số tự động',
        name: 'XE VIOS SỐ SÀN (MT)',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        oldPrice: 650000,
        price: 550000,
        unit: '/ngày',
        transmission: 'MT',
        seats: '4 - 5 chỗ',
        desc: 'Toyota Vios số sàn giá siêu tiết kiệm, máy bền bỉ, phù hợp khách quen lái xe số sàn đi công tác & du lịch.'
      },
      {
        id: 'xpander-mt',
        category: 'so-san',
        categoryLabel: 'Thuê xe số sàn / Số tự động',
        name: 'XE XPANDER SỐ SÀN (MT)',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        oldPrice: 900000,
        price: 750000,
        unit: '/ngày',
        transmission: 'MT',
        seats: '7 chỗ MPV',
        desc: 'Mitsubishi Xpander số sàn 7 chỗ rộng rãi, tiết kiệm nhiên liệu tối đa cho hành trình dài ngày.'
      },

      // 5. Thuê xe có tài xế
      {
        id: 'co-tai-4',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe 4 chỗ có tài',
        driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
        oldPrice: 950000,
        price: 800000,
        unit: '/ngày',
        transmission: 'Có tài xế',
        seats: '4 chỗ',
        desc: 'Xe 4 chỗ đời mới kèm tài xế lịch sự, rành đường Đà Nẵng – Hội An – Huế, đón trả đúng giờ.'
      },
      {
        id: 'co-tai-7',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe 7 chỗ có tài',
        driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
        oldPrice: 1150000,
        price: 950000,
        unit: '/ngày',
        transmission: 'Có tài xế',
        seats: '7 chỗ',
        desc: 'Xe 7 chỗ rộng rãi kèm tài xế chuyên nghiệp, phù hợp gia đình đi tham quan trọn ngày.'
      },
      {
        id: 'co-tai-16',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe 16 chỗ',
        driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
        oldPrice: 1650000,
        price: 1400000,
        unit: '/ngày',
        transmission: 'Có tài xế',
        seats: '16 chỗ',
        desc: 'Ford Transit / Hyundai Solati 16 chỗ đời mới, máy lạnh mát sâu, phục vụ đoàn du lịch & công ty.'
      },
      {
        id: 'co-tai-29',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe 29 chỗ',
        driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
        oldPrice: 2800000,
        price: 2400000,
        unit: '/ngày',
        transmission: 'Có tài xế',
        seats: '29 chỗ',
        desc: 'Xe 29 chỗ Thaco / Samco ghế ngả êm ái, khoang hành lý rộng, chuyên phục vụ tour đoàn lớn.'
      },
      {
        id: 'co-tai-limousine',
        category: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        name: 'Thuê xe Limousine cao cấp',
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        oldPrice: 2600000,
        price: 2200000,
        unit: '/ngày',
        transmission: 'Có tài xế',
        seats: '9 - 11 chỗ VIP',
        desc: 'Dòng xe Limousine hạng thương gia với ghế massage, wifi tốc độ cao, phục vụ khách VIP & đối tác.'
      },

      // 6. Dịch vụ & Tuyến điểm
      {
        id: 'dv-san-bay',
        category: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Đưa đón sân bay Đà Nẵng',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        oldPrice: 200000,
        price: 150000,
        unit: '/chiều',
        transmission: 'Trọn gói',
        seats: '4 - 29 chỗ',
        desc: 'Đón tiễn sân bay Quốc tế Đà Nẵng về khách sạn trung tâm hoặc phố cổ Hội An nhanh chóng, chờ chuyến bay miễn phí.'
      },
      {
        id: 'dv-hoi-an',
        category: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe đi Hội An – Cù Lao Chàm',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        oldPrice: 320000,
        price: 250000,
        unit: '/chiều',
        transmission: 'Trọn gói',
        seats: '4 - 29 chỗ',
        desc: 'Xe riêng đón tận khách sạn đi phố cổ Hội An, Rừng Dừa Bảy Mẫu và cảng Cửa Đại đi Cù Lao Chàm.'
      },
      {
        id: 'dv-ba-na',
        category: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        oldPrice: 700000,
        price: 580000,
        unit: '/2 chiều',
        transmission: 'Trọn gói',
        seats: '4 - 29 chỗ',
        desc: 'Xe đưa đón 2 chiều đi KDL Bà Nà Hills hoặc Công viên suối khoáng nóng Núi Thần Tài, tài xế chờ đón chu đáo.'
      },
      {
        id: 'dv-hue-lang-co',
        category: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe đi Huế – Lăng Cô',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        oldPrice: 1500000,
        price: 1250000,
        unit: '/2 chiều',
        transmission: 'Trọn gói',
        seats: '4 - 29 chỗ',
        desc: 'Hành trình khám phá Đèo Hải Vân, Vịnh Lăng Cô, Đầm Lập An và Cố đô Huế trọn gói trong ngày.'
      },
      {
        id: 'dv-cuoi-hoi',
        category: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe cưới hỏi / Sự kiện',
        driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
        oldPrice: 1800000,
        price: 1500000,
        unit: '/gói',
        transmission: 'Trọn gói',
        seats: 'Xe hoa & đoàn',
        desc: 'Cho thuê xe hoa đời mới sang trọng và xe 16–29 chỗ rước dâu, phục vụ sự kiện, hội nghị tại Đà Nẵng – Hội An.'
      },
      {
        id: 'dv-theo-thang',
        category: 'tuyen-diem',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        name: 'Thuê xe theo tháng',
        driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
        oldPrice: 16500000,
        price: 14500000,
        unit: '/tháng',
        transmission: 'Hợp đồng',
        seats: 'Tự lái / Có tài',
        desc: 'Gói thuê xe theo tháng ưu đãi đặc biệt cho doanh nghiệp, chuyên gia và cá nhân, xuất hóa đơn VAT đầy đủ.'
      }
    ];

    /* Dữ liệu bài viết trang chủ */
    const ARTICLES = [
      {
        id: 'art-1',
        title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng – Hội An tiết kiệm và an toàn',
        date: '12/12/2026',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        excerpt: 'Cần chuẩn bị giấy tờ gì, kiểm tra xe ra sao và mẹo đặt xe sớm để nhận giá tốt nhất khi du lịch Đà Nẵng – Hội An.',
        content: 'Khi thuê xe tự lái tại Đà Nẵng – Hội An, quý khách chỉ cần chuẩn bị CCCD gắn chip và GPLX hạng B1/B2 hợp lệ. Trước khi nhận xe, hãy cùng nhân viên kiểm tra ngoại thất, mức xăng/pin và chụp ảnh đối chiếu. Đặt xe trước 2–3 ngày tại xedulichdananghoian.com giúp bạn dễ dàng chọn đúng mẫu xe đời mới với giá ưu đãi nhất.'
      },
      {
        id: 'art-2',
        title: 'Trải nghiệm thuê xe điện VinFast VF5, VF6, VF7 khám phá miền Trung',
        date: '08/12/2026',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        excerpt: 'Xu hướng du lịch xanh với xe điện VinFast: êm ái, tiết kiệm chi phí nhiên liệu và hệ thống trạm sạc phủ khắp thành phố.',
        content: 'Các dòng xe điện VinFast VF5, VF6, VF7 đang trở thành lựa chọn hàng đầu của du khách tại Đà Nẵng nhờ khả năng vận hành êm ái, không mùi xăng và chi phí sạc cực kỳ tiết kiệm. Hệ thống trạm sạc VinFast có mặt dày đặc tại trung tâm Đà Nẵng, Ngũ Hành Sơn và phố cổ Hội An giúp bạn an tâm vi vu cả ngày.'
      },
      {
        id: 'art-3',
        title: 'Lịch trình du lịch Đà Nẵng – Bà Nà Hills – Hội An trọn gói 1 ngày bằng xe riêng',
        date: '02/12/2026',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        excerpt: 'Gợi ý khung giờ di chuyển hợp lý để check-in Cầu Vàng Bà Nà buổi sáng và ngắm đèn lồng phố cổ Hội An buổi tối.',
        content: 'Buổi sáng 7h30 xe đón tại khách sạn khởi hành đi Bà Nà Hills, tham quan Cầu Vàng, Làng Pháp và vui chơi tại Fantasy Park. 15h00 xe đón về lại thành phố nghỉ ngơi, sau đó 16h30 di chuyển vào phố cổ Hội An dạo bộ, thưởng thức cao lầu và thả hoa đăng trên sông Hoài trước khi xe đưa về lại Đà Nẵng lúc 21h00.'
      },
      {
        id: 'art-4',
        title: 'Những cung đường biển đẹp nhất từ Đà Nẵng đi Huế qua Đèo Hải Vân – Lăng Cô',
        date: '25/11/2026',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        excerpt: 'Đừng chỉ đi hầm Hải Vân, hãy thử cung đường đèo huyền thoại ngắm trọn vịnh Lăng Cô và đầm Lập An thơ mộng.',
        content: 'Hành trình từ Đà Nẵng ra Huế qua Đèo Hải Vân mang đến tầm nhìn tuyệt đẹp hướng ra biển Đông. Trên đường đi, quý khách có thể dừng chân tại Hải Vân Quan, chụp ảnh tại cây thông cô đơn, thưởng thức hải sản tươi ngon bên Đầm Lập An và bãi biển Lăng Cô trước khi vào tham quan Đại Nội Huế.'
      }
    ];

    /* Định dạng tiền VNĐ */
    function formatVND(num) {
      return Number(num).toLocaleString('vi-VN') + '₫';
    }

    /* Tính % giảm giá chuẩn Flatsome */
    function calcDiscount(oldP, newP) {
      if (!oldP || oldP <= newP) return 0;
      return Math.round(((oldP - newP) / oldP) * 100);
    }

    /* Render 1 thẻ sản phẩm chuẩn Flatsome */
    function renderProductCard(item) {
      const discount = calcDiscount(item.oldPrice, item.price);
      return `
        <article class="product-card">
          <div class="product-thumb-wrap cursor-pointer" onclick="openProductModal('${item.id}')">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img
              src="${driveImg(item.driveId)}"
              data-fallback="${driveFallback(item.driveId)}"
              alt="${item.name}"
              loading="lazy"
              onerror="handleImgError(this, '${item.name.replace(/'/g, '')}')"
            />
          </div>
          <div class="p-2.5 md:p-3 flex flex-col flex-1 justify-between">
            <div>
              <h3 class="flatsome-product-title cursor-pointer hover:text-[#0b5394]" onclick="openProductModal('${item.id}')">
                ${item.name}
              </h3>
              <div class="flex flex-wrap items-baseline gap-x-1 mt-1">
                ${item.oldPrice ? `<span class="flatsome-price-old">${formatVND(item.oldPrice)}</span>` : ''}
                <span class="flatsome-price-sale">${formatVND(item.price)}<span class="text-[10px] font-medium text-slate-500">${item.unit}</span></span>
              </div>
            </div>
            <div class="mt-2.5 pt-2 border-t border-slate-100 flex items-center gap-1.5">
              <button
                type="button"
                onclick="addToCart('${item.id}')"
                class="flex-1 py-1.5 px-2 rounded text-[11px] md:text-xs font-semibold text-white transition hover:opacity-95"
                style="background-color: var(--brand-primary);"
              >
                Đặt xe
              </button>
              <button
                type="button"
                onclick="openProductModal('${item.id}')"
                class="py-1.5 px-2 rounded text-[11px] md:text-xs font-semibold border border-slate-200 text-slate-700 hover:bg-slate-50 transition"
              >
                Chi tiết
              </button>
            </div>
          </div>
        </article>
      `;
    }

    /* Render toàn bộ danh mục sản phẩm */
    function renderAllSections() {
      document.getElementById('grid-tu-lai-4').innerHTML = PRODUCTS.filter(p => p.category === 'tu-lai-4').map(renderProductCard).join('');
      document.getElementById('grid-tu-lai-5').innerHTML = PRODUCTS.filter(p => p.category === 'tu-lai-5').map(renderProductCard).join('');
      document.getElementById('grid-tu-lai-7').innerHTML = PRODUCTS.filter(p => p.category === 'tu-lai-7').map(renderProductCard).join('');
      document.getElementById('grid-xe-dien').innerHTML = PRODUCTS.filter(p => p.category === 'xe-dien').map(renderProductCard).join('');
      document.getElementById('grid-co-tai').innerHTML = PRODUCTS.filter(p => p.category === 'co-tai').map(renderProductCard).join('');
      document.getElementById('grid-tuyen-diem').innerHTML = PRODUCTS.filter(p => p.category === 'tuyen-diem').map(renderProductCard).join('');

      filterTransmission('all');
      renderArticles();
    }

    /* Bộ lọc Số sàn / Số tự động */
    function filterTransmission(type, btnEl) {
      if (btnEl) {
        document.querySelectorAll('.sub-filter-btn').forEach(b => b.classList.remove('active'));
        btnEl.classList.add('active');
      }
      const selfDrivePool = PRODUCTS.filter(p => ['tu-lai-4', 'tu-lai-5', 'tu-lai-7', 'so-san'].includes(p.category));
      let filtered = [];
      if (type === 'MT') {
        filtered = selfDrivePool.filter(p => p.transmission === 'MT');
      } else if (type === 'AT') {
        filtered = selfDrivePool.filter(p => p.transmission === 'AT').slice(0, 4);
      } else {
        filtered = [
          PRODUCTS.find(p => p.id === 'vios-mt'),
          PRODUCTS.find(p => p.id === 'xpander-mt'),
          PRODUCTS.find(p => p.id === 'vios-2021'),
          PRODUCTS.find(p => p.id === 'xpander-2022')
        ].filter(Boolean);
      }
      document.getElementById('grid-transmission').innerHTML = filtered.map(renderProductCard).join('');
    }

    /* Render danh mục bài viết trang chủ */
    function renderArticles() {
      const container = document.getElementById('grid-articles');
      container.innerHTML = ARTICLES.map(art => `
        <article class="bg-white border border-slate-200 rounded-xl overflow-hidden flex flex-col hover:shadow-md transition cursor-pointer" onclick="openArticleModal('${art.id}')">
          <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="${driveImg(art.driveId)}"
              data-fallback="${driveFallback(art.driveId)}"
              alt="${art.title}"
              loading="lazy"
              class="w-full h-full object-cover hover:scale-105 transition duration-300"
              onerror="handleImgError(this, 'TIN TUC')"
            />
          </div>
          <div class="p-3.5 flex flex-col flex-1 justify-between space-y-2">
            <div>
              <div class="text-[11px] text-slate-400 mb-1">${art.date}</div>
              <h3 class="text-xs md:text-sm font-bold text-slate-800 leading-snug m-0 hover:text-[#0b5394]">
                ${art.title}
              </h3>
              <p class="text-[11px] md:text-xs text-slate-600 mt-1.5 leading-relaxed line-clamp-3 m-0">
                ${art.excerpt}
              </p>
            </div>
            <span class="text-xs font-semibold pt-1 inline-block" style="color: var(--brand-primary);">Đọc tiếp &rarr;</span>
          </div>
        </article>
      `).join('');
    }

    /* =========================================================
       BANNER SLIDER TỰ TRƯỢT MỖI 3 GIÂY (3000ms)
       ========================================================= */
    let currentSlide = 0;
    const totalSlides = 2;
    let slideTimer = null;

    function updateSliderUI() {
      const track = document.getElementById('heroSlidesTrack');
      track.style.transform = `translateX(-${currentSlide * 100}%)`;
      for (let i = 0; i < totalSlides; i++) {
        const dot = document.getElementById(`dot-${i}`);
        if (!dot) continue;
        if (i === currentSlide) {
          dot.className = 'w-6 h-2 rounded-full bg-white transition-all';
        } else {
          dot.className = 'w-2.5 h-2 rounded-full bg-white/45 transition-all';
        }
      }
    }

    function nextSlide() {
      currentSlide = (currentSlide + 1) % totalSlides;
      updateSliderUI();
      resetSlideTimer();
    }

    function prevSlide() {
      currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
      updateSliderUI();
      resetSlideTimer();
    }

    function goToSlide(idx) {
      currentSlide = idx;
      updateSliderUI();
      resetSlideTimer();
    }

    function resetSlideTimer() {
      if (slideTimer) clearInterval(slideTimer);
      slideTimer = setInterval(() => {
        currentSlide = (currentSlide + 1) % totalSlides;
        updateSliderUI();
      }, 3000);
    }

    // Hỗ trợ vuốt cảm ứng trên điện thoại cho banner
    (function enableBannerSwipe() {
      const slider = document.getElementById('heroSlider');
      let startX = 0;
      slider.addEventListener('touchstart', (e) => {
        startX = e.touches[0].clientX;
      }, { passive: true });
      slider.addEventListener('touchend', (e) => {
        const diff = startX - e.changedTouches[0].clientX;
        if (Math.abs(diff) > 35) {
          if (diff > 0) nextSlide();
          else prevSlide();
        }
      }, { passive: true });
    })();

    /* =========================================================
       TÌM KIẾM NHANH TRÊN HEADER
       ========================================================= */
    const searchInput = document.getElementById('searchInput');
    const searchDropdown = document.getElementById('searchResultsDropdown');

    function runLiveSearch() {
      const keyword = searchInput.value.trim().toLowerCase();
      if (!keyword) {
        searchDropdown.classList.add('hidden');
        return;
      }
      const matched = PRODUCTS.filter(p =>
        p.name.toLowerCase().includes(keyword) ||
        p.categoryLabel.toLowerCase().includes(keyword) ||
        p.seats.toLowerCase().includes(keyword)
      ).slice(0, 6);

      if (matched.length === 0) {
        searchDropdown.innerHTML = `<div class="p-3 text-xs text-slate-500 text-center">Không tìm thấy dòng xe phù hợp. Gọi 0906.414.484 để được hỗ trợ!</div>`;
      } else {
        searchDropdown.innerHTML = matched.map(p => `
          <div
            onclick="openProductModal('${p.id}'); searchDropdown.classList.add('hidden');"
            class="flex items-center gap-3 p-2.5 hover:bg-slate-50 cursor-pointer border-b border-slate-100 last:border-b-0"
          >
            <img
              src="${driveImg(p.driveId)}"
              data-fallback="${driveFallback(p.driveId)}"
              alt="${p.name}"
              class="w-12 h-9 object-cover rounded shrink-0"
              onerror="handleImgError(this, 'XE')"
            />
            <div class="min-w-0 flex-1">
              <div class="text-xs font-bold text-slate-800 truncate">${p.name}</div>
              <div class="text-[11px] text-red-600 font-semibold">${formatVND(p.price)}${p.unit}</div>
            </div>
          </div>
        `).join('');
      }
      searchDropdown.classList.remove('hidden');
    }

    searchInput.addEventListener('input', runLiveSearch);
    document.addEventListener('click', (e) => {
      if (!document.getElementById('headerSearchForm').contains(e.target)) {
        searchDropdown.classList.add('hidden');
      }
    });

    function handleSearchSubmit(e) {
      e.preventDefault();
      runLiveSearch();
    }

    /* =========================================================
       MODAL CHI TIẾT SẢN PHẨM & BÀI VIẾT
       ========================================================= */
    function openProductModal(id) {
      const p = PRODUCTS.find(x => x.id === id);
      if (!p) return;
      const discount = calcDiscount(p.oldPrice, p.price);
      document.getElementById('modalTitle').textContent = p.name;
      document.getElementById('modalBody').innerHTML = `
        <div class="relative rounded-lg overflow-hidden bg-slate-100 aspect-[4/3]">
          ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
          <img
            src="${driveImg(p.driveId)}"
            data-fallback="${driveFallback(p.driveId)}"
            alt="${p.name}"
            class="w-full h-full object-cover"
            onerror="handleImgError(this, '${p.name.replace(/'/g, '')}')"
          />
        </div>
        <div class="flex flex-wrap items-baseline gap-2">
          ${p.oldPrice ? `<span class="text-sm text-slate-400 line-through">${formatVND(p.oldPrice)}</span>` : ''}
          <span class="text-lg font-extrabold text-red-600">${formatVND(p.price)}<span class="text-xs font-medium text-slate-500">${p.unit}</span></span>
        </div>
        <div class="grid grid-cols-2 gap-2 text-xs bg-slate-50 p-3 rounded-lg border border-slate-200">
          <div><span class="text-slate-500">Danh mục:</span> <strong>${p.categoryLabel}</strong></div>
          <div><span class="text-slate-500">Số chỗ:</span> <strong>${p.seats}</strong></div>
          <div><span class="text-slate-500">Hình thức:</span> <strong>${p.transmission}</strong></div>
          <div><span class="text-slate-500">Hotline:</span> <strong class="text-red-600">0906.414.484</strong></div>
        </div>
        <p class="leading-relaxed text-slate-600 m-0">${p.desc}</p>
        <div class="flex flex-wrap gap-2 pt-2">
          <button
            type="button"
            onclick="addToCart('${p.id}'); closeDetailModal();"
            class="flex-1 py-2.5 px-4 rounded-lg text-white font-bold text-xs md:text-sm"
            style="background-color: var(--brand-primary);"
          >
            Thêm vào giỏ đặt xe
          </button>
          <a
            href="tel:0906414484"
            class="py-2.5 px-4 rounded-lg text-white font-bold text-xs md:text-sm text-center"
            style="background-color: var(--brand-accent);"
          >
            Gọi 0906.414.484
          </a>
        </div>
      `;
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openArticleModal(id) {
      const art = ARTICLES.find(x => x.id === id);
      if (!art) return;
      document.getElementById('modalTitle').textContent = art.title;
      document.getElementById('modalBody').innerHTML = `
        <div class="rounded-lg overflow-hidden aspect-[16/10] bg-slate-100">
          <img
            src="${driveImg(art.driveId)}"
            data-fallback="${driveFallback(art.driveId)}"
            alt="${art.title}"
            class="w-full h-full object-cover"
            onerror="handleImgError(this, 'TIN TUC')"
          />
        </div>
        <div class="text-xs text-slate-400">Ngày đăng: ${art.date} • xedulichdananghoian.com</div>
        <p class="leading-relaxed text-slate-700 m-0">${art.content}</p>
        <div class="pt-2">
          <a
            href="#form-bao-gia"
            onclick="closeDetailModal()"
            class="inline-block py-2 px-4 rounded-lg text-white font-bold text-xs"
            style="background-color: var(--brand-accent);"
          >
            Nhận tư vấn &amp; báo giá ngay
          </a>
        </div>
      `;
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* =========================================================
       GIỎ ĐẶT XE (CART DRAWER)
       ========================================================= */
    let cart = [];

    function addToCart(id) {
      const p = PRODUCTS.find(x => x.id === id);
      if (!p) return;
      const existing = cart.find(c => c.id === id);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...p, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${p.name}" vào giỏ đặt xe!`);
    }

    function updateCartQty(id, delta) {
      const item = cart.find(c => c.id === id);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(c => c.id !== id);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalCount = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalPrice = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
      document.getElementById('cartCountBadge').textContent = totalCount;
      document.getElementById('cartTotalPrice').textContent = formatVND(totalPrice);

      const listEl = document.getElementById('cartItemsList');
      if (cart.length === 0) {
        listEl.innerHTML = `<div class="text-center text-xs text-slate-500 py-10">Giỏ đặt xe đang trống. Hãy chọn mẫu xe bạn cần nhé!</div>`;
        return;
      }

      listEl.innerHTML = cart.map(item => `
        <div class="flex gap-2.5 p-2.5 rounded-lg border border-slate-200 bg-white">
          <img
            src="${driveImg(item.driveId)}"
            data-fallback="${driveFallback(item.driveId)}"
            alt="${item.name}"
            class="w-16 h-12 object-cover rounded shrink-0"
            onerror="handleImgError(this, 'XE')"
          />
          <div class="flex-1 min-w-0">
            <div class="text-xs font-bold text-slate-800 leading-snug">${item.name}</div>
            <div class="text-xs font-semibold text-red-600 mt-0.5">${formatVND(item.price)}${item.unit}</div>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCartDrawer() {
      document.getElementById('cartOverlay').classList.remove('hidden');
      document.getElementById('cartDrawer').classList.remove('translate-x-full');
    }

    function closeCartDrawer() {
      document.getElementById('cartOverlay').classList.add('hidden');
      document.getElementById('cartDrawer').classList.add('translate-x-full');
    }

    function checkoutCart() {
      if (cart.length === 0) {
        showToast('Giỏ xe đang trống, vui lòng chọn xe trước khi gửi yêu cầu.');
        return;
      }
      const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
      document.getElementById('qNote').value = `Đặt các dịch vụ/xe: ${summary}`;
      closeCartDrawer();
      document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã điền sẵn danh sách xe vào Form báo giá, vui lòng nhập SĐT để hoàn tất!');
    }

    /* =========================================================
       MENU MOBILE DRAWER
       ========================================================= */
    document.getElementById('mobileMenuBtn').addEventListener('click', () => {
      document.getElementById('mobileDrawerOverlay').classList.remove('hidden');
      document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
    });

    function closeMobileMenu() {
      document.getElementById('mobileDrawerOverlay').classList.add('hidden');
      document.getElementById('mobileDrawer').classList.add('-translate-x-full');
    }

    function toggleMobileSub(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('hidden');
    }

    /* =========================================================
       FORM YÊU CẦU BÁO GIÁ & THÔNG BÁO TOAST
       ========================================================= */
    function submitQuoteForm(e) {
      e.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();
      if (!name || !phone) {
        showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
        return;
      }
      showToast(`Cảm ơn ${name}! Chúng tôi đã nhận yêu cầu và sẽ gọi lại số ${phone} trong 5 phút.`);
      document.getElementById('quoteForm').reset();
    }

    let toastTimeout = null;
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      box.textContent = msg;
      box.classList.remove('hidden');
      if (toastTimeout) clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        box.classList.add('hidden');
      }, 4200);
    }

    /* Khởi chạy khi tải xong trang */
    window.addEventListener('DOMContentLoaded', () => {
      renderAllSections();
      updateCartUI();
      updateSliderUI();
      resetSlideTimer();
    });
  </script>
</body>
</html>
