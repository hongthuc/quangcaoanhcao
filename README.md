<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>CÔNG TY TNHH MTV QUẢNG CÁO ANH CAO | Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng</title>
  <meta name="description" content="CÔNG TY TNHH MTV QUẢNG CÁO ANH CAO - Chuyên thiết kế, gia công chữ nổi Inox, Mica, hộp đèn, LED ma trận, Neon Sign, mặt dựng Alu tại 70 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng. Hotline: 0935.166.189." />

  <!-- Meta Open Graph & Thumbnail chia sẻ link bằng chính Logo công ty -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="CÔNG TY TNHH MTV QUẢNG CÁO ANH CAO" />
  <meta property="og:url" content="https://quangcaoanhcao.com/" />
  <meta property="og:title" content="CÔNG TY TNHH MTV QUẢNG CÁO ANH CAO - quangcaoanhcao.com" />
  <meta property="og:description" content="Chuyên thiết kế & thi công bảng hiệu quảng cáo, chữ nổi Mica/Inox, hộp đèn, đèn LED, mặt dựng Alu tại Đà Nẵng. Địa chỉ: 70 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng - Hotline: 0935.166.189." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1VWASzk_4H4BNqO8xg82EUjPTpwrTn_e7&sz=w1000" />
  <meta property="og:image:alt" content="Logo Công ty TNHH MTV Quảng Cáo Anh Cao" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="CÔNG TY TNHH MTV QUẢNG CÁO ANH CAO - quangcaoanhcao.com" />
  <meta name="twitter:description" content="Thi công bảng hiệu quảng cáo chuyên nghiệp tại 70 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng. Hotline: 0935.166.189." />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1VWASzk_4H4BNqO8xg82EUjPTpwrTn_e7&sz=w1000" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1VWASzk_4H4BNqO8xg82EUjPTpwrTn_e7&sz=w256" />

  <!-- Google Fonts: Inter chuẩn rõ nét cho Flatsome tiếng Việt -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: 'var(--brand-primary)',
              dark: 'var(--brand-dark)',
              navy: 'var(--brand-navy)',
              accent: 'var(--brand-accent)',
              light: 'var(--brand-light)',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* ==========================================================================
       BẢNG MÀU THƯƠNG HIỆU (Dễ dàng đồng bộ vào Flatsome -> Theme Options -> Style)
       ========================================================================== */
    :root {
      --brand-primary: #C81E1E;   /* Đỏ thương hiệu nổi bật theo nhận diện Quảng Cáo Anh Cao */
      --brand-dark: #991B1B;      /* Đỏ đậm khi hover */
      --brand-navy: #0F2342;      /* Xanh navy đậm sang trọng cho menu & nền banner */
      --brand-accent: #F59E0B;    /* Vàng ánh kim tạo điểm nhấn chữ nổi */
      --brand-light: #FEF2F2;     /* Nền nhấn dịu nhẹ */
      --text-main: #1F2937;
      --text-muted: #6B7280;
    }

    /* Đảm bảo box-sizing & chống tràn ngang tuyệt đối trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
    }

    body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      color: var(--text-main);
      background-color: #F8FAFC;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính đúng 98% màn hình, căn giữa hoàn hảo */
    .site-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .site-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* ==========================================================================
       BANNER TỰ TRƯỢT: Tỷ lệ 300x250 trên điện thoại và 1920x1000 trên máy tính
       ========================================================================== */
    .hero-slider-frame {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250; /* Chuẩn tỷ lệ 300x250 px trên điện thoại */
      overflow: hidden;
      border-radius: 10px;
      background-color: #0B192C;
    }

    @media (min-width: 768px) {
      .hero-slider-frame {
        aspect-ratio: 1920 / 1000; /* Chuẩn tỷ lệ 1920x1000 px trên máy tính */
        border-radius: 12px;
      }
    }

    .hero-slides-track {
      display: flex;
      width: 200%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    .hero-slide {
      width: 50%;
      height: 100%;
      position: relative;
      flex-shrink: 0;
      overflow: hidden;
      display: flex;
      align-items: center;
    }

    /* Nền tối chuyên nghiệp đảm bảo độ tương phản cao, chữ cực dễ đọc */
    .hero-slide-bg-1 {
      background: linear-gradient(125deg, #091529 0%, #132A4E 55%, #3B0D14 100%);
    }

    .hero-slide-bg-2 {
      background: linear-gradient(125deg, #1E0A10 0%, #3E1019 52%, #0D203C 100%);
    }

    /* ==========================================================================
       PHONG CÁCH FLATSOME: Tiêu đề mục, thẻ sản phẩm, huy hiệu % giảm giá
       ========================================================================== */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #E5E7EB;
      padding-bottom: 8px;
      margin-bottom: 18px;
      gap: 10px;
    }

    .flatsome-section-title h2 {
      position: relative;
      font-size: 14px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--brand-navy);
      margin: 0;
      padding-bottom: 8px;
      margin-bottom: -10px;
      border-bottom: 2px solid var(--brand-primary);
      letter-spacing: 0.01em;
    }

    @media (min-width: 640px) {
      .flatsome-section-title h2 {
        font-size: 16px;
      }
    }

    /* Thẻ sản phẩm Flatsome chuẩn gọn, không tràn chữ */
    .flatsome-product-card {
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-radius: 8px;
      overflow: hidden;
      transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
      display: flex;
      flex-direction: column;
      height: 100%;
    }

    .flatsome-product-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(15, 35, 66, 0.08);
      border-color: #D1D5DB;
    }

    /* % giảm giá góc trái trên chuẩn Flatsome */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      background-color: var(--brand-primary);
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      line-height: 1;
      padding: 6px 7px;
      border-radius: 6px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
    }

    /* Tên sản phẩm chữ nhỏ chuẩn theme Flatsome, hiển thị đủ chữ không bị cắt mất */
    .flatsome-product-title {
      font-size: 12.5px;
      line-height: 1.4;
      font-weight: 500;
      color: #1F2937;
      margin: 0;
      word-break: break-word;
      overflow-wrap: anywhere;
    }

    @media (min-width: 640px) {
      .flatsome-product-title {
        font-size: 13.5px;
      }
    }

    /* Dropdown menu danh mục desktop mượt mà */
    .nav-item-dropdown {
      position: relative;
    }

    .nav-dropdown-panel {
      display: none;
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 265px;
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-top: 2px solid var(--brand-primary);
      border-radius: 0 0 8px 8px;
      box-shadow: 0 12px 28px rgba(15, 35, 66, 0.14);
      z-index: 60;
      padding: 6px 0;
    }

    .nav-item-dropdown:hover .nav-dropdown-panel,
    .nav-item-dropdown:focus-within .nav-dropdown-panel {
      display: block;
    }

    /* Ẩn thanh cuộn nhưng vẫn cuộn ngang mượt cho thanh danh mục phụ trên điện thoại */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes pulseRing {
      0% { box-shadow: 0 0 0 0 rgba(200, 30, 30, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(200, 30, 30, 0); }
      100% { box-shadow: 0 0 0 0 rgba(200, 30, 30, 0); }
    }
    .hotline-pulse {
      animation: pulseRing 2s infinite;
    }

    /* Đảm bảo footer trên mobile không bị che bởi thanh liên hệ cố định bên dưới */
    @media (max-width: 767px) {
      body {
        padding-bottom: 62px;
      }
    }
  </style>
</head>

<body class="bg-slate-50 text-slate-800">

  <!-- ========================================================================
       HEADER CHUẨN FLATSOME:
       - Hàng trên: Logo gọn nhỏ, Ô tìm kiếm, Giỏ hàng (KHÔNG có nút Gọi ngay)
       - Hàng dưới: Danh mục chính 1 hàng liền mạch, chữ nhỏ gọn, không xuống dòng
       ======================================================================== -->
  <header class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200 w-full">
    <!-- HÀNG 1: Logo + Tìm kiếm + Giỏ hàng -->
    <div class="site-container py-2 sm:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại + Logo nhỏ gọn -->
        <div class="flex items-center gap-2 shrink-0">
          <button
            id="mobileMenuToggle"
            type="button"
            aria-label="Mở danh mục"
            class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-100 active:scale-95 transition"
          >
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <a href="#trang-chu" class="flex items-center gap-2 group shrink-0" title="CÔNG TY TNHH MTV QUẢNG CÁO ANH CAO">
            <img
              id="siteLogoImg"
              src="https://drive.google.com/thumbnail?id=1VWASzk_4H4BNqO8xg82EUjPTpwrTn_e7&sz=w400"
              data-fallback="https://lh3.googleusercontent.com/d/1VWASzk_4H4BNqO8xg82EUjPTpwrTn_e7"
              alt="Logo Công ty TNHH MTV Quảng Cáo Anh Cao"
              class="h-9 sm:h-11 w-auto max-w-[115px] sm:max-w-[145px] object-contain rounded"
              onerror="handleDriveImageError(this, 'QUANG CAO ANH CAO', '0F2342', 'FFFFFF')"
            />
            <div class="hidden xl:flex flex-col leading-tight">
              <span class="text-[12px] font-extrabold tracking-tight text-slate-900">QUẢNG CÁO ANH CAO</span>
              <span class="text-[10px] font-medium text-slate-500">quangcaoanhcao.com</span>
            </div>
          </a>
        </div>

        <!-- Ô tìm kiếm ở giữa -->
        <div class="flex-1 max-w-2xl relative">
          <form id="headerSearchForm" class="flex items-center w-full" onsubmit="handleSearchSubmit(event)">
            <input
              id="searchInput"
              type="text"
              autocomplete="off"
              placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
              class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm bg-slate-100 border border-slate-200 rounded-lg focus:outline-none focus:bg-white focus:border-red-600 transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 flex items-center justify-center rounded-md bg-[#C81E1E] text-white hover:bg-[#991B1B] transition"
            >
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </form>
          <!-- Gợi ý kết quả tìm kiếm nhanh -->
          <div
            id="searchDropdown"
            class="hidden absolute left-0 right-0 top-full mt-1 bg-white border border-slate-200 rounded-lg shadow-xl max-h-80 overflow-y-auto z-50"
          ></div>
        </div>

        <!-- Nút Giỏ hàng bên phải -->
        <div class="flex items-center shrink-0">
          <button
            id="cartToggleBtn"
            type="button"
            onclick="openCartDrawer()"
            class="relative inline-flex items-center gap-2 h-9 sm:h-10 px-2.5 sm:px-3.5 rounded-lg border border-slate-200 bg-white hover:border-red-600 hover:text-red-700 text-slate-800 transition"
            aria-label="Xem giỏ hàng"
          >
            <i class="fa-solid fa-cart-shopping text-sm sm:text-base text-[#C81E1E]"></i>
            <span class="hidden sm:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
            <span
              id="cartBadgeCount"
              class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold text-white bg-[#C81E1E] rounded-full"
            >0</span>
          </button>
        </div>
      </div>
    </div>

    <!-- HÀNG 2: Thanh Danh Mục Chính (Desktop: 1 hàng gọn đẹp, tuyệt đối không xuống dòng tên danh mục) -->
    <nav class="hidden lg:block bg-[#0F2342] text-white w-full border-t border-slate-800/40" aria-label="Danh mục chính">
      <div class="site-container">
        <ul class="flex items-center justify-between gap-1 m-0 p-0 list-none">
          <li class="shrink-0">
            <a href="#trang-chu" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-[#C81E1E] transition rounded-t">
              TRANG CHỦ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-[#C81E1E] transition">
              GIỚI THIỆU
            </a>
          </li>

          <!-- Dropdown: DỊCH VỤ / LOẠI BẢNG HIỆU -->
          <li class="nav-item-dropdown shrink-0">
            <a href="#dich-vu" class="inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-[#C81E1E] transition">
              <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-panel list-none m-0 text-slate-800">
              <li><a href="#cat-chu-noi" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C81E1E] transition whitespace-nowrap">Bảng hiệu chữ nổi</a></li>
              <li><a href="#cat-hop-den" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C81E1E] transition whitespace-nowrap">Bảng hiệu hộp đèn</a></li>
              <li><a href="#cat-den-led" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C81E1E] transition whitespace-nowrap">Bảng hiệu đèn LED &amp; Điện tử</a></li>
              <li><a href="#cat-mat-dung" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C81E1E] transition whitespace-nowrap">Mặt dựng &amp; Trang trí nội ngoại thất</a></li>
              <li><a href="#cat-nganh-nghe" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C81E1E] transition whitespace-nowrap">Dịch vụ theo ngành nghề</a></li>
            </ul>
          </li>

          <!-- Dropdown: DỰ ÁN ĐÃ LÀM -->
          <li class="nav-item-dropdown shrink-0">
            <a href="#du-an" class="inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-[#C81E1E] transition">
              <span>DỰ ÁN ĐÃ LÀM</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="nav-dropdown-panel list-none m-0 text-slate-800">
              <li><a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C81E1E] transition whitespace-nowrap">Bảng hiệu mặt tiền / Mặt dựng Alu</a></li>
              <li><a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C81E1E] transition whitespace-nowrap">Hộp đèn / LED vẫy</a></li>
              <li><a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C81E1E] transition whitespace-nowrap">Backdrop lễ tân / Văn phòng</a></li>
              <li><a href="#du-an" class="block px-4 py-2 text-xs font-medium hover:bg-red-50 hover:text-[#C81E1E] transition whitespace-nowrap">Chữ nổi nghệ thuật / Neon Sign</a></li>
            </ul>
          </li>

          <li class="shrink-0">
            <a href="#bang-gia" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-[#C81E1E] transition">
              BẢNG GIÁ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-[#C81E1E] transition">
              TIN TỨC
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="inline-flex items-center px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-[#C81E1E] transition">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- HÀNG 2 TRÊN ĐIỆN THOẠI: Thanh danh mục trượt ngang gọn đẹp, không xuống dòng -->
    <div class="lg:hidden bg-[#0F2342] text-white w-full border-t border-slate-800/40">
      <div class="flex items-center gap-1 overflow-x-auto no-scrollbar px-2 py-1.5">
        <a href="#trang-chu" class="shrink-0 whitespace-nowrap px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-[#C81E1E]">Trang chủ</a>
        <a href="#gioi-thieu" class="shrink-0 whitespace-nowrap px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-[#C81E1E]">Giới thiệu</a>
        <a href="#cat-chu-noi" class="shrink-0 whitespace-nowrap px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-[#C81E1E]">Chữ nổi</a>
        <a href="#cat-hop-den" class="shrink-0 whitespace-nowrap px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-[#C81E1E]">Hộp đèn</a>
        <a href="#cat-den-led" class="shrink-0 whitespace-nowrap px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-[#C81E1E]">Đèn LED</a>
        <a href="#cat-mat-dung" class="shrink-0 whitespace-nowrap px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-[#C81E1E]">Mặt dựng Alu</a>
        <a href="#cat-nganh-nghe" class="shrink-0 whitespace-nowrap px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-[#C81E1E]">Theo ngành nghề</a>
        <a href="#du-an" class="shrink-0 whitespace-nowrap px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-[#C81E1E]">Dự án</a>
        <a href="#bang-gia" class="shrink-0 whitespace-nowrap px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-[#C81E1E]">Bảng giá</a>
        <a href="#tin-tuc" class="shrink-0 whitespace-nowrap px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-[#C81E1E]">Tin tức</a>
        <a href="#lien-he" class="shrink-0 whitespace-nowrap px-2.5 py-1 text-[11px] font-semibold uppercase rounded hover:bg-[#C81E1E]">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ========================================================================
       MOBILE DRAWER MENU (Menu trượt đầy đủ danh mục con cho điện thoại)
       ======================================================================== -->
  <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="closeMobileMenu()"></div>
  <aside
    id="mobileDrawer"
    class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[310px] bg-white z-50 transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col"
  >
    <div class="flex items-center justify-between px-4 py-3 bg-[#0F2342] text-white">
      <span class="text-xs font-bold uppercase tracking-wide">Danh mục trang web</span>
      <button type="button" onclick="closeMobileMenu()" class="w-8 h-8 flex items-center justify-center rounded-md hover:bg-white/10" aria-label="Đóng menu">
        <i class="fa-solid fa-xmark text-base"></i>
      </button>
    </div>
    <div class="overflow-y-auto flex-1 py-2 text-slate-800 text-xs">
      <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-4 py-2.5 font-semibold uppercase border-b border-slate-100 hover:bg-red-50 hover:text-[#C81E1E]">Trang chủ</a>
      <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-4 py-2.5 font-semibold uppercase border-b border-slate-100 hover:bg-red-50 hover:text-[#C81E1E]">Giới thiệu</a>

      <div class="border-b border-slate-100">
        <a href="#dich-vu" onclick="closeMobileMenu()" class="block px-4 py-2.5 font-semibold uppercase text-[#C81E1E] bg-slate-50">Dịch vụ / Loại bảng hiệu</a>
        <div class="pl-5 pr-3 py-1 space-y-0.5">
          <a href="#cat-chu-noi" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-[#C81E1E]">• Bảng hiệu chữ nổi</a>
          <a href="#cat-hop-den" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-[#C81E1E]">• Bảng hiệu hộp đèn</a>
          <a href="#cat-den-led" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-[#C81E1E]">• Bảng hiệu đèn LED &amp; Điện tử</a>
          <a href="#cat-mat-dung" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-[#C81E1E]">• Mặt dựng &amp; Trang trí nội ngoại thất</a>
          <a href="#cat-nganh-nghe" onclick="closeMobileMenu()" class="block py-2 text-slate-700 hover:text-[#C81E1E]">• Dịch vụ theo ngành nghề</a>
        </div>
      </div>

      <a href="#du-an" onclick="closeMobileMenu()" class="block px-4 py-2.5 font-semibold uppercase border-b border-slate-100 hover:bg-red-50 hover:text-[#C81E1E]">Dự án đã làm</a>
      <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-4 py-2.5 font-semibold uppercase border-b border-slate-100 hover:bg-red-50 hover:text-[#C81E1E]">Bảng giá</a>
      <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-4 py-2.5 font-semibold uppercase border-b border-slate-100 hover:bg-red-50 hover:text-[#C81E1E]">Tin tức</a>
      <a href="#lien-he" onclick="closeMobileMenu()" class="block px-4 py-2.5 font-semibold uppercase border-b border-slate-100 hover:bg-red-50 hover:text-[#C81E1E]">Liên hệ</a>
    </div>
    <div class="p-3 bg-slate-50 border-t border-slate-200 text-[11px] text-slate-600 space-y-1">
      <div class="font-bold text-slate-800">CÔNG TY TNHH MTV QUẢNG CÁO ANH CAO</div>
      <div><i class="fa-solid fa-location-dot text-[#C81E1E] mr-1"></i>70 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</div>
      <div><i class="fa-solid fa-phone text-[#C81E1E] mr-1"></i>Hotline: 0935.166.189</div>
    </div>
  </aside>

  <!-- ========================================================================
       MAIN CONTENT - Bố cục 98% màn hình máy tính, gọn gàng chuẩn UX Builder
       ======================================================================== -->
  <main id="trang-chu" class="site-container py-3 sm:py-4 space-y-8 sm:space-y-10">

    <!-- ======================================================================
         SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY / SLIDE)
         - Máy tính: tỷ lệ chuẩn 1920 x 1000 px
         - Điện thoại: tỷ lệ chuẩn 300 x 250 px
         - Nền màu đậm, chữ sáng nổi bật, khoảng cách an toàn xa viền, đủ chữ 100%
         ====================================================================== -->
    <section aria-label="Banner quảng cáo chính">
      <div class="hero-slider-frame shadow-lg" id="heroSlider">
        <div class="hero-slides-track" id="heroSlidesTrack">

          <!-- SLIDE 1 -->
          <div class="hero-slide hero-slide-bg-1">
            <!-- Hiệu ứng ánh sáng trang trí nền đậm -->
            <div class="pointer-events-none absolute -top-24 -right-24 w-72 h-72 sm:w-[460px] sm:h-[460px] rounded-full bg-red-600/20 blur-3xl"></div>
            <div class="pointer-events-none absolute -bottom-24 -left-24 w-64 h-64 sm:w-[400px] sm:h-[400px] rounded-full bg-amber-500/15 blur-3xl"></div>

            <!-- Vùng an toàn chữ & hình cách xa viền banner ở cả mobile 300x250 lẫn desktop 1920x1000 -->
            <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-5 sm:px-14 sm:py-10 lg:px-24 lg:py-14 gap-4 lg:gap-10">
              <div class="w-full md:w-[58%] flex flex-col justify-center space-y-2 sm:space-y-4 lg:space-y-6">
                <p class="text-[10px] sm:text-xs lg:text-base font-bold uppercase tracking-widest text-amber-400 m-0">
                  CÔNG TY TNHH MTV QUẢNG CÁO ANH CAO
                </p>
                <h1 class="text-base sm:text-2xl md:text-3xl lg:text-5xl xl:text-[54px] font-extrabold text-white leading-tight m-0 drop-shadow">
                  THIẾT KẾ &amp; THI CÔNG<br />
                  <span class="text-amber-400">BẢNG HIỆU QUẢNG CÁO</span>
                </h1>
                <p class="text-[11px] sm:text-sm lg:text-lg text-slate-200 leading-relaxed m-0 max-w-2xl">
                  Chuyên chữ nổi Mica, Inox 304, hộp đèn, LED ma trận và ốp mặt dựng Alu tại Đà Nẵng. Gia công trực tiếp tại xưởng – Giá gốc tận nơi.
                </p>
                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-[#C81E1E] hover:bg-[#991B1B] text-white text-[11px] sm:text-sm lg:text-base font-bold shadow-md transition">
                    <i class="fa-solid fa-file-signature"></i>
                    <span>Nhận báo giá ngay</span>
                  </a>
                  <a href="#dich-vu" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg border border-white/60 bg-white/10 hover:bg-white/20 text-white text-[11px] sm:text-sm lg:text-base font-semibold transition">
                    <span>Xem mẫu bảng hiệu</span>
                  </a>
                </div>
              </div>

              <!-- Khung ảnh thực tế sản phẩm nằm trọn trong banner trên Tablet/Desktop -->
              <div class="hidden md:flex w-[38%] h-full items-center justify-end">
                <div class="w-full max-w-[460px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-amber-400/50 shadow-2xl bg-slate-900/60">
                  <img
                    src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w1000"
                    data-fallback="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
                    alt="Chữ nổi mica vàng, viền inox vàng gương Quảng Cáo Anh Cao"
                    class="w-full h-full object-cover"
                    onerror="handleDriveImageError(this, 'CHU NOI MICA INOX', '1E293B', 'F59E0B')"
                  />
                </div>
              </div>
            </div>
          </div>

          <!-- SLIDE 2 -->
          <div class="hero-slide hero-slide-bg-2">
            <div class="pointer-events-none absolute -top-20 -left-20 w-72 h-72 sm:w-[440px] sm:h-[440px] rounded-full bg-amber-500/20 blur-3xl"></div>
            <div class="pointer-events-none absolute -bottom-24 -right-24 w-72 h-72 sm:w-[440px] sm:h-[440px] rounded-full bg-blue-600/20 blur-3xl"></div>

            <div class="relative z-10 w-full h-full flex items-center justify-between px-7 py-5 sm:px-14 sm:py-10 lg:px-24 lg:py-14 gap-4 lg:gap-10">
              <div class="w-full md:w-[58%] flex flex-col justify-center space-y-2 sm:space-y-4 lg:space-y-6">
                <p class="text-[10px] sm:text-xs lg:text-base font-bold uppercase tracking-widest text-amber-400 m-0">
                  XƯỞNG GIA CÔNG TRỰC TIẾP • 70 HOÀNG VĂN THÁI
                </p>
                <h2 class="text-base sm:text-2xl md:text-3xl lg:text-5xl xl:text-[54px] font-extrabold text-white leading-tight m-0 drop-shadow">
                  GIA CÔNG CHỮ NỔI INOX<br />
                  <span class="text-amber-400">HỘP ĐÈN &amp; LED NEON SIGN</span>
                </h2>
                <p class="text-[11px] sm:text-sm lg:text-lg text-slate-200 leading-relaxed m-0 max-w-2xl">
                  Khảo sát tận nơi tại Đà Nẵng – Thiết kế sắc nét – Thi công đúng tiến độ, bảo hành dài hạn. Liên hệ Hotline: 0935.166.189.
                </p>
                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#du-an" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg bg-amber-500 hover:bg-amber-600 text-slate-950 text-[11px] sm:text-sm lg:text-base font-bold shadow-md transition">
                    <i class="fa-solid fa-images"></i>
                    <span>Dự án đã thi công</span>
                  </a>
                  <a href="#bang-gia" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-6 sm:py-3 rounded-lg border border-white/60 bg-white/10 hover:bg-white/20 text-white text-[11px] sm:text-sm lg:text-base font-semibold transition">
                    <span>Xem bảng giá</span>
                  </a>
                </div>
              </div>

              <!-- Khung ảnh thực tế dự án nằm trọn trong banner trên Tablet/Desktop -->
              <div class="hidden md:flex w-[38%] h-full items-center justify-end">
                <div class="w-full max-w-[460px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/30 shadow-2xl bg-slate-900/60">
                  <img
                    src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w1000"
                    data-fallback="https://lh3.googleusercontent.com/d/1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy"
                    alt="Chữ nổi inox vàng đồng 304 Quảng Cáo Anh Cao"
                    class="w-full h-full object-cover"
                    onerror="handleDriveImageError(this, 'CHU NOI INOX 304', '3E1019', 'F59E0B')"
                  />
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút điều khiển trái / phải gọn sát mép không đè chữ -->
        <button
          type="button"
          onclick="moveHeroSlide(-1)"
          aria-label="Banner trước"
          class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-[#C81E1E] text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
        </button>
        <button
          type="button"
          onclick="moveHeroSlide(1)"
          aria-label="Banner tiếp theo"
          class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-[#C81E1E] text-white flex items-center justify-center transition"
        >
          <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
        </button>

        <!-- Chấm chỉ báo Slide -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToHeroSlide(0)" id="heroDot0" aria-label="Slide 1" class="w-6 h-2 rounded-full bg-amber-400 transition-all"></button>
          <button type="button" onclick="goToHeroSlide(1)" id="heroDot1" aria-label="Slide 2" class="w-2.5 h-2 rounded-full bg-white/50 hover:bg-white transition-all"></button>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         SECTION 2: GIỚI THIỆU NGẮN GỌN CHUẨN UX BUILDER (2 CỘT)
         ====================================================================== -->
    <section id="gioi-thieu" class="bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
      <div class="flatsome-section-title">
        <h2>Giới thiệu Công ty TNHH MTV Quảng Cáo Anh Cao</h2>
      </div>
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center">
        <div class="lg:col-span-7 space-y-3 text-xs sm:text-sm text-slate-700 leading-relaxed">
          <p class="m-0">
            <strong class="text-slate-900">CÔNG TY TNHH MTV QUẢNG CÁO ANH CAO</strong> (MST: 0402281382) là đơn vị chuyên thiết kế, gia công và thi công trọn gói bảng hiệu quảng cáo uy tín tại <strong class="text-slate-900">70 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</strong>.
          </p>
          <p class="m-0">
            Với xưởng gia công trực tiếp được đầu tư hệ thống máy cắt CNC, Laser Fiber, uốn chân chữ tự động cùng đội ngũ thợ tay nghề cao, chúng tôi cam kết mang đến những sản phẩm bảng hiệu sắc nét, bền đẹp theo thời gian và chi phí tối ưu nhất cho cửa hàng, spa, quán cafe, showroom và doanh nghiệp.
          </p>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
            <div class="p-2.5 rounded-lg bg-slate-50 border border-slate-200 text-center">
              <div class="text-base sm:text-lg font-extrabold text-[#C81E1E]">100%</div>
              <div class="text-[11px] text-slate-600 font-medium">Gia công tại xưởng</div>
            </div>
            <div class="p-2.5 rounded-lg bg-slate-50 border border-slate-200 text-center">
              <div class="text-base sm:text-lg font-extrabold text-[#C81E1E]">24h</div>
              <div class="text-[11px] text-slate-600 font-medium">Khảo sát &amp; báo giá</div>
            </div>
            <div class="p-2.5 rounded-lg bg-slate-50 border border-slate-200 text-center">
              <div class="text-base sm:text-lg font-extrabold text-[#C81E1E]">12-24T</div>
              <div class="text-[11px] text-slate-600 font-medium">Bảo hành thi công</div>
            </div>
            <div class="p-2.5 rounded-lg bg-slate-50 border border-slate-200 text-center">
              <div class="text-base sm:text-lg font-extrabold text-[#C81E1E]">Đà Nẵng</div>
              <div class="text-[11px] text-slate-600 font-medium">Lắp đặt tận nơi</div>
            </div>
          </div>
        </div>
        <div class="lg:col-span-5">
          <div class="grid grid-cols-2 gap-2.5">
            <div class="aspect-[4/3] rounded-lg overflow-hidden border border-slate-200">
              <img
                src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w800"
                data-fallback="https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
                alt="Thi công tấm Alu Quảng Cáo Anh Cao"
                class="w-full h-full object-cover"
                onerror="handleDriveImageError(this, 'THI CONG ALU', '0F2342', 'FFFFFF')"
              />
            </div>
            <div class="aspect-[4/3] rounded-lg overflow-hidden border border-slate-200">
              <img
                src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w800"
                data-fallback="https://lh3.googleusercontent.com/d/1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6"
                alt="Backdrop quầy lễ tân văn phòng"
                class="w-full h-full object-cover"
                onerror="handleDriveImageError(this, 'BACKDROP LE TAN', '991B1B', 'FFFFFF')"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         SECTION 3: DỊCH VỤ / LOẠI BẢNG HIỆU (RENDER TỰ ĐỘNG THEO 5 NHÓM DANH MỤC)
         - Điện thoại: chia đúng 2 cột (grid-cols-2)
         - Máy tính: chia 4 cột gọn đẹp (md:grid-cols-4)
         - Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị đầy đủ không cắt chữ
         - Giá gốc gạch ngang + giá giảm + % giảm giá góc trái bên trên chuẩn Flatsome
         ====================================================================== -->
    <div id="dich-vu" class="space-y-8 sm:space-y-10">
      <!-- Nội dung 5 danh mục sản phẩm sẽ được JavaScript render chuẩn dữ liệu thật -->
      <div id="serviceCategoriesContainer" class="space-y-8 sm:space-y-10"></div>
    </div>

    <!-- ======================================================================
         SECTION 4: DỰ ÁN ĐÃ LÀM (4 CÔNG TRÌNH TIÊU BIỂU)
         ====================================================================== -->
    <section id="du-an" class="scroll-mt-28">
      <div class="flatsome-section-title">
        <h2>Dự án đã làm</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold text-[#C81E1E] hover:underline whitespace-nowrap">Tư vấn thi công &rsaquo;</a>
      </div>
      <div id="projectsGrid" class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-4"></div>
    </section>

    <!-- ======================================================================
         SECTION 5: BẢNG GIÁ THAM KHẢO (Đơn giản, rõ ràng để dựng trên UX Builder)
         ====================================================================== -->
    <section id="bang-gia" class="scroll-mt-28 bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
      <div class="flatsome-section-title">
        <h2>Bảng giá thi công bảng hiệu tham khảo</h2>
        <span class="text-[11px] sm:text-xs text-slate-500">Đơn vị tính: VNĐ</span>
      </div>
      <div class="overflow-x-auto">
        <table class="w-full text-left border-collapse text-xs sm:text-sm min-w-[540px]">
          <thead>
            <tr class="bg-[#0F2342] text-white">
              <th class="py-2.5 px-3 font-semibold rounded-tl-lg">Hạng mục thi công</th>
              <th class="py-2.5 px-3 font-semibold">Quy cách phổ biến</th>
              <th class="py-2.5 px-3 font-semibold text-right">Đơn giá tham khảo</th>
              <th class="py-2.5 px-3 font-semibold text-center rounded-tr-lg">Yêu cầu</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-200">
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-slate-800">Chữ nổi Mica / Viền Inox</td>
              <td class="py-2.5 px-3 text-slate-600">Mica Đài Loan 2-5mm, hông nổi, đèn LED hắt sáng</td>
              <td class="py-2.5 px-3 text-right font-bold text-[#C81E1E]">850.000 - 1.650.000đ / m²</td>
              <td class="py-2.5 px-3 text-center">
                <button type="button" onclick="selectQuoteService('Bảng hiệu chữ nổi Mica / Inox')" class="px-2.5 py-1 text-[11px] font-semibold rounded bg-red-50 text-[#C81E1E] hover:bg-[#C81E1E] hover:text-white transition">Báo giá</button>
              </td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-slate-800">Chữ nổi Inox 304 vàng gương / trắng xước</td>
              <td class="py-2.5 px-3 text-slate-600">Inox 304 chống gỉ ngoài trời, uốn chân nổi sắc nét</td>
              <td class="py-2.5 px-3 text-right font-bold text-[#C81E1E]">2.600.000 - 3.800.000đ / m²</td>
              <td class="py-2.5 px-3 text-center">
                <button type="button" onclick="selectQuoteService('Chữ nổi Inox 304')" class="px-2.5 py-1 text-[11px] font-semibold rounded bg-red-50 text-[#C81E1E] hover:bg-[#C81E1E] hover:text-white transition">Báo giá</button>
              </td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-slate-800">Ốp mặt dựng Alu (Aluminium)</td>
              <td class="py-2.5 px-3 text-slate-600">Khung sắt hộp mạ kẽm, tấm Alu Alcorest / Trieuchen 3mm</td>
              <td class="py-2.5 px-3 text-right font-bold text-[#C81E1E]">520.000 - 780.000đ / m²</td>
              <td class="py-2.5 px-3 text-center">
                <button type="button" onclick="selectQuoteService('Ốp mặt dựng Alu')" class="px-2.5 py-1 text-[11px] font-semibold rounded bg-red-50 text-[#C81E1E] hover:bg-[#C81E1E] hover:text-white transition">Báo giá</button>
              </td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-slate-800">Hộp đèn Hiflex / Mica hút nổi / LED vẫy</td>
              <td class="py-2.5 px-3 text-slate-600">Khung nhôm định hình, đèn LED siêu sáng tiết kiệm điện</td>
              <td class="py-2.5 px-3 text-right font-bold text-[#C81E1E]">480.000 - 1.450.000đ / bộ</td>
              <td class="py-2.5 px-3 text-center">
                <button type="button" onclick="selectQuoteService('Bảng hiệu hộp đèn')" class="px-2.5 py-1 text-[11px] font-semibold rounded bg-red-50 text-[#C81E1E] hover:bg-[#C81E1E] hover:text-white transition">Báo giá</button>
              </td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-2.5 px-3 font-semibold text-slate-800">Biển LED ma trận / Neon Sign / Màn hình LED</td>
              <td class="py-2.5 px-3 text-slate-600">Module P5/P10 ngoài trời, LED Neon Silicon 12V an toàn</td>
              <td class="py-2.5 px-3 text-right font-bold text-[#C81E1E]">Từ 1.200.000đ / m²</td>
              <td class="py-2.5 px-3 text-center">
                <button type="button" onclick="selectQuoteService('Bảng hiệu đèn LED & Điện tử')" class="px-2.5 py-1 text-[11px] font-semibold rounded bg-red-50 text-[#C81E1E] hover:bg-[#C81E1E] hover:text-white transition">Báo giá</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
      <p class="text-[11px] sm:text-xs text-slate-500 mt-3 mb-0">
        * Lưu ý: Đơn giá thực tế phụ thuộc vào kích thước, chất liệu và vị trí lắp đặt. Gọi ngay <strong>0935.166.189</strong> hoặc điền form bên dưới để nhận báo giá chi tiết miễn phí.
      </p>
    </section>

    <!-- ======================================================================
         SECTION 6: DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ (CHUẨN FLATSOME BLOG)
         ====================================================================== -->
    <section id="tin-tuc" class="scroll-mt-28">
      <div class="flatsome-section-title">
        <h2>Tin tức &amp; Kiến thức bảng hiệu</h2>
        <span class="text-xs text-slate-500 whitespace-nowrap">Cập nhật mới nhất</span>
      </div>
      <div id="blogGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4"></div>
    </section>

    <!-- ======================================================================
         SECTION 7: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ + FANPAGE FACEBOOK TRỰC TIẾP
         ====================================================================== -->
    <section id="form-bao-gia" class="scroll-mt-28 grid grid-cols-1 lg:grid-cols-12 gap-5">
      <!-- Form yêu cầu & báo giá (7 cột) -->
      <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
        <div class="flatsome-section-title">
          <h2>Form yêu cầu tư vấn &amp; báo giá nhanh</h2>
        </div>
        <form id="quoteRequestForm" onsubmit="handleQuoteSubmit(event)" class="space-y-3.5">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label for="quoteName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên <span class="text-red-600">*</span></label>
              <input id="quoteName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#C81E1E]" />
            </div>
            <div>
              <label for="quotePhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo <span class="text-red-600">*</span></label>
              <input id="quotePhone" type="tel" required placeholder="Ví dụ: 0935.166.189" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#C81E1E]" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label for="quoteService" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu cần làm</label>
              <select id="quoteService" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-[#C81E1E]">
                <option value="Bảng hiệu chữ nổi Mica / Inox">Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)</option>
                <option value="Bảng hiệu hộp đèn">Bảng hiệu hộp đèn (Hiflex, Hút nổi, LED vẫy)</option>
                <option value="Bảng hiệu đèn LED & Điện tử">Bảng hiệu đèn LED (Ma trận, Neon Sign, Màn hình LED)</option>
                <option value="Ốp mặt dựng Alu / CNC / Tranh 3D">Mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                <option value="Bảng hiệu trọn gói theo ngành nghề">Bảng hiệu Spa / Cafe / Shop / Công ty</option>
                <option value="Chữ nổi Inox 304">Chữ nổi Inox 304</option>
                <option value="Ốp mặt dựng Alu">Ốp mặt dựng Alu</option>
              </select>
            </div>
            <div>
              <label for="quoteSize" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến / Địa chỉ lắp đặt</label>
              <input id="quoteSize" type="text" placeholder="Ví dụ: Ngang 4m x Cao 1.2m - Hòa Khánh" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#C81E1E]" />
            </div>
          </div>

          <div>
            <label for="quoteNote" class="block text-xs font-semibold text-slate-700 mb-1">Nội dung yêu cầu chi tiết</label>
            <textarea id="quoteNote" rows="3" placeholder="Mô tả ý tưởng bảng hiệu, màu sắc, có đèn hay không đèn..." class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#C81E1E]"></textarea>
          </div>

          <div id="quoteFeedback" class="hidden rounded-lg p-3 text-xs sm:text-sm font-medium"></div>

          <button type="submit" class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-[#C81E1E] hover:bg-[#991B1B] text-white text-xs sm:text-sm font-bold shadow transition inline-flex items-center justify-center gap-2">
            <i class="fa-solid fa-paper-plane"></i>
            <span>Gửi yêu cầu báo giá ngay</span>
          </button>
        </form>
      </div>

      <!-- Fanpage Facebook hiển thị ngay ngoài trang chủ (5 cột) -->
      <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm flex flex-col">
        <div class="flatsome-section-title">
          <h2>Fanpage Quảng Cáo Anh Cao</h2>
          <a
            href="https://www.facebook.com/profile.php?id=100083325348296"
            target="_blank"
            rel="noopener noreferrer"
            class="text-xs font-semibold text-blue-700 hover:underline whitespace-nowrap"
          >Mở Facebook &rsaquo;</a>
        </div>

        <!-- Khung nhúng Facebook Page Plugin chuẩn + thẻ liên kết trực tiếp -->
        <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-slate-50 flex-1 flex flex-col justify-between">
          <iframe
            title="Fanpage Công ty TNHH MTV Quảng Cáo Anh Cao"
            src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100083325348296&tabs=timeline&width=500&height=300&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
            class="w-full h-[270px] sm:h-[300px] border-0"
            scrolling="no"
            frameborder="0"
            allowfullscreen="true"
            allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
          ></iframe>
          <div class="p-3 bg-white border-t border-slate-200 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2.5 min-w-0">
              <img
                src="https://drive.google.com/thumbnail?id=1VWASzk_4H4BNqO8xg82EUjPTpwrTn_e7&sz=w200"
                data-fallback="https://lh3.googleusercontent.com/d/1VWASzk_4H4BNqO8xg82EUjPTpwrTn_e7"
                alt="Fanpage Quảng Cáo Anh Cao"
                class="w-9 h-9 rounded-full object-contain border border-slate-200 bg-white shrink-0"
                onerror="handleDriveImageError(this, 'AC', '0F2342', 'FFFFFF')"
              />
              <div class="min-w-0">
                <div class="text-xs font-bold text-slate-900 truncate">Quảng Cáo Anh Cao - Đà Nẵng</div>
                <div class="text-[11px] text-slate-500 truncate">Cập nhật công trình thi công mỗi ngày</div>
              </div>
            </div>
            <a
              href="https://www.facebook.com/profile.php?id=100083325348296"
              target="_blank"
              rel="noopener noreferrer"
              class="shrink-0 inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold transition"
            >
              <i class="fa-brands fa-facebook-f"></i>
              <span>Theo dõi</span>
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         SECTION 8: BẢN ĐỒ GOOGLE MAP & THÔNG TIN LIÊN HỆ RA NGOÀI TRANG CHỦ
         ====================================================================== -->
    <section id="lien-he" class="scroll-mt-28 bg-white rounded-xl border border-slate-200 p-4 sm:p-6 shadow-sm">
      <div class="flatsome-section-title">
        <h2>Bản đồ chỉ đường &amp; Thông tin liên hệ</h2>
        <a
          href="https://www.google.com/maps/search/?api=1&query=70+Ho%C3%A0ng+V%C4%83n+Th%C3%A1i,+H%C3%B2a+Kh%C3%A1nh,+%C4%90%C3%A0+N%E1%BA%B5ng"
          target="_blank"
          rel="noopener noreferrer"
          class="text-xs font-semibold text-[#C81E1E] hover:underline whitespace-nowrap"
        >Chỉ đường Google Maps &rsaquo;</a>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
        <!-- Bản đồ Google Map thực tế tại 70 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng -->
        <div class="lg:col-span-8 rounded-lg overflow-hidden border border-slate-200 min-h-[260px] sm:min-h-[340px]">
          <iframe
            title="Bản đồ Công ty TNHH MTV Quảng Cáo Anh Cao - 70 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng"
            src="https://maps.google.com/maps?q=70%20Ho%C3%A0ng%20V%C4%83n%20Th%C3%A1i,%20H%C3%B2a%20Kh%C3%A1nh,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
            class="w-full h-full min-h-[260px] sm:min-h-[340px] border-0"
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
          ></iframe>
        </div>

        <!-- Thông tin liên hệ chi tiết -->
        <div class="lg:col-span-4 bg-slate-50 rounded-lg border border-slate-200 p-4 flex flex-col justify-between space-y-4">
          <div class="space-y-3">
            <h3 class="text-sm sm:text-base font-extrabold text-[#0F2342] m-0">CÔNG TY TNHH MTV QUẢNG CÁO ANH CAO</h3>
            <ul class="space-y-2.5 text-xs sm:text-sm text-slate-700 m-0 p-0 list-none">
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-location-dot text-[#C81E1E] mt-1 shrink-0"></i>
                <span><strong>Địa chỉ xưởng:</strong> 70 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-phone-volume text-[#C81E1E] mt-1 shrink-0"></i>
                <span><strong>Hotline / Zalo:</strong> <a href="tel:0935166189" class="font-bold text-[#C81E1E] hover:underline">0935.166.189</a></span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-globe text-[#C81E1E] mt-1 shrink-0"></i>
                <span><strong>Website:</strong> quangcaoanhcao.com</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-building-shield text-[#C81E1E] mt-1 shrink-0"></i>
                <span><strong>Mã số thuế:</strong> 0402281382</span>
              </li>
              <li class="flex items-start gap-2.5">
                <i class="fa-solid fa-clock text-[#C81E1E] mt-1 shrink-0"></i>
                <span><strong>Giờ làm việc:</strong> Thứ 2 – Thứ 7 (07:30 – 17:00)</span>
              </li>
            </ul>
          </div>

          <div class="grid grid-cols-2 gap-2 pt-2">
            <a href="tel:0935166189" class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#C81E1E] hover:bg-[#991B1B] text-white text-xs font-bold transition">
              <i class="fa-solid fa-phone"></i>
              <span>Gọi 0935.166.189</span>
            </a>
            <a href="https://zalo.me/0935166189" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#0068FF] hover:bg-blue-700 text-white text-xs font-bold transition">
              <i class="fa-solid fa-comment-dots"></i>
              <span>Chat Zalo</span>
            </a>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ========================================================================
       FOOTER CHUẨN FLATSOME (4 CỘT TRÊN MÁY TÍNH, GỌN GÀNG TRÊN ĐIỆN THOẠI)
       ======================================================================== -->
  <footer class="bg-[#0F2342] text-slate-300 mt-10 border-t-4 border-[#C81E1E] w-full">
    <div class="site-container py-8 sm:py-10">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-xs sm:text-sm">
        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="bg-white inline-block p-1.5 rounded-lg">
            <img
              src="https://drive.google.com/thumbnail?id=1VWASzk_4H4BNqO8xg82EUjPTpwrTn_e7&sz=w300"
              data-fallback="https://lh3.googleusercontent.com/d/1VWASzk_4H4BNqO8xg82EUjPTpwrTn_e7"
              alt="Logo Quảng Cáo Anh Cao"
              class="h-10 w-auto object-contain"
              onerror="handleDriveImageError(this, 'ANH CAO', '0F2342', 'FFFFFF')"
            />
          </div>
          <p class="font-bold text-white m-0">CÔNG TY TNHH MTV QUẢNG CÁO ANH CAO</p>
          <p class="text-xs text-slate-300 leading-relaxed m-0">
            Xưởng gia công chữ nổi kim loại, bảng hiệu hộp đèn, màn hình LED và mặt dựng Alu uy tín hàng đầu tại Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Dịch vụ bảng hiệu -->
        <div>
          <h4 class="text-white font-bold uppercase text-xs tracking-wider pb-2 mb-3 border-b border-white/15">Dịch vụ bảng hiệu</h4>
          <ul class="space-y-2 text-xs m-0 p-0 list-none">
            <li><a href="#cat-chu-noi" class="hover:text-amber-400 transition">Bảng hiệu chữ nổi Mica, Inox, Tôn, Alu</a></li>
            <li><a href="#cat-hop-den" class="hover:text-amber-400 transition">Bảng hiệu hộp đèn Hiflex, Hút nổi, LED vẫy</a></li>
            <li><a href="#cat-den-led" class="hover:text-amber-400 transition">Bảng hiệu đèn LED ma trận &amp; Neon Sign</a></li>
            <li><a href="#cat-mat-dung" class="hover:text-amber-400 transition">Ốp mặt dựng Alu, Vách CNC, Tranh 3D</a></li>
            <li><a href="#cat-nganh-nghe" class="hover:text-amber-400 transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-white font-bold uppercase text-xs tracking-wider pb-2 mb-3 border-b border-white/15">Thông tin nhanh</h4>
          <ul class="space-y-2 text-xs m-0 p-0 list-none">
            <li><a href="#gioi-thieu" class="hover:text-amber-400 transition">Giới thiệu công ty</a></li>
            <li><a href="#du-an" class="hover:text-amber-400 transition">Dự án đã thi công</a></li>
            <li><a href="#bang-gia" class="hover:text-amber-400 transition">Bảng giá tham khảo</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-400 transition">Tin tức &amp; Chia sẻ kinh nghiệm</a></li>
            <li><a href="#form-bao-gia" class="hover:text-amber-400 transition">Yêu cầu khảo sát &amp; báo giá</a></li>
          </ul>
        </div>

        <!-- Cột 4: Liên hệ -->
        <div>
          <h4 class="text-white font-bold uppercase text-xs tracking-wider pb-2 mb-3 border-b border-white/15">Liên hệ trực tiếp</h4>
          <ul class="space-y-2 text-xs m-0 p-0 list-none">
            <li><i class="fa-solid fa-location-dot text-amber-400 mr-1.5"></i>70 Hoàng Văn Thái, Hòa Khánh, Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-amber-400 mr-1.5"></i>Hotline: <a href="tel:0935166189" class="text-white font-bold hover:text-amber-400">0935.166.189</a></li>
            <li><i class="fa-solid fa-globe text-amber-400 mr-1.5"></i>Website: quangcaoanhcao.com</li>
            <li>
              <i class="fa-brands fa-facebook text-amber-400 mr-1.5"></i>
              <a href="https://www.facebook.com/profile.php?id=100083325348296" target="_blank" rel="noopener noreferrer" class="hover:text-amber-400">Fanpage Quảng Cáo Anh Cao</a>
            </li>
          </ul>
        </div>
      </div>
    </div>
    <div class="bg-[#091529] py-3 text-center text-[11px] text-slate-400 px-3">
      &copy; 2026 CÔNG TY TNHH MTV QUẢNG CÁO ANH CAO (quangcaoanhcao.com). Bảo lưu mọi quyền.
    </div>
  </footer>

  <!-- ========================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO - FACEBOOK - HOTLINE
       - Trên máy tính (md+): Nổi gọn gàng ở góc phải bên dưới
       - Trên điện thoại (<md): Thanh liên hệ 3 nút sắc nét cố định ở đáy màn hình
       ======================================================================== -->
  <!-- Phiên bản Máy tính -->
  <div class="hidden md:flex fixed right-4 bottom-6 z-40 flex-col items-end gap-2.5">
    <a
      href="https://zalo.me/0935166189"
      target="_blank"
      rel="noopener noreferrer"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white px-3.5 py-2.5 rounded-full shadow-lg transition-all"
      title="Chat Zalo 0935.166.189"
    >
      <span class="font-extrabold text-xs tracking-tight bg-white text-[#0068FF] px-1.5 py-0.5 rounded-full leading-none">Zalo</span>
      <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <a
      href="https://www.facebook.com/profile.php?id=100083325348296"
      target="_blank"
      rel="noopener noreferrer"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white px-3.5 py-2.5 rounded-full shadow-lg transition-all"
      title="Nhắn tin Facebook Fanpage"
    >
      <i class="fa-brands fa-facebook-f text-sm w-4 text-center"></i>
      <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <a
      href="tel:0935166189"
      class="hotline-pulse flex items-center gap-2 bg-[#C81E1E] hover:bg-[#991B1B] text-white px-4 py-2.5 rounded-full shadow-xl transition-all"
      title="Gọi Hotline 0935.166.189"
    >
      <i class="fa-solid fa-phone-volume text-sm"></i>
      <span class="text-xs font-extrabold whitespace-nowrap">0935.166.189</span>
    </a>

    <button
      type="button"
      onclick="window.scrollTo({top: 0, behavior: 'smooth'})"
      aria-label="Lên đầu trang"
      class="w-9 h-9 rounded-full bg-slate-800/85 hover:bg-slate-900 text-white flex items-center justify-center shadow-md transition"
    >
      <i class="fa-solid fa-arrow-up text-xs"></i>
    </button>
  </div>

  <!-- Phiên bản Điện thoại: Thanh liên hệ nổi bật 3 nút vừa khít màn hình -->
  <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_14px_rgba(0,0,0,0.08)] px-2 py-1.5">
    <div class="grid grid-cols-3 gap-1.5">
      <a href="tel:0935166189" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#C81E1E] text-white text-[11px] font-bold active:scale-95 transition">
        <i class="fa-solid fa-phone-volume"></i>
        <span>Hotline</span>
      </a>
      <a href="https://zalo.me/0935166189" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#0068FF] text-white text-[11px] font-bold active:scale-95 transition">
        <i class="fa-solid fa-comment-dots"></i>
        <span>Zalo</span>
      </a>
      <a href="https://www.facebook.com/profile.php?id=100083325348296" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#1877F2] text-white text-[11px] font-bold active:scale-95 transition">
        <i class="fa-brands fa-facebook-f"></i>
        <span>Facebook</span>
      </a>
    </div>
  </div>

  <!-- ========================================================================
       MODAL XEM NHANH SẢN PHẨM / DỰ ÁN / BÀI VIẾT
       ======================================================================== -->
  <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-4" onclick="closeDetailModal(event)">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative" onclick="event.stopPropagation()">
      <button type="button" onclick="forceCloseDetailModal()" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-red-100 hover:text-[#C81E1E] flex items-center justify-center transition">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="detailModalBody" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ========================================================================
       NGĂN KÉO GIỎ HÀNG CHUẨN FLATSOME (KHÔNG DÙNG ALERT)
       ======================================================================== -->
  <div id="cartBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden" onclick="closeCartDrawer()"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[88%] max-w-[360px] bg-white z-50 transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
    <div class="flex items-center justify-between px-4 py-3.5 bg-[#0F2342] text-white">
      <div class="flex items-center gap-2">
        <i class="fa-solid fa-cart-shopping text-amber-400"></i>
        <span class="text-xs sm:text-sm font-bold uppercase">Giỏ hàng báo giá</span>
      </div>
      <button type="button" onclick="closeCartDrawer()" aria-label="Đóng giỏ hàng" class="w-8 h-8 flex items-center justify-center rounded hover:bg-white/10">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="border-t border-slate-200 p-4 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-slate-700">Tạm tính:</span>
        <span id="cartTotalPrice" class="font-extrabold text-[#C81E1E] text-base">0đ</span>
      </div>
      <button type="button" onclick="checkoutCartToQuote()" class="w-full py-2.5 rounded-lg bg-[#C81E1E] hover:bg-[#991B1B] text-white text-xs sm:text-sm font-bold transition">
        Gửi danh sách này để nhận báo giá
      </button>
    </div>
  </aside>

  <!-- Toast thông báo gọn đẹp (thay thế hoàn toàn alert) -->
  <div id="toastMessage" class="fixed top-20 right-4 z-[70] hidden bg-[#0F2342] text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-lg shadow-xl border-l-4 border-amber-400 max-w-[90vw]"></div>

  <!-- ========================================================================
       JAVASCRIPT: QUẢN LÝ DỮ LIỆU SẢN PHẨM, SLIDER 3S, TÌM KIẾM, GIỎ HÀNG
       ======================================================================== -->
  <script>
    /**
     * Tạo đường dẫn ảnh Google Drive ổn định với cơ chế dự phòng 2 lớp
     */
    function driveImg(id) {
      return `https://drive.google.com/thumbnail?id=${id}&sz=w800`;
    }

    function driveFallback(id) {
      return `https://lh3.googleusercontent.com/d/${id}`;
    }

    function handleDriveImageError(imgEl, label, bgHex, txtHex) {
      try {
        if (!imgEl.dataset.triedFallback && imgEl.dataset.fallback) {
          imgEl.dataset.triedFallback = '1';
          imgEl.src = imgEl.dataset.fallback;
          return;
        }
        imgEl.onerror = null;
        const safeText = encodeURIComponent(label || 'Quang Cao Anh Cao');
        imgEl.src = `https://placehold.co/600x600/${bgHex || '0F2342'}/${txtHex || 'FFFFFF'}?text=${safeText}`;
      } catch (e) {
        // Bỏ qua lỗi ngoại lệ nếu ảnh bị hủy giữa chừng
      }
    }

    /**
     * DỮ LIỆU CHÍNH XÁC 5 NHÓM DỊCH VỤ / LOẠI BẢNG HIỆU (18 SẢN PHẨM)
     */
    const SERVICE_CATEGORIES = [
      {
        id: 'cat-chu-noi',
        title: 'Bảng hiệu chữ nổi',
        items: [
          {
            id: 'sp-1',
            name: 'Chữ nổi mica vàng, viền inox vàng gương',
            subType: 'Chữ nổi Mica (có đèn / không đèn)',
            driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
            oldPrice: 1850000,
            price: 1550000,
            discount: 16,
            unit: '/ m²',
            desc: 'Gia công chữ nổi mặt Mica vàng Đài Loan cao cấp kết hợp viền Inox vàng gương 304 sang trọng, tùy chọn gắn LED module siêu sáng bên trong hoặc không đèn.'
          },
          {
            id: 'sp-2',
            name: 'Chữ nổi inox vàng đồng 304',
            subType: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
            driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
            oldPrice: 3600000,
            price: 2950000,
            discount: 18,
            unit: '/ m²',
            desc: 'Chữ nổi Inox 304 vàng đồng chống oxy hóa, bền bỉ ngoài trời, cắt laser sắc nét và uốn chân nổi thẩm mỹ cho mặt tiền công ty, showroom.'
          },
          {
            id: 'sp-3',
            name: 'Chữ Tôn Sơn Tĩnh Điện',
            subType: 'Chữ nổi Tôn sơn tĩnh điện',
            driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
            oldPrice: 1400000,
            price: 1180000,
            discount: 15,
            unit: '/ m²',
            desc: 'Chữ nổi tôn kẽm dày sơn tĩnh điện theo mã màu thương hiệu, chịu gió bão tốt, đặc biệt phù hợp làm bộ chữ kích thước lớn lắp trên cao.'
          },
          {
            id: 'sp-4',
            name: 'Chữ nổi Alu',
            subType: 'Chữ nổi Alu',
            driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
            oldPrice: 1150000,
            price: 950000,
            discount: 17,
            unit: '/ m²',
            desc: 'Chữ nổi cắt từ tấm hợp kim nhôm Aluminium nhẹ, bền màu, chi phí hợp lý cho bảng hiệu cửa hàng, đại lý và nhà xưởng.'
          }
        ]
      },
      {
        id: 'cat-hop-den',
        title: 'Bảng hiệu hộp đèn',
        items: [
          {
            id: 'sp-5',
            name: 'Hộp đèn in bạt Hiflex',
            subType: 'Hộp đèn bạt Hiflex / bạt 3M',
            driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
            oldPrice: 650000,
            price: 550000,
            discount: 15,
            unit: '/ m²',
            desc: 'Hộp đèn khung sắt mạ kẽm căng bạt Hiflex xuyên sáng hoặc bạt 3M cao cấp, hông ốp tôn/nhôm, chiếu sáng rõ nét cả ngày lẫn đêm.'
          },
          {
            id: 'sp-6',
            name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
            subType: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
            driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
            oldPrice: 1250000,
            price: 990000,
            discount: 21,
            unit: '/ bộ',
            desc: 'Hộp đèn Mica hút nổi 2 mặt kích thước 40cm x 60cm, khung nhôm định hình sơn tĩnh điện, in UV sắc nét kèm nguồn LED 12V tiết kiệm điện.'
          },
          {
            id: 'sp-7',
            name: 'Hộp đèn siêu mỏng',
            subType: 'Hộp đèn siêu mỏng (tranh điện)',
            driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
            oldPrice: 1600000,
            price: 1320000,
            discount: 18,
            unit: '/ bộ',
            desc: 'Hộp đèn tranh điện siêu mỏng nắp bật hoặc hít nam châm, dễ thay thế hình ảnh backlit film cho quán trà sữa, thang máy, showroom.'
          },
          {
            id: 'sp-8',
            name: 'Hộp Đèn LED Vẫy',
            subType: 'Hộp đèn LED vẫy',
            driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
            oldPrice: 1750000,
            price: 1450000,
            discount: 17,
            unit: '/ bộ',
            desc: 'Biển LED vẫy 2 mặt nhấp nháy nổi bật, thu hút khách đi đường từ xa, chống nước ngoài trời, lắp đặt nhanh gọn.'
          }
        ]
      },
      {
        id: 'cat-den-led',
        title: 'Bảng hiệu đèn LED & Điện tử',
        items: [
          {
            id: 'sp-9',
            name: 'Biển LED ma trận',
            subType: 'Bảng hiệu LED ma trận (chạy chữ)',
            driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
            oldPrice: 4800000,
            price: 3950000,
            discount: 18,
            unit: '/ m²',
            desc: 'Bảng LED ma trận P10 1 màu / 3 màu / full color chạy chữ linh hoạt, dễ dàng thay đổi nội dung khuyến mãi trực tiếp qua điện thoại WiFi.'
          },
          {
            id: 'sp-10',
            name: 'Thi công đèn Neon Sign LED',
            subType: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
            driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
            oldPrice: 1900000,
            price: 1580000,
            discount: 17,
            unit: '/ bộ',
            desc: 'Uốn chữ nghệ thuật đèn LED Neon Sign silicon dẻo 12V an toàn, không tỏa nhiệt, gắn nền Mica trong suốt cực thu hút cho quán cafe, spa, studio.'
          },
          {
            id: 'sp-11',
            name: 'Màn hình LED quảng cáo',
            subType: 'Màn hình LED quảng cáo',
            driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
            oldPrice: 14500000,
            price: 12200000,
            discount: 16,
            unit: '/ m²',
            desc: 'Cung cấp & lắp đặt màn hình LED quảng cáo P3, P4, P5 trong nhà và ngoài trời độ sáng cao, hiển thị video sống động sắc nét.'
          }
        ]
      },
      {
        id: 'cat-mat-dung',
        title: 'Mặt dựng & Trang trí nội ngoại thất',
        items: [
          {
            id: 'sp-12',
            name: 'thi công tấm ALu',
            subType: 'Ốp mặt dựng Alu (Aluminium)',
            driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
            oldPrice: 720000,
            price: 590000,
            discount: 18,
            unit: '/ m²',
            desc: 'Thi công ốp mặt dựng tấm Alu ngoài trời khung sắt mạ kẽm chắc chắn, đường ron sắc nét, chống thấm và tăng thẩm mỹ mặt tiền.'
          },
          {
            id: 'sp-13',
            name: 'Vách ngăn CNC',
            subType: 'Vách ngăn CNC / Cắt khắc Laser',
            driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
            oldPrice: 1350000,
            price: 1120000,
            discount: 17,
            unit: '/ m²',
            desc: 'Gia công cắt hoa văn vách ngăn CNC trên gỗ MDF, nhựa PVC Foam, Mica, Alu tinh xảo theo yêu cầu trang trí văn phòng và showroom.'
          },
          {
            id: 'sp-14',
            name: 'Tranh Dán Tường 3D',
            subType: 'Tranh dán tường, decal kính văn phòng',
            driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
            oldPrice: 380000,
            price: 290000,
            discount: 24,
            unit: '/ m²',
            desc: 'In ấn và thi công tranh dán tường 3D khổ lớn, decal mờ cắt logo dán kính văn phòng sắc nét, bền màu, thi công sạch đẹp.'
          }
        ]
      },
      {
        id: 'cat-nganh-nghe',
        title: 'Dịch vụ theo ngành nghề',
        items: [
          {
            id: 'sp-15',
            name: 'Bảng Quảng Cáo Spa',
            subType: 'Bảng hiệu Spa / Thẩm mỹ viện',
            driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
            oldPrice: 9500000,
            price: 7900000,
            discount: 17,
            unit: '/ trọn gói',
            desc: 'Thiết kế & thi công trọn gói bảng hiệu Spa, Thẩm mỹ viện sang trọng với chữ nổi Inox vàng gương, đèn LED hắt chân tinh tế.'
          },
          {
            id: 'sp-16',
            name: 'Bảng hiệu Quán Cafe',
            subType: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
            driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
            oldPrice: 7800000,
            price: 6500000,
            discount: 17,
            unit: '/ trọn gói',
            desc: 'Thi công bảng hiệu quán Cafe, Trà sữa, Nhà hàng phong cách hiện đại kết hợp thanh lam, chữ nổi Mica sáng đèn và hộp đèn hút nổi.'
          },
          {
            id: 'sp-17',
            name: 'Bảng hiệu Shop thời trang',
            subType: 'Bảng hiệu Shop thời trang / Showroom',
            driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
            oldPrice: 8900000,
            price: 7400000,
            discount: 17,
            unit: '/ trọn gói',
            desc: 'Bảng hiệu Shop thời trang, Showroom nổi bật cá tính thương hiệu, mặt dựng Alu phẳng đẹp cùng hệ thống đèn rọi và chữ nổi sắc nét.'
          },
          {
            id: 'sp-18',
            name: 'Bảng hiệu Công ty',
            subType: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
            driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
            oldPrice: 5500000,
            price: 4600000,
            discount: 16,
            unit: '/ trọn gói',
            desc: 'Thi công bảng hiệu mặt tiền công ty, biển tên doanh nghiệp Inox ăn mòn, backdrop văn phòng và biển nhà xưởng chuẩn quy định.'
          }
        ]
      }
    ];

    /**
     * DỮ LIỆU CHÍNH XÁC 4 DỰ ÁN ĐÃ LÀM
     */
    const PROJECTS_DATA = [
      {
        id: 'da-1',
        name: 'Quán sữa chua cô Tây',
        category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        desc: 'Công trình thi công trọn gói bảng hiệu mặt tiền, ốp mặt dựng Alu và bộ chữ nổi sáng đèn nổi bật cho Quán sữa chua cô Tây tại Đà Nẵng.'
      },
      {
        id: 'da-2',
        name: 'văn phòng bảo hiểm nhân thọ Hàn Quốc',
        category: 'Hộp đèn / LED vẫy',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        desc: 'Thi công hộp đèn quảng cáo và hệ thống biển LED vẫy nhận diện thương hiệu chuẩn chỉnh cho văn phòng bảo hiểm nhân thọ Hàn Quốc.'
      },
      {
        id: 'da-3',
        name: 'Backdrop Quầy Lễ Tân',
        category: 'Backdrop lễ tân / Văn phòng',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        desc: 'Thiết kế và lắp đặt Backdrop quầy lễ tân văn phòng kết hợp logo chữ nổi Inox/Mica đèn LED hắt sáng chuyên nghiệp.'
      },
      {
        id: 'da-4',
        name: 'Chữ nổi nghệ thuật',
        category: 'Chữ nổi nghệ thuật / Neon Sign',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        desc: 'Gia công và lắp đặt bộ chữ nổi nghệ thuật kết hợp hiệu ứng ánh sáng Neon Sign tạo điểm nhấn check-in ấn tượng cho không gian.'
      }
    ];

    /**
     * DỮ LIỆU DANH MỤC BÀI VIẾT TRANG CHỦ
     */
    const BLOG_POSTS = [
      {
        id: 'bv-1',
        title: 'Nên chọn chữ nổi Mica hay chữ nổi Inox 304 cho mặt tiền?',
        date: '20/12/2026',
        category: 'Tư vấn vật liệu',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        excerpt: 'So sánh độ bền, hiệu ứng ánh sáng ban đêm và chi phí giữa chữ nổi Mica viền Inox với chữ Inox 304 nguyên khối tại khí hậu Đà Nẵng.',
        content: 'Tại khu vực ven biển như Đà Nẵng, độ ẩm và gió mặn đòi hỏi vật liệu bảng hiệu có độ bền cao. Chữ nổi Inox 304 không gỉ mang lại vẻ sang trọng, bền màu trên 7-10 năm; trong khi chữ nổi mặt Mica viền Inox có ưu thế xuyên sáng rực rỡ vào ban đêm, cực kỳ phù hợp cho shop, quán cafe và spa.'
      },
      {
        id: 'bv-2',
        title: 'Kinh nghiệm làm hộp đèn Mica hút nổi & LED vẫy thu hút khách',
        date: '15/12/2026',
        category: 'Kinh nghiệm',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        excerpt: 'Hộp đèn 40x60cm vuông góc mặt tiền giúp tăng gấp đôi khả năng nhận diện từ hai chiều đường, chi phí đầu tư thấp.',
        content: 'Hộp đèn hút nổi Mica 40x60cm và biển LED vẫy lắp vuông góc với mặt tiền là giải pháp hiệu quả nhất giúp người đi đường dễ dàng nhìn thấy thương hiệu từ xa 50-100m. Quảng Cáo Anh Cao sử dụng nguồn LED 12V chống nước giúp biển hoạt động ổn định, tiết kiệm điện.'
      },
      {
        id: 'bv-3',
        title: 'Quy trình thi công mặt dựng Alu chuẩn kỹ thuật, chống thấm tốt',
        date: '10/12/2026',
        category: 'Kỹ thuật thi công',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        excerpt: 'Từ khảo sát khung sắt mạ kẽm, phay rãnh gấp mép đến bắn keo silicone chống dột cho công trình bền chắc mùa mưa bão.',
        content: 'Một mặt dựng Alu bền đẹp đòi hỏi khung sắt hộp mạ kẽm hàn đúng khẩu độ, tấm Alu ngoài trời độ dày nhôm chuẩn và kỹ thuật phay rãnh gấp góc sắc sảo. Tại xưởng Quảng Cáo Anh Cao (70 Hoàng Văn Thái), mọi công trình đều được kiểm tra kết cấu kỹ lưỡng trước khi bàn giao.'
      },
      {
        id: 'bv-4',
        title: 'Xu hướng đèn LED Neon Sign trang trí quán Cafe & Spa hiện đại',
        date: '05/12/2026',
        category: 'Xu hướng',
        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
        excerpt: 'LED Neon Silicon 12V an toàn, không vỡ, nhiều màu sắc rực rỡ giúp tạo góc check-in ấn tượng và tăng nhận diện thương hiệu.',
        content: 'Khác với ống thủy tinh truyền thống dễ vỡ, đèn LED Neon Sign thế hệ mới dùng dây silicon dẻo cao cấp, điện áp 12V an toàn tuyệt đối, dễ uốn chữ nghệ thuật và logo theo mọi font chữ yêu cầu.'
      }
    ];

    // Danh sách phẳng toàn bộ sản phẩm để tìm kiếm và thêm giỏ hàng
    const ALL_PRODUCTS = SERVICE_CATEGORIES.flatMap(cat =>
      cat.items.map(item => ({ ...item, categoryTitle: cat.title }))
    );

    // State giỏ hàng
    let cart = [];

    // Định dạng tiền VNĐ chuẩn Flatsome
    function formatVND(amount) {
      return Number(amount).toLocaleString('vi-VN') + '₫';
    }

    /**
     * Render 5 nhóm dịch vụ / sản phẩm chuẩn Flatsome
     */
    function renderServiceCategories() {
      const container = document.getElementById('serviceCategoriesContainer');
      if (!container) return;

      container.innerHTML = SERVICE_CATEGORIES.map(cat => `
        <section id="${cat.id}" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>${cat.title}</h2>
            <a href="#form-bao-gia" onclick="selectQuoteService('${cat.title.replace(/'/g, "\\'")}')" class="text-xs font-semibold text-[#C81E1E] hover:underline whitespace-nowrap">Báo giá nhóm này &rsaquo;</a>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-4">
            ${cat.items.map(item => `
              <article class="flatsome-product-card">
                <div class="relative aspect-square bg-slate-100 overflow-hidden cursor-pointer group" onclick="openProductDetail('${item.id}')">
                  <span class="flatsome-sale-badge">-${item.discount}%</span>
                  <img
                    src="${driveImg(item.driveId)}"
                    data-fallback="${driveFallback(item.driveId)}"
                    alt="${item.name}"
                    loading="lazy"
                    class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                    onerror="handleDriveImageError(this, '${item.name.replace(/'/g, '')}', '1E293B', 'FFFFFF')"
                  />
                </div>
                <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between gap-2">
                  <div class="space-y-1">
                    <div class="text-[10px] sm:text-[11px] text-slate-400 leading-tight">${item.subType}</div>
                    <h3 class="flatsome-product-title cursor-pointer hover:text-[#C81E1E] transition" onclick="openProductDetail('${item.id}')">
                      ${item.name}
                    </h3>
                  </div>

                  <div class="space-y-2 pt-1">
                    <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                      <span class="text-[11px] text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
                      <span class="text-xs sm:text-sm font-bold text-[#C81E1E]">${formatVND(item.price)}</span>
                      <span class="text-[10px] text-slate-500">${item.unit}</span>
                    </div>
                    <div class="grid grid-cols-2 gap-1.5">
                      <button
                        type="button"
                        onclick="addToCart('${item.id}')"
                        class="py-1.5 px-1.5 rounded-md bg-[#0F2342] hover:bg-[#C81E1E] text-white text-[10.5px] sm:text-[11px] font-semibold transition text-center"
                      >
                        + Giỏ hàng
                      </button>
                      <button
                        type="button"
                        onclick="openProductDetail('${item.id}')"
                        class="py-1.5 px-1.5 rounded-md border border-slate-200 hover:border-[#C81E1E] hover:text-[#C81E1E] text-slate-700 text-[10.5px] sm:text-[11px] font-semibold transition text-center"
                      >
                        Chi tiết
                      </button>
                    </div>
                  </div>
                </div>
              </article>
            `).join('')}
          </div>
        </section>
      `).join('');
    }

    /**
     * Render 4 Dự án đã làm
     */
    function renderProjects() {
      const grid = document.getElementById('projectsGrid');
      if (!grid) return;

      grid.innerHTML = PROJECTS_DATA.map(proj => `
        <article class="flatsome-product-card cursor-pointer group" onclick="openProjectDetail('${proj.id}')">
          <div class="relative aspect-[4/3] bg-slate-100 overflow-hidden">
            <img
              src="${driveImg(proj.driveId)}"
              data-fallback="${driveFallback(proj.driveId)}"
              alt="${proj.name}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
              onerror="handleDriveImageError(this, '${proj.name.replace(/'/g, '')}', '0F2342', 'FFFFFF')"
            />
          </div>
          <div class="p-2.5 sm:p-3 space-y-1 flex-1 flex flex-col justify-between">
            <div>
              <div class="text-[10px] sm:text-[11px] text-[#C81E1E] font-medium leading-tight mb-1">${proj.category}</div>
              <h3 class="flatsome-product-title font-semibold text-slate-900 group-hover:text-[#C81E1E] transition">
                ${proj.name}
              </h3>
            </div>
            <div class="pt-2 text-[11px] font-medium text-slate-500">Xem công trình &rsaquo;</div>
          </div>
        </article>
      `).join('');
    }

    /**
     * Render Danh mục các bài viết trang chủ
     */
    function renderBlogPosts() {
      const grid = document.getElementById('blogGrid');
      if (!grid) return;

      grid.innerHTML = BLOG_POSTS.map(post => `
        <article class="flatsome-product-card cursor-pointer group" onclick="openBlogDetail('${post.id}')">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="${driveImg(post.driveId)}"
              data-fallback="${driveFallback(post.driveId)}"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
              onerror="handleDriveImageError(this, 'TIN TUC ANH CAO', '0F2342', 'FFFFFF')"
            />
          </div>
          <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between space-y-2">
            <div class="space-y-1">
              <div class="flex items-center justify-between text-[10px] text-slate-400">
                <span>${post.category}</span>
                <span>${post.date}</span>
              </div>
              <h3 class="flatsome-product-title font-semibold text-slate-900 group-hover:text-[#C81E1E] transition">
                ${post.title}
              </h3>
              <p class="hidden sm:block text-xs text-slate-500 leading-relaxed m-0 pt-0.5">
                ${post.excerpt}
              </p>
            </div>
            <div class="text-[11px] font-semibold text-[#C81E1E]">Đọc tiếp &rsaquo;</div>
          </div>
        </article>
      `).join('');
    }

    /* ========================================================================
       BANNER TỰ TRƯỢT CHÍNH XÁC 3 GIÂY (3000ms) + HỖ TRỢ VUỐT CẢM ỨNG
       ======================================================================== */
    let currentHeroSlide = 0;
    const totalHeroSlides = 2;
    let heroAutoTimer = null;

    function updateHeroSliderUI() {
      const track = document.getElementById('heroSlidesTrack');
      if (!track) return;
      track.style.transform = `translateX(-${currentHeroSlide * 50}%)`;

      for (let i = 0; i < totalHeroSlides; i++) {
        const dot = document.getElementById(`heroDot${i}`);
        if (!dot) continue;
        if (i === currentHeroSlide) {
          dot.className = 'w-6 h-2 rounded-full bg-amber-400 transition-all';
        } else {
          dot.className = 'w-2.5 h-2 rounded-full bg-white/50 hover:bg-white transition-all';
        }
      }
    }

    function moveHeroSlide(step) {
      currentHeroSlide = (currentHeroSlide + step + totalHeroSlides) % totalHeroSlides;
      updateHeroSliderUI();
      restartHeroAutoSlide();
    }

    function goToHeroSlide(index) {
      currentHeroSlide = index;
      updateHeroSliderUI();
      restartHeroAutoSlide();
    }

    function restartHeroAutoSlide() {
      if (heroAutoTimer) clearInterval(heroAutoTimer);
      heroAutoTimer = setInterval(() => {
        currentHeroSlide = (currentHeroSlide + 1) % totalHeroSlides;
        updateHeroSliderUI();
      }, 3000); // Tự trượt đúng 3 giây
    }

    function initHeroTouchSwipe() {
      const slider = document.getElementById('heroSlider');
      if (!slider) return;
      let startX = 0;
      slider.addEventListener('touchstart', (e) => {
        startX = e.touches[0].clientX;
      }, { passive: true });
      slider.addEventListener('touchend', (e) => {
        const endX = e.changedTouches[0].clientX;
        const diff = startX - endX;
        if (Math.abs(diff) > 40) {
          moveHeroSlide(diff > 0 ? 1 : -1);
        }
      }, { passive: true });
    }

    /* ========================================================================
       MENU ĐIỆN THOẠI, TÌM KIẾM NHANH, CHI TIẾT SẢN PHẨM & GIỎ HÀNG
       ======================================================================== */
    function openMobileMenu() {
      document.getElementById('mobileDrawerBackdrop').classList.remove('hidden');
      document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
    }

    function closeMobileMenu() {
      document.getElementById('mobileDrawerBackdrop').classList.add('hidden');
      document.getElementById('mobileDrawer').classList.add('-translate-x-full');
    }

    // Gắn sự kiện mở menu di động
    document.getElementById('mobileMenuToggle').addEventListener('click', openMobileMenu);

    // Tìm kiếm sản phẩm tức thì trên thanh Header
    const searchInput = document.getElementById('searchInput');
    const searchDropdown = document.getElementById('searchDropdown');

    function renderSearchResults(keyword) {
      const q = keyword.trim().toLowerCase();
      if (!q) {
        searchDropdown.classList.add('hidden');
        searchDropdown.innerHTML = '';
        return;
      }

      const matched = ALL_PRODUCTS.filter(item =>
        item.name.toLowerCase().includes(q) ||
        item.subType.toLowerCase().includes(q) ||
        item.categoryTitle.toLowerCase().includes(q)
      );

      if (matched.length === 0) {
        searchDropdown.innerHTML = `<div class="p-3 text-xs text-slate-500 text-center">Không tìm thấy mẫu phù hợp với "${keyword}"</div>`;
      } else {
        searchDropdown.innerHTML = matched.slice(0, 8).map(item => `
          <button
            type="button"
            onclick="selectSearchResult('${item.id}')"
            class="w-full flex items-center gap-2.5 p-2.5 hover:bg-slate-50 border-b border-slate-100 last:border-b-0 text-left transition"
          >
            <img
              src="${driveImg(item.driveId)}"
              data-fallback="${driveFallback(item.driveId)}"
              alt="${item.name}"
              class="w-10 h-10 rounded object-cover shrink-0 border border-slate-200"
              onerror="handleDriveImageError(this, 'SP', '0F2342', 'FFFFFF')"
            />
            <div class="min-w-0 flex-1">
              <div class="text-xs font-semibold text-slate-800 leading-snug">${item.name}</div>
              <div class="text-[11px] font-bold text-[#C81E1E]">${formatVND(item.price)} <span class="font-normal text-slate-400 line-through ml-1">${formatVND(item.oldPrice)}</span></div>
            </div>
          </button>
        `).join('');
      }
      searchDropdown.classList.remove('hidden');
    }

    searchInput.addEventListener('input', (e) => renderSearchResults(e.target.value));

    document.addEventListener('click', (e) => {
      if (!e.target.closest('#headerSearchForm') && !e.target.closest('#searchDropdown')) {
        searchDropdown.classList.add('hidden');
      }
    });

    function handleSearchSubmit(e) {
      e.preventDefault();
      renderSearchResults(searchInput.value);
    }

    function selectSearchResult(productId) {
      searchDropdown.classList.add('hidden');
      openProductDetail(productId);
    }

    // Modal xem chi tiết Sản phẩm / Dự án / Bài viết
    function openProductDetail(productId) {
      const item = ALL_PRODUCTS.find(p => p.id === productId);
      if (!item) return;

      const body = document.getElementById('detailModalBody');
      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 sm:gap-6 items-start">
          <div class="relative aspect-square rounded-lg overflow-hidden border border-slate-200 bg-slate-100">
            <span class="flatsome-sale-badge">-${item.discount}%</span>
            <img
              src="${driveImg(item.driveId)}"
              data-fallback="${driveFallback(item.driveId)}"
              alt="${item.name}"
              class="w-full h-full object-cover"
              onerror="handleDriveImageError(this, '${item.name.replace(/'/g, '')}', '0F2342', 'FFFFFF')"
            />
          </div>
          <div class="space-y-3">
            <div class="text-xs font-semibold text-[#C81E1E]">${item.categoryTitle} &bull; ${item.subType}</div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900 m-0 leading-snug">${item.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-sm text-slate-400 line-through">${formatVND(item.oldPrice)}</span>
              <span class="text-lg sm:text-xl font-extrabold text-[#C81E1E]">${formatVND(item.price)}</span>
              <span class="text-xs text-slate-500">${item.unit}</span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed m-0">${item.desc}</p>
            <div class="text-xs text-slate-600 bg-slate-50 p-3 rounded-lg border border-slate-200 space-y-1">
              <div><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Khảo sát đo đạc thực tế tại Đà Nẵng</div>
              <div><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Gia công trực tiếp tại xưởng 70 Hoàng Văn Thái</div>
              <div><i class="fa-solid fa-check text-green-600 mr-1.5"></i>Bảo hành đèn LED &amp; kết cấu dài hạn</div>
            </div>
            <div class="grid grid-cols-2 gap-2 pt-1">
              <button type="button" onclick="addToCart('${item.id}'); forceCloseDetailModal();" class="py-2.5 px-3 rounded-lg bg-[#0F2342] hover:bg-slate-800 text-white text-xs font-bold transition">
                Thêm vào giỏ hàng
              </button>
              <button type="button" onclick="forceCloseDetailModal(); selectQuoteService('${item.name.replace(/'/g, "\\'")}');" class="py-2.5 px-3 rounded-lg bg-[#C81E1E] hover:bg-[#991B1B] text-white text-xs font-bold transition">
                Yêu cầu báo giá
              </button>
            </div>
          </div>
        </div>
      `;
      showDetailModal();
    }

    function openProjectDetail(projectId) {
      const proj = PROJECTS_DATA.find(p => p.id === projectId);
      if (!proj) return;

      const body = document.getElementById('detailModalBody');
      body.innerHTML = `
        <div class="space-y-4">
          <div class="aspect-[16/10] rounded-lg overflow-hidden border border-slate-200 bg-slate-100">
            <img
              src="${driveImg(proj.driveId)}"
              data-fallback="${driveFallback(proj.driveId)}"
              alt="${proj.name}"
              class="w-full h-full object-cover"
              onerror="handleDriveImageError(this, '${proj.name.replace(/'/g, '')}', '0F2342', 'FFFFFF')"
            />
          </div>
          <div class="space-y-2">
            <div class="text-xs font-semibold text-[#C81E1E]">${proj.category}</div>
            <h3 class="text-base sm:text-lg font-bold text-slate-900 m-0">${proj.name}</h3>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed m-0">${proj.desc}</p>
          </div>
          <div class="flex flex-wrap gap-2 pt-1">
            <button type="button" onclick="forceCloseDetailModal(); selectQuoteService('Thi công mẫu giống dự án: ${proj.name.replace(/'/g, "\\'")}');" class="px-4 py-2 rounded-lg bg-[#C81E1E] hover:bg-[#991B1B] text-white text-xs font-bold transition">
              Báo giá thi công tương tự
            </button>
            <a href="tel:0935166189" class="px-4 py-2 rounded-lg bg-[#0F2342] text-white text-xs font-bold transition">
              Gọi 0935.166.189
            </a>
          </div>
        </div>
      `;
      showDetailModal();
    }

    function openBlogDetail(blogId) {
      const post = BLOG_POSTS.find(b => b.id === blogId);
      if (!post) return;

      const body = document.getElementById('detailModalBody');
      body.innerHTML = `
        <div class="space-y-4">
          <div class="aspect-[16/9] rounded-lg overflow-hidden border border-slate-200 bg-slate-100">
            <img
              src="${driveImg(post.driveId)}"
              data-fallback="${driveFallback(post.driveId)}"
              alt="${post.title}"
              class="w-full h-full object-cover"
              onerror="handleDriveImageError(this, 'TIN TUC', '0F2342', 'FFFFFF')"
            />
          </div>
          <div class="space-y-2">
            <div class="text-xs text-slate-500">${post.category} &bull; ${post.date}</div>
            <h3 class="text-base sm:text-xl font-bold text-slate-900 m-0 leading-snug">${post.title}</h3>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed m-0">${post.excerpt}</p>
            <p class="text-xs sm:text-sm text-slate-700 leading-relaxed m-0">${post.content}</p>
          </div>
          <div class="pt-2 border-t border-slate-200 flex items-center justify-between gap-2">
            <span class="text-xs font-semibold text-slate-700">Cần tư vấn miễn phí?</span>
            <button type="button" onclick="forceCloseDetailModal(); selectQuoteService('Tư vấn bài viết: ${post.title.replace(/'/g, "\\'")}');" class="px-4 py-2 rounded-lg bg-[#C81E1E] text-white text-xs font-bold">
              Đăng ký tư vấn ngay
            </button>
          </div>
        </div>
      `;
      showDetailModal();
    }

    function showDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal(e) {
      if (e.target.id === 'detailModal') forceCloseDetailModal();
    }

    function forceCloseDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* ========================================================================
       GIỎ HÀNG BÁO GIÁ (THEO CHUẨN FLATSOME)
       ======================================================================== */
    function addToCart(productId) {
      const item = ALL_PRODUCTS.find(p => p.id === productId);
      if (!item) return;

      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...item, qty: 1 });
      }
      renderCart();
      showToast(`Đã thêm "${item.name}" vào giỏ hàng`);
    }

    function updateCartQty(productId, delta) {
      const target = cart.find(c => c.id === productId);
      if (!target) return;
      target.qty += delta;
      if (target.qty <= 0) {
        cart = cart.filter(c => c.id !== productId);
      }
      renderCart();
    }

    function renderCart() {
      const countEl = document.getElementById('cartBadgeCount');
      const container = document.getElementById('cartItemsContainer');
      const totalEl = document.getElementById('cartTotalPrice');

      const totalCount = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalMoney = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

      countEl.textContent = totalCount;
      totalEl.textContent = formatVND(totalMoney);

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 space-y-2 text-slate-400">
            <i class="fa-solid fa-cart-shopping text-3xl opacity-50"></i>
            <p class="text-xs m-0">Chưa có mẫu bảng hiệu nào trong giỏ hàng.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex gap-2.5 p-2.5 rounded-lg border border-slate-200 bg-white">
          <img
            src="${driveImg(item.driveId)}"
            data-fallback="${driveFallback(item.driveId)}"
            alt="${item.name}"
            class="w-14 h-14 rounded object-cover shrink-0 border border-slate-100"
            onerror="handleDriveImageError(this, 'SP', '0F2342', 'FFFFFF')"
          />
          <div class="flex-1 min-w-0">
            <div class="text-xs font-semibold text-slate-800 leading-snug">${item.name}</div>
            <div class="text-xs font-bold text-[#C81E1E] mt-0.5">${formatVND(item.price)}</div>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCartDrawer() {
      document.getElementById('cartBackdrop').classList.remove('hidden');
      document.getElementById('cartDrawer').classList.remove('translate-x-full');
    }

    function closeCartDrawer() {
      document.getElementById('cartBackdrop').classList.add('hidden');
      document.getElementById('cartDrawer').classList.add('translate-x-full');
    }

    function checkoutCartToQuote() {
      if (cart.length === 0) {
        showToast('Giỏ hàng đang trống. Vui lòng chọn mẫu sản phẩm trước.');
        return;
      }
      const summaryText = cart.map(c => `- ${c.name} (SL: ${c.qty})`).join('\n');
      closeCartDrawer();
      const noteEl = document.getElementById('quoteNote');
      noteEl.value = `Yêu cầu báo giá các mẫu trong giỏ hàng:\n${summaryText}`;
      document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
      document.getElementById('quoteName').focus();
      showToast('Đã điền danh sách giỏ hàng vào Form báo giá bên dưới!');
    }

    /* ========================================================================
       FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
       ======================================================================== */
    function selectQuoteService(serviceText) {
      const noteEl = document.getElementById('quoteNote');
      const section = document.getElementById('form-bao-gia');
      if (noteEl) {
        noteEl.value = `Tôi muốn nhận tư vấn & báo giá chi tiết cho hạng mục: ${serviceText}.`;
      }
      if (section) {
        section.scrollIntoView({ behavior: 'smooth' });
      }
      setTimeout(() => {
        const nameInput = document.getElementById('quoteName');
        if (nameInput) nameInput.focus();
      }, 450);
    }

    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('quoteName').value.trim();
      const phone = document.getElementById('quotePhone').value.trim();
      const service = document.getElementById('quoteService').value;
      const feedback = document.getElementById('quoteFeedback');

      if (!name || !phone) {
        feedback.className = 'rounded-lg p-3 text-xs sm:text-sm font-medium bg-red-50 text-red-700 border border-red-200';
        feedback.textContent = 'Vui lòng nhập đầy đủ họ tên và số điện thoại liên hệ.';
        feedback.classList.remove('hidden');
        return;
      }

      feedback.className = 'rounded-lg p-3 text-xs sm:text-sm font-medium bg-green-50 text-green-800 border border-green-200';
      feedback.innerHTML = `Cảm ơn <strong>${name}</strong>! Yêu cầu báo giá <strong>${service}</strong> đã được ghi nhận. Quảng Cáo Anh Cao sẽ liên hệ qua số <strong>${phone}</strong> trong thời gian sớm nhất (Hotline hỗ trợ ngay: <strong>0935.166.189</strong>).`;
      feedback.classList.remove('hidden');

      showToast('Gửi yêu cầu báo giá thành công!');
      document.getElementById('quoteRequestForm').reset();
    }

    // Toast thông báo nổi gọn nhẹ
    let toastTimer = null;
    function showToast(message) {
      const toast = document.getElementById('toastMessage');
      if (!toast) return;
      toast.textContent = message;
      toast.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 3000);
    }

    // Khởi chạy toàn bộ ứng dụng khi trang tải xong
    window.addEventListener('DOMContentLoaded', () => {
      renderServiceCategories();
      renderProjects();
      renderBlogPosts();
      renderCart();
      updateHeroSliderUI();
      restartHeroAutoSlide();
      initHeroTouchSwipe();
    });
  </script>
</body>
</html>
