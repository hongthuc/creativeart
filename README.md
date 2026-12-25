<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH CREATIVE ART | Thiết Kế & Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng</title>
    <meta name="description" content="CÔNG TY TNHH CREATIVE ART (creativeart.com) - Chuyên thiết kế, gia công và thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn, đèn LED, mặt dựng Alu tại 123 Yên Thế, An Khê, Đà Nẵng. Hotline: 0903.579.691.">

    <!-- Ảnh Thumbnail chuẩn Open Graph & Zalo/Facebook khi chia sẻ link trang web -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://creativeart.com/">
    <meta property="og:site_name" content="CÔNG TY TNHH CREATIVE ART">
    <meta property="og:title" content="CÔNG TY TNHH CREATIVE ART - Bảng Hiệu Quảng Cáo Chuyên Nghiệp Đà Nẵng">
    <meta property="og:description" content="Thiết kế & thi công bảng hiệu chữ nổi, hộp đèn, đèn LED, mặt dựng Alu, Neon Sign trọn gói tại 123 Yên Thế, An Khê, Đà Nẵng. Hotline: 0903.579.691.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1jUKtcSAefQNcltp90PjLmi7gLwvf-A_V&sz=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1jUKtcSAefQNcltp90PjLmi7gLwvf-A_V&sz=w1000">
    <link rel="icon" href="https://drive.google.com/thumbnail?id=1jUKtcSAefQNcltp90PjLmi7gLwvf-A_V&sz=w256" type="image/png">

    <!-- Font Inter & Tailwind CSS CDN -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình Tailwind & Bảng màu chuẩn theo nhận diện Creative Art (Flatsome Style) -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#C8232C',    /* Đỏ nghệ thuật nổi bật chuẩn nhận diện quảng cáo */
                            hover: '#A31B23',
                            dark: '#16243B',       /* Xanh đen sang trọng, dễ đồng bộ logo */
                            gold: '#E59A1A',       /* Vàng đồng điểm nhấn */
                            light: '#F7F8FA',
                            border: '#E5E7EB'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Reset chống tràn viền & lệch sang phải tuyệt đối */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            width: 100%;
            max-width: 100%;
            margin: 0;
            padding: 0;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            color: #222222;
            background-color: #FFFFFF;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện: Mobile 100%, Máy tính bằng đúng 98% màn hình */
        .site-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .site-container {
                width: 98%;
                max-width: 98%;
                padding-left: 8px;
                padding-right: 8px;
            }
        }

        /* Thanh danh mục máy tính: Viết liền trên 1 hàng, không xuống dòng chữ */
        .desktop-nav-list {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 2px 6px;
        }
        .desktop-nav-item {
            position: relative;
        }
        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            white-space: nowrap;
            font-size: 12px;
            font-weight: 700;
            letter-spacing: 0.02em;
            text-transform: uppercase;
            padding: 10px 10px;
            color: #FFFFFF;
            transition: background-color 0.2s ease, color 0.2s ease;
            border-radius: 4px;
        }
        @media (min-width: 1280px) {
            .desktop-nav-link {
                font-size: 12.5px;
                padding: 11px 14px;
            }
        }
        .desktop-nav-link:hover {
            background-color: rgba(255, 255, 255, 0.14);
            color: #FDE047;
        }

        /* Dropdown menu chuẩn Flatsome */
        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .desktop-nav-item:hover .nav-dropdown,
        .desktop-nav-item:focus-within .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* ==============================================================
           HERO BANNER TỰ TRƯỢT 3 GIÂY - CHUẨN KÍCH THƯỚC
           - Máy tính: 1920 x 1000 px (tỷ lệ 1920 / 1000)
           - Điện thoại: 300 x 250 px (tỷ lệ 300 / 250)
           - Chữ nổi bật, cách xa viền, tuyệt đối không bị cắt chữ
           ============================================================== */
        .banner-wrapper {
            width: 100%;
            max-width: 100%;
            margin: 0 auto;
            position: relative;
            overflow: hidden;
            border-radius: 10px;
            background-color: #16243B;
        }
        /* Tỷ lệ Mobile chuẩn 300 x 250 px */
        .banner-viewport {
            width: 100%;
            aspect-ratio: 300 / 250;
            min-height: 250px;
            max-height: 360px;
            position: relative;
            overflow: hidden;
        }
        /* Tỷ lệ Desktop chuẩn 1920 x 1000 px */
        @media (min-width: 768px) {
            .banner-viewport {
                aspect-ratio: 1920 / 1000;
                min-height: unset;
                max-height: 680px;
            }
        }
        @media (min-width: 1440px) {
            .banner-viewport {
                aspect-ratio: 1920 / 1000;
                max-height: 1000px;
            }
        }
        .banner-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }
        .banner-slide {
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            position: relative;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        /* Khoảng đệm an toàn bên trong banner giúp chữ & hình cách xa viền */
        .banner-safe-zone {
            width: 100%;
            height: 100%;
            padding: 20px 26px 28px 26px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            position: relative;
            z-index: 10;
        }
        @media (min-width: 768px) {
            .banner-safe-zone {
                padding: 44px 72px;
                gap: 32px;
            }
        }
        @media (min-width: 1280px) {
            .banner-safe-zone {
                padding: 64px 108px;
                gap: 48px;
            }
        }

        /* ==============================================================
           FLATSOME PRODUCT CARD STYLE
           ============================================================== */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #E5E7EB;
            margin-bottom: 16px;
            padding-bottom: 6px;
            gap: 8px;
        }
        .flatsome-section-heading {
            position: relative;
            font-size: 14px;
            font-weight: 800;
            text-transform: uppercase;
            color: #16243B;
            padding-bottom: 8px;
            margin-bottom: -8px;
            border-bottom: 2px solid #C8232C;
            white-space: nowrap;
            letter-spacing: 0.02em;
        }
        @media (min-width: 768px) {
            .flatsome-section-heading {
                font-size: 16px;
            }
        }

        .flatsome-card {
            background: #FFFFFF;
            border: 1px solid #ECEEF2;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
            height: 100%;
        }
        .flatsome-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 22px rgba(22, 36, 59, 0.08);
            border-color: #D1D5DB;
        }
        .flatsome-card-img-wrap {
            position: relative;
            width: 100%;
            aspect-ratio: 1 / 1;
            overflow: hidden;
            background-color: #F3F4F6;
        }
        .flatsome-card-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.4s ease;
            display: block;
        }
        .flatsome-card:hover .flatsome-card-img {
            transform: scale(1.05);
        }
        /* % Giảm giá chuẩn Flatsome góc trái bên trên */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 5;
            background-color: #C8232C;
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(200, 35, 44, 0.35);
            letter-spacing: -0.02em;
        }
        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không cắt chữ, không tràn viền */
        .flatsome-product-title {
            font-size: 12.5px;
            line-height: 1.4;
            font-weight: 600;
            color: #1F2937;
            word-wrap: break-word;
            overflow-wrap: break-word;
            margin-top: 2px;
            margin-bottom: 6px;
        }
        @media (min-width: 768px) {
            .flatsome-product-title {
                font-size: 13.5px;
            }
        }
        .flatsome-card:hover .flatsome-product-title {
            color: #C8232C;
        }

        /* Đệm dưới cho mobile để thanh liên hệ nổi không che nội dung footer */
        @media (max-width: 767px) {
            body {
                padding-bottom: 62px;
            }
        }

        /* Hiệu ứng nhịp đập nhẹ cho nút Hotline nổi */
        @keyframes pulseRing {
            0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(200, 35, 44, 0.55); }
            70% { transform: scale(1); box-shadow: 0 0 0 12px rgba(200, 35, 44, 0); }
            100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(200, 35, 44, 0); }
        }
        .hotline-pulse {
            animation: pulseRing 2s infinite;
        }

        /* Ẩn thanh cuộn phụ cho thanh lọc nhanh trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body id="trang-chu" class="bg-white text-gray-800">

    <!-- =====================================================================
         HEADER CHUẨN FLATSOME (2 HÀNG ĐƠN GIẢN - KHÔNG CÓ THANH CHỈNH UXBUILDER)
         Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (Không nút gọi ngay)
         Hàng dưới: Thanh danh mục viết liền trên 1 hàng
         ===================================================================== -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-gray-200 w-full">
        <!-- HÀNG 1: Logo - Tìm kiếm - Giỏ hàng -->
        <div class="site-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-6">
                <!-- Nút Menu Mobile + Logo gọn nhỏ -->
                <div class="flex items-center gap-2 shrink-0">
                    <button type="button" onclick="toggleMobileMenu(true)" aria-label="Mở danh mục" class="lg:hidden p-2 rounded-lg text-brand-dark hover:bg-gray-100 focus:outline-none">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>
                    <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                        <img
                            src="https://drive.google.com/thumbnail?id=1jUKtcSAefQNcltp90PjLmi7gLwvf-A_V&sz=w400"
                            alt="Logo CÔNG TY TNHH CREATIVE ART"
                            onerror="handleDriveError(this, '1jUKtcSAefQNcltp90PjLmi7gLwvf-A_V', 'CREATIVE ART')"
                            class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] sm:max-w-[135px] object-contain rounded"
                        >
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-xs md:text-sm font-extrabold text-brand-dark tracking-tight group-hover:text-brand-primary transition-colors">CREATIVE ART</span>
                            <span class="text-[10px] text-gray-500 font-medium">creativeart.com</span>
                        </div>
                    </a>
                </div>

                <!-- Thanh tìm kiếm ở giữa -->
                <form onsubmit="handleSearchSubmit(event)" class="flex-1 max-w-2xl">
                    <div class="relative flex items-center w-full">
                        <input
                            id="searchInput"
                            type="text"
                            placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn, đèn LED..."
                            class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs md:text-sm bg-gray-100 border border-gray-200 rounded-full focus:bg-white focus:border-brand-primary focus:outline-none transition-colors"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1/2 -translate-y-1/2 h-7 w-7 md:h-8 md:w-8 rounded-full bg-brand-primary hover:bg-brand-hover text-white flex items-center justify-center transition-colors">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 104.5 4.5a7.5 7.5 0 0012.15 12.15z"/>
                            </svg>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ hàng bên phải (Không đặt nút gọi ngay trên header) -->
                <div class="flex items-center shrink-0">
                    <button type="button" onclick="toggleCart(true)" class="relative flex items-center gap-1.5 px-2.5 py-2 md:px-3.5 md:py-2 rounded-lg bg-gray-100 hover:bg-brand-primary hover:text-white text-brand-dark transition-colors">
                        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                        </svg>
                        <span class="hidden md:inline text-xs font-bold uppercase whitespace-nowrap">Giỏ hàng</span>
                        <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[18px] h-[18px] px-1 text-[10px] font-bold bg-brand-primary text-white rounded-full border border-white">0</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- HÀNG 2: Thanh Danh Mục Máy Tính (Viết liền trên 1 hàng, chữ nhỏ gọn) -->
        <nav class="hidden lg:block bg-brand-dark w-full border-t border-white/10" aria-label="Danh mục chính">
            <div class="site-container">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item">
                        <a href="#trang-chu" class="desktop-nav-link">TRANG CHỦ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
                    </li>
                    <!-- Dropdown DỊCH VỤ / LOẠI BẢNG HIỆU -->
                    <li class="desktop-nav-item">
                        <a href="#dich-vu-bang-hieu" class="desktop-nav-link">
                            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <!-- Mega menu chuẩn Flatsome chia 5 cột gọn đẹp -->
                        <div class="nav-dropdown absolute left-1/2 -translate-x-1/2 top-full pt-1 w-[860px] max-w-[94vw] z-50">
                            <div class="bg-white rounded-lg shadow-xl border border-gray-200 p-4 grid grid-cols-5 gap-3 text-left">
                                <div>
                                    <a href="#cat-chu-noi" class="block text-[11px] font-extrabold uppercase text-brand-primary border-b border-gray-200 pb-1.5 mb-2">Bảng hiệu chữ nổi</a>
                                    <ul class="space-y-1.5 text-[11.5px] text-gray-700">
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Inox (vàng gương, trắng xước...)</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-primary block">Chữ nổi Alu</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-hop-den" class="block text-[11px] font-extrabold uppercase text-brand-primary border-b border-gray-200 pb-1.5 mb-2">Bảng hiệu hộp đèn</a>
                                    <ul class="space-y-1.5 text-[11.5px] text-gray-700">
                                        <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn Mica hút nổi</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand-primary block">Hộp đèn LED vẫy</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-den-led" class="block text-[11px] font-extrabold uppercase text-brand-primary border-b border-gray-200 pb-1.5 mb-2">Đèn LED & Điện tử</a>
                                    <ul class="space-y-1.5 text-[11.5px] text-gray-700">
                                        <li><a href="#cat-den-led" class="hover:text-brand-primary block">Bảng hiệu LED ma trận</a></li>
                                        <li><a href="#cat-den-led" class="hover:text-brand-primary block">Đèn LED Neon Sign</a></li>
                                        <li><a href="#cat-den-led" class="hover:text-brand-primary block">Màn hình LED quảng cáo</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-mat-dung" class="block text-[11px] font-extrabold uppercase text-brand-primary border-b border-gray-200 pb-1.5 mb-2">Mặt dựng & Nội ngoại thất</a>
                                    <ul class="space-y-1.5 text-[11.5px] text-gray-700">
                                        <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Ốp mặt dựng Alu (Aluminium)</a></li>
                                        <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Vách ngăn CNC / Cắt Laser</a></li>
                                        <li><a href="#cat-mat-dung" class="hover:text-brand-primary block">Tranh dán tường, decal kính</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-nganh-nghe" class="block text-[11px] font-extrabold uppercase text-brand-primary border-b border-gray-200 pb-1.5 mb-2">Theo ngành nghề</a>
                                    <ul class="space-y-1.5 text-[11.5px] text-gray-700">
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Spa / Thẩm mỹ viện</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Quán Cafe / Trà sữa / Nhà hàng</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Shop thời trang / Showroom</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-primary block">Công ty / Văn phòng / Nhà xưởng</a></li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </li>
                    <!-- Dropdown DỰ ÁN ĐÃ LÀM -->
                    <li class="desktop-nav-item">
                        <a href="#du-an-da-lam" class="desktop-nav-link">
                            <span>DỰ ÁN ĐÃ LÀM</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full pt-1 w-64 z-50">
                            <ul class="bg-white rounded-lg shadow-xl border border-gray-200 py-2 text-xs text-gray-700">
                                <li><a href="#du-an-da-lam" class="block px-4 py-2 hover:bg-gray-50 hover:text-brand-primary font-medium">Bảng hiệu mặt tiền / Mặt dựng Alu</a></li>
                                <li><a href="#du-an-da-lam" class="block px-4 py-2 hover:bg-gray-50 hover:text-brand-primary font-medium">Hộp đèn / LED vẫy</a></li>
                                <li><a href="#du-an-da-lam" class="block px-4 py-2 hover:bg-gray-50 hover:text-brand-primary font-medium">Backdrop lễ tân / Văn phòng</a></li>
                                <li><a href="#du-an-da-lam" class="block px-4 py-2 hover:bg-gray-50 hover:text-brand-primary font-medium">Chữ nổi nghệ thuật / Neon Sign</a></li>
                            </ul>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#bang-gia" class="desktop-nav-link">BẢNG GIÁ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#tin-tuc" class="desktop-nav-link">TIN TỨC</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="desktop-nav-link">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục nhanh gọn trên điện thoại (cuộn ngang mượt, đẹp, không tràn trang) -->
        <div class="lg:hidden bg-brand-dark text-white border-t border-white/10 w-full">
            <div class="flex items-center gap-1.5 px-2.5 py-2 overflow-x-auto no-scrollbar">
                <a href="#cat-chu-noi" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded bg-white/10 hover:bg-brand-primary whitespace-nowrap">Chữ nổi</a>
                <a href="#cat-hop-den" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded bg-white/10 hover:bg-brand-primary whitespace-nowrap">Hộp đèn</a>
                <a href="#cat-den-led" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded bg-white/10 hover:bg-brand-primary whitespace-nowrap">Đèn LED</a>
                <a href="#cat-mat-dung" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded bg-white/10 hover:bg-brand-primary whitespace-nowrap">Mặt dựng Alu</a>
                <a href="#cat-nganh-nghe" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded bg-white/10 hover:bg-brand-primary whitespace-nowrap">Theo ngành</a>
                <a href="#du-an-da-lam" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded bg-white/10 hover:bg-brand-primary whitespace-nowrap">Dự án</a>
                <a href="#bang-gia" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded bg-white/10 hover:bg-brand-primary whitespace-nowrap">Bảng giá</a>
                <a href="#tin-tuc" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded bg-white/10 hover:bg-brand-primary whitespace-nowrap">Tin tức</a>
                <a href="#lien-he" class="shrink-0 text-[11px] font-semibold px-2.5 py-1 rounded bg-white/10 hover:bg-brand-primary whitespace-nowrap">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- =====================================================================
         MAIN CONTENT (Độ rộng 98% trên máy tính, 100% trên điện thoại)
         ===================================================================== -->
    <main class="w-full">

        <!-- =================================================================
             SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
             - Desktop: 1920 x 1000 px | Mobile: 300 x 250 px
             - Hình ảnh & chữ nằm trọn trong banner, cách xa viền, không mất chữ
             ================================================================= -->
        <section class="site-container pt-2.5 md:pt-3.5 pb-4 md:pb-6" aria-label="Banner quảng cáo Creative Art">
            <div id="heroSlider" class="banner-wrapper shadow-md">
                <div class="banner-viewport">
                    <div id="bannerTrack" class="banner-track">

                        <!-- BANNER 1 -->
                        <div class="banner-slide bg-gradient-to-br from-[#101C33] via-[#1B2F52] to-[#7D1821]">
                            <!-- Hình nền trang trí tinh tế không gây rối chữ -->
                            <div class="absolute inset-0 opacity-20 pointer-events-none" style="background-image: radial-gradient(circle at 80% 35%, #F59E0B 0%, transparent 55%);"></div>

                            <div class="banner-safe-zone">
                                <!-- Cột chữ nổi bật, cách xa viền -->
                                <div class="w-full md:w-[58%] flex flex-col justify-center text-left">
                                    <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-widest text-amber-300 mb-1.5 md:mb-3">
                                        CÔNG TY TNHH CREATIVE ART • ĐÀ NẴNG
                                    </p>
                                    <h1 class="text-[16px] sm:text-xl md:text-3xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight drop-shadow-md mb-2 md:mb-4">
                                        THIẾT KẾ & THI CÔNG BẢNG HIỆU QUẢNG CÁO CHUYÊN NGHIỆP
                                    </h1>
                                    <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-100 leading-relaxed mb-3 md:mb-6 max-w-2xl">
                                        Chữ nổi Mica – Inox 304 – Mặt dựng Alu – Hộp đèn hút nổi. Thi công tận xưởng, thẩm mỹ sắc nét, bảo hành dài hạn.
                                    </p>
                                    <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                        <a href="#bao-gia-nhanh" class="inline-flex items-center justify-center px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-brand-primary hover:bg-brand-hover text-white text-[11px] md:text-sm font-bold uppercase shadow-lg transition-colors">
                                            Nhận báo giá ngay
                                        </a>
                                        <a href="#dich-vu-bang-hieu" class="inline-flex items-center justify-center px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] md:text-sm font-bold uppercase transition-colors">
                                            Xem mẫu bảng hiệu
                                        </a>
                                    </div>
                                </div>

                                <!-- Cột hình ảnh thực tế nằm gọn trong khung an toàn banner (Desktop/Tablet) -->
                                <div class="hidden md:grid md:w-[38%] grid-cols-2 gap-3 lg:gap-4 items-center">
                                    <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-square bg-white/10">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w800"
                                            alt="Chữ nổi mica vàng, viền inox vàng gương"
                                            onerror="handleDriveError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'Chu Noi Mica')"
                                            class="w-full h-full object-cover"
                                        >
                                    </div>
                                    <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-square bg-white/10 translate-y-4">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w800"
                                            alt="Chữ nổi inox vàng đồng 304"
                                            onerror="handleDriveError(this, '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy', 'Chu Noi Inox')"
                                            class="w-full h-full object-cover"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- BANNER 2 -->
                        <div class="banner-slide bg-gradient-to-br from-[#2B1218] via-[#6F1722] to-[#16243B]">
                            <div class="absolute inset-0 opacity-20 pointer-events-none" style="background-image: radial-gradient(circle at 20% 70%, #F59E0B 0%, transparent 55%);"></div>

                            <div class="banner-safe-zone">
                                <!-- Cột chữ nổi bật, cách xa viền -->
                                <div class="w-full md:w-[58%] flex flex-col justify-center text-left">
                                    <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-widest text-amber-300 mb-1.5 md:mb-3">
                                        XƯỞNG GIA CÔNG TRỰC TIẾP • 123 YÊN THẾ, ĐÀ NẴNG
                                    </p>
                                    <h2 class="text-[16px] sm:text-xl md:text-3xl lg:text-5xl font-extrabold text-white leading-snug md:leading-tight drop-shadow-md mb-2 md:mb-4">
                                        HỘP ĐÈN SIÊU SÁNG – ĐÈN LED MA TRẬN – NEON SIGN NGHỆ THUẬT
                                    </h2>
                                    <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-100 leading-relaxed mb-3 md:mb-6 max-w-2xl">
                                        Khảo sát tận nơi miễn phí tại Đà Nẵng. Thiết kế 3D chuẩn nhận diện thương hiệu cho Spa, Cafe, Shop & Doanh nghiệp.
                                    </p>
                                    <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                        <a href="#du-an-da-lam" class="inline-flex items-center justify-center px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-amber-500 hover:bg-amber-600 text-brand-dark text-[11px] md:text-sm font-extrabold uppercase shadow-lg transition-colors">
                                            Xem dự án đã làm
                                        </a>
                                        <a href="#bang-gia" class="inline-flex items-center justify-center px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] md:text-sm font-bold uppercase transition-colors">
                                            Xem bảng giá
                                        </a>
                                    </div>
                                </div>

                                <!-- Cột hình ảnh thực tế nằm gọn trong khung an toàn banner (Desktop/Tablet) -->
                                <div class="hidden md:grid md:w-[38%] grid-cols-2 gap-3 lg:gap-4 items-center">
                                    <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-square bg-white/10">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w800"
                                            alt="Thi công đèn Neon Sign LED"
                                            onerror="handleDriveError(this, '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z', 'Neon Sign LED')"
                                            class="w-full h-full object-cover"
                                        >
                                    </div>
                                    <div class="rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl aspect-square bg-white/10 translate-y-4">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8&sz=w800"
                                            alt="Hộp Đèn LED Vẫy"
                                            onerror="handleDriveError(this, '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8', 'Hop Den LED')"
                                            class="w-full h-full object-cover"
                                        >
                                    </div>
                                </div>
                            </div>
                        </div>

                    </div>
                </div>

                <!-- Nút điều hướng banner (đặt sát mép ngoài an toàn, không che chữ) -->
                <button type="button" onclick="prevSlide()" aria-label="Banner trước" class="hidden md:flex absolute left-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 rounded-full bg-black/35 hover:bg-brand-primary text-white items-center justify-center transition-colors">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
                </button>
                <button type="button" onclick="nextSlide()" aria-label="Banner tiếp theo" class="hidden md:flex absolute right-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 rounded-full bg-black/35 hover:bg-brand-primary text-white items-center justify-center transition-colors">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
                </button>

                <!-- Dấu chấm chuyển slide -->
                <div class="absolute bottom-2 md:bottom-3.5 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Slide 1" class="w-6 h-1.5 rounded-full bg-white transition-all"></button>
                    <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Slide 2" class="w-2.5 h-1.5 rounded-full bg-white/45 transition-all"></button>
                </div>
            </div>
        </section>

        <!-- KHU VỰC HIỂN THỊ KẾT QUẢ TÌM KIẾM (ẩn khi chưa tìm kiếm) -->
        <section id="searchResultSection" class="hidden site-container pb-6">
            <div class="bg-brand-light border border-gray-200 rounded-xl p-4">
                <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                    <h2 id="searchResultTitle" class="text-sm md:text-base font-bold text-brand-dark"></h2>
                    <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-brand-primary hover:underline">Xóa tìm kiếm &times;</button>
                </div>
                <div id="searchResultGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 md:gap-4"></div>
            </div>
        </section>

        <!-- =================================================================
             SECTION 2: DỊCH VỤ / LOẠI BẢNG HIỆU (CHUẨN FLATSOME UX BUILDER)
             Chia rõ 5 danh mục con, 2 cột trên mobile, 4 cột trên máy tính
             ================================================================= -->
        <section id="dich-vu-bang-hieu" class="site-container py-2 md:py-4 space-y-8 md:space-y-10">

            <!-- Danh mục 1: Bảng hiệu chữ nổi -->
            <div id="cat-chu-noi" class="scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2 class="flatsome-section-heading">Bảng hiệu chữ nổi</h2>
                    <a href="#bao-gia-nhanh" class="text-[11px] md:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Báo giá &rarr;</a>
                </div>
                <div id="grid-chu-noi" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 md:gap-4"></div>
            </div>

            <!-- Danh mục 2: Bảng hiệu hộp đèn -->
            <div id="cat-hop-den" class="scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2 class="flatsome-section-heading">Bảng hiệu hộp đèn</h2>
                    <a href="#bao-gia-nhanh" class="text-[11px] md:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Báo giá &rarr;</a>
                </div>
                <div id="grid-hop-den" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 md:gap-4"></div>
            </div>

            <!-- Danh mục 3: Bảng hiệu đèn LED & Điện tử -->
            <div id="cat-den-led" class="scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2 class="flatsome-section-heading">Bảng hiệu đèn LED & Điện tử</h2>
                    <a href="#bao-gia-nhanh" class="text-[11px] md:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Báo giá &rarr;</a>
                </div>
                <div id="grid-den-led" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-2.5 md:gap-4"></div>
            </div>

            <!-- Danh mục 4: Mặt dựng & Trang trí nội ngoại thất -->
            <div id="cat-mat-dung" class="scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2 class="flatsome-section-heading">Mặt dựng & Trang trí nội ngoại thất</h2>
                    <a href="#bao-gia-nhanh" class="text-[11px] md:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Báo giá &rarr;</a>
                </div>
                <div id="grid-mat-dung" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-3 gap-2.5 md:gap-4"></div>
            </div>

            <!-- Danh mục 5: Dịch vụ theo ngành nghề -->
            <div id="cat-nganh-nghe" class="scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2 class="flatsome-section-heading">Dịch vụ theo ngành nghề</h2>
                    <a href="#bao-gia-nhanh" class="text-[11px] md:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Báo giá &rarr;</a>
                </div>
                <div id="grid-nganh-nghe" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 md:gap-4"></div>
            </div>
        </section>

        <!-- =================================================================
             SECTION 3: DỰ ÁN ĐÃ LÀM (HÌNH ẢNH CÔNG TRÌNH THỰC TẾ)
             ================================================================= -->
        <section id="du-an-da-lam" class="bg-brand-light py-8 md:py-10 mt-6 border-y border-gray-200 scroll-mt-24">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2 class="flatsome-section-heading">DỰ ÁN ĐÃ LÀM</h2>
                    <a href="#bao-gia-nhanh" class="text-[11px] md:text-xs font-semibold text-brand-primary hover:underline whitespace-nowrap">Tư vấn công trình &rarr;</a>
                </div>
                <div id="grid-du-an" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 md:gap-4"></div>
            </div>
        </section>

        <!-- =================================================================
             SECTION 4: GIỚI THIỆU CÔNG TY TNHH CREATIVE ART (Flatsome 2 Cột)
             ================================================================= -->
        <section id="gioi-thieu" class="site-container py-8 md:py-12 scroll-mt-24">
            <div class="flatsome-section-title">
                <h2 class="flatsome-section-heading">GIỚI THIỆU CREATIVE ART</h2>
            </div>
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                <div class="lg:col-span-7 space-y-3.5 text-sm md:text-[15px] text-gray-700 leading-relaxed">
                    <h3 class="text-lg md:text-xl font-extrabold text-brand-dark">
                        CÔNG TY TNHH CREATIVE ART – Giải Pháp Bảng Hiệu Quảng Cáo Trọn Gói Tại Đà Nẵng
                    </h3>
                    <p>
                        Hoạt động từ năm 2018 với trụ sở xưởng sản xuất tại <strong>123 Yên Thế, An Khê, Đà Nẵng</strong> (MST: 0401930299), <strong>CÔNG TY TNHH CREATIVE ART</strong> chuyên tư vấn, thiết kế, gia công và lắp đặt bảng hiệu quảng cáo chuyên nghiệp cho cửa hàng, showroom, spa, quán cafe, nhà hàng và doanh nghiệp.
                    </p>
                    <p>
                        Với hệ thống máy cắt CNC, máy Laser Fiber hiện đại cùng đội ngũ thợ thi công giàu kinh nghiệm, chúng tôi trực tiếp sản xuất tại xưởng không qua trung gian — cam kết tiến độ nhanh, vật liệu chính hãng (Mica Đài Loan, Inox 304, Alu Alcorest, LED Hàn Quốc) và chế độ bảo hành tận tâm.
                    </p>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
                        <div class="bg-brand-light border border-gray-200 rounded-lg p-3 text-center">
                            <div class="text-lg md:text-xl font-extrabold text-brand-primary">8+ Năm</div>
                            <div class="text-[11px] text-gray-600 font-medium">Kinh nghiệm</div>
                        </div>
                        <div class="bg-brand-light border border-gray-200 rounded-lg p-3 text-center">
                            <div class="text-lg md:text-xl font-extrabold text-brand-primary">500+</div>
                            <div class="text-[11px] text-gray-600 font-medium">Công trình hoàn thiện</div>
                        </div>
                        <div class="bg-brand-light border border-gray-200 rounded-lg p-3 text-center">
                            <div class="text-lg md:text-xl font-extrabold text-brand-primary">100%</div>
                            <div class="text-[11px] text-gray-600 font-medium">Gia công tại xưởng</div>
                        </div>
                        <div class="bg-brand-light border border-gray-200 rounded-lg p-3 text-center">
                            <div class="text-lg md:text-xl font-extrabold text-brand-primary">24 Tháng</div>
                            <div class="text-[11px] text-gray-600 font-medium">Bảo hành kỹ thuật</div>
                        </div>
                    </div>
                </div>
                <div class="lg:col-span-5">
                    <div class="rounded-xl overflow-hidden border border-gray-200 shadow-sm bg-brand-light">
                        <img
                            src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w1000"
                            alt="Công trình thi công bởi CÔNG TY TNHH CREATIVE ART"
                            onerror="handleDriveError(this, '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6', 'CREATIVE ART DA NANG')"
                            class="w-full aspect-[16/10] object-cover"
                        >
                        <div class="p-3 bg-white text-xs text-gray-600 flex items-center justify-between">
                            <span class="font-semibold text-brand-dark">Xưởng Quảng Cáo Creative Art</span>
                            <span>123 Yên Thế, An Khê, Đà Nẵng</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =================================================================
             SECTION 5: BẢNG GIÁ THAM KHẢO (CHUẨN FLATSOME TABLE)
             ================================================================= -->
        <section id="bang-gia" class="bg-brand-light py-8 md:py-10 border-y border-gray-200 scroll-mt-24">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2 class="flatsome-section-heading">BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
                    <span class="text-[11px] md:text-xs text-gray-500">Đơn vị tính: VNĐ</span>
                </div>
                <div class="bg-white rounded-xl border border-gray-200 overflow-x-auto shadow-sm">
                    <table class="w-full text-left border-collapse text-xs md:text-sm min-w-[540px]">
                        <thead>
                            <tr class="bg-brand-dark text-white">
                                <th class="py-3 px-4 font-bold">Hạng mục bảng hiệu / Dịch vụ</th>
                                <th class="py-3 px-4 font-bold">Quy cách vật liệu</th>
                                <th class="py-3 px-4 font-bold text-right">Đơn giá tham khảo</th>
                                <th class="py-3 px-4 font-bold text-center">Thao tác</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-gray-200">
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-4 font-semibold text-brand-dark">Chữ nổi Mica (có đèn / không đèn)</td>
                                <td class="py-3 px-4 text-gray-600">Mica Đài Loan 2–3mm, chân nổi, LED module</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-primary">850.000đ – 1.450.000đ / m²</td>
                                <td class="py-3 px-4 text-center"><a href="#bao-gia-nhanh" class="inline-block px-3 py-1 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-hover">Báo giá</a></td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-4 font-semibold text-brand-dark">Chữ nổi Inox 304 (vàng gương, xước)</td>
                                <td class="py-3 px-4 text-gray-600">Inox 304 dày 1mm, uốn nổi CNC sắc nét</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-primary">2.600.000đ – 3.800.000đ / m²</td>
                                <td class="py-3 px-4 text-center"><a href="#bao-gia-nhanh" class="inline-block px-3 py-1 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-hover">Báo giá</a></td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-4 font-semibold text-brand-dark">Ốp mặt dựng Alu (Aluminium)</td>
                                <td class="py-3 px-4 text-gray-600">Khung sắt kẽm chống gỉ, tấm Alu Alcorest ngoài trời</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-primary">520.000đ – 750.000đ / m²</td>
                                <td class="py-3 px-4 text-center"><a href="#bao-gia-nhanh" class="inline-block px-3 py-1 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-hover">Báo giá</a></td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-4 font-semibold text-brand-dark">Hộp đèn bạt Hiflex / Hộp đèn hút nổi Mica</td>
                                <td class="py-3 px-4 text-gray-600">Khung sắt/nhôm định hình, đèn LED chiếu sáng đều</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-primary">480.000đ – 1.250.000đ / bộ</td>
                                <td class="py-3 px-4 text-center"><a href="#bao-gia-nhanh" class="inline-block px-3 py-1 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-hover">Báo giá</a></td>
                            </tr>
                            <tr class="hover:bg-gray-50">
                                <td class="py-3 px-4 font-semibold text-brand-dark">Đèn LED Ma Trận / Neon Sign LED</td>
                                <td class="py-3 px-4 text-gray-600">LED công suất cao, chống nước IP65, nguồn ổn định</td>
                                <td class="py-3 px-4 text-right font-bold text-brand-primary">1.150.000đ – 2.500.000đ / m²</td>
                                <td class="py-3 px-4 text-center"><a href="#bao-gia-nhanh" class="inline-block px-3 py-1 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-hover">Báo giá</a></td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <p class="text-[11px] md:text-xs text-gray-500 mt-2.5">* Lưu ý: Đơn giá thực tế phụ thuộc vào kích thước, độ cao lắp đặt và yêu cầu thiết kế cụ thể. Liên hệ Hotline 0903.579.691 để được khảo sát & báo giá chính xác nhất.</p>
            </div>
        </section>

        <!-- =================================================================
             SECTION 6: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC / BLOG FLATSOME)
             ================================================================= -->
        <section id="tin-tuc" class="site-container py-8 md:py-10 scroll-mt-24">
            <div class="flatsome-section-title">
                <h2 class="flatsome-section-heading">TIN TỨC & KIẾN THỨC BẢNG HIỆU</h2>
                <span class="text-[11px] md:text-xs text-gray-500">Cập nhật mới nhất</span>
            </div>
            <div id="blogGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 md:gap-4"></div>
        </section>

        <!-- =================================================================
             SECTION 7: FORM YÊU CẦU & BÁO GIÁ + GOOGLE MAP + FANPAGE NGOÀI TRANG CHỦ
             ================================================================= -->
        <section id="lien-he" class="bg-brand-light py-8 md:py-12 border-t border-gray-200 scroll-mt-24">
            <div class="site-container">
                <div class="flatsome-section-title">
                    <h2 class="flatsome-section-heading">YÊU CẦU BÁO GIÁ – BẢN ĐỒ – FANPAGE</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-6 items-stretch">

                    <!-- CỘT 1: Form yêu cầu và báo giá trang chủ -->
                    <div id="bao-gia-nhanh" class="lg:col-span-5 bg-white rounded-xl border border-gray-200 p-4 md:p-6 shadow-sm flex flex-col justify-between scroll-mt-28">
                        <div>
                            <h3 class="text-base md:text-lg font-extrabold text-brand-dark mb-1">Gửi Yêu Cầu Tư Vấn & Báo Giá</h3>
                            <p class="text-xs text-gray-500 mb-4">Để lại thông tin, đội ngũ Creative Art sẽ liên hệ khảo sát và gửi báo giá trong 15 phút.</p>

                            <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="space-y-3">
                                <div>
                                    <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-xs md:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                    <div>
                                        <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                        <input id="qPhone" type="tel" required placeholder="0903.xxx.xxx" class="w-full px-3 py-2 text-xs md:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                    </div>
                                    <div>
                                        <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Loại bảng hiệu</label>
                                        <select id="qService" class="w-full px-3 py-2 text-xs md:text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                            <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu)">Bảng hiệu chữ nổi (Mica / Inox / Alu)</option>
                                            <option value="Bảng hiệu hộp đèn / LED vẫy">Bảng hiệu hộp đèn / LED vẫy</option>
                                            <option value="Đèn LED Ma trận / Neon Sign">Đèn LED Ma trận / Neon Sign</option>
                                            <option value="Ốp mặt dựng Alu / CNC / Decal">Ốp mặt dựng Alu / CNC / Decal</option>
                                            <option value="Trọn gói Spa / Cafe / Shop / Công ty">Trọn gói Spa / Cafe / Shop / Công ty</option>
                                        </select>
                                    </div>
                                </div>
                                <div>
                                    <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Kích thước dự kiến & Yêu cầu chi tiết</label>
                                    <textarea id="qNote" rows="3" placeholder="Ví dụ: Bảng hiệu mặt tiền ngang 4m x cao 1.2m tại quận Thanh Khê, Đà Nẵng..." class="w-full px-3 py-2 text-xs md:text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                                </div>
                                <button type="submit" class="w-full py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-hover text-white font-bold text-xs md:text-sm uppercase tracking-wide shadow transition-colors">
                                    Gửi Yêu Cầu Báo Giá Miễn Phí
                                </button>
                            </form>
                        </div>
                        <div class="mt-4 pt-3 border-t border-gray-100 flex items-center justify-between text-xs text-gray-600">
                            <span>Hotline hỗ trợ 24/7:</span>
                            <a href="tel:0903579691" class="font-extrabold text-brand-primary text-sm hover:underline">0903.579.691</a>
                        </div>
                    </div>

                    <!-- CỘT 2: Bản đồ Google Map ngoài trang chủ (123 Yên Thế, An Khê, Đà Nẵng) -->
                    <div class="lg:col-span-4 bg-white rounded-xl border border-gray-200 p-4 shadow-sm flex flex-col">
                        <div class="mb-3">
                            <h3 class="text-sm md:text-base font-extrabold text-brand-dark">Bản Đồ Chỉ Đường Google Map</h3>
                            <p class="text-xs text-gray-500 mt-0.5">123 Yên Thế, An Khê, Đà Nẵng</p>
                        </div>
                        <div class="flex-1 min-h-[260px] rounded-lg overflow-hidden border border-gray-200 bg-gray-100">
                            <iframe
                                title="Bản đồ CÔNG TY TNHH CREATIVE ART - 123 Yên Thế, An Khê, Đà Nẵng"
                                src="https://maps.google.com/maps?q=123%20Y%C3%AAn%20Th%E1%BA%BF,%20An%20Kh%C3%AA,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[260px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen>
                            </iframe>
                        </div>
                        <a href="https://maps.google.com/?q=123+Yên+Thế,+An+Khê,+Đà+Nẵng" target="_blank" rel="noopener noreferrer" class="mt-3 inline-flex items-center justify-center gap-1.5 text-xs font-bold text-brand-dark bg-gray-100 hover:bg-gray-200 py-2 rounded-lg transition-colors">
                            <svg class="w-4 h-4 text-brand-primary" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5a2.5 2.5 0 110-5 2.5 2.5 0 010 5z"/></svg>
                            Mở lớn trên Google Maps
                        </a>
                    </div>

                    <!-- CỘT 3: Fanpage Facebook ngoài trang chủ -->
                    <div class="lg:col-span-3 bg-white rounded-xl border border-gray-200 p-4 shadow-sm flex flex-col justify-between">
                        <div>
                            <h3 class="text-sm md:text-base font-extrabold text-brand-dark mb-3">Kết Nối Fanpage Facebook</h3>
                            <!-- Khung mô phỏng chuẩn Facebook Page Plugin hoạt động ổn định 100% -->
                            <div class="rounded-lg overflow-hidden border border-gray-200 bg-white">
                                <div class="relative h-28 bg-gradient-to-r from-brand-dark to-brand-primary p-3 flex items-end">
                                    <img
                                        src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w600"
                                        alt="Ảnh bìa Fanpage Creative Art"
                                        onerror="handleDriveError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'Creative Art')"
                                        class="absolute inset-0 w-full h-full object-cover opacity-35"
                                    >
                                    <div class="relative z-10 flex items-center gap-2.5">
                                        <img
                                            src="https://drive.google.com/thumbnail?id=1jUKtcSAefQNcltp90PjLmi7gLwvf-A_V&sz=w256"
                                            alt="Avatar Fanpage Creative Art"
                                            onerror="handleDriveError(this, '1jUKtcSAefQNcltp90PjLmi7gLwvf-A_V', 'CA')"
                                            class="w-12 h-12 rounded-md border-2 border-white bg-white object-contain shadow shrink-0"
                                        >
                                        <div class="text-white leading-tight">
                                            <div class="text-xs font-extrabold drop-shadow">Quảng Cáo Creative Art Đà Nẵng</div>
                                            <div class="text-[11px] text-white/90 mt-0.5">5.8K người theo dõi</div>
                                        </div>
                                    </div>
                                </div>
                                <div class="p-3 bg-gray-50 flex items-center justify-between gap-2 border-b border-gray-200">
                                    <a href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20Creative%20Art%20%C4%90%C3%A0%20N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="flex-1 inline-flex items-center justify-center gap-1.5 px-2.5 py-1.5 rounded bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold transition-colors">
                                        <svg class="w-3.5 h-3.5 fill-current" viewBox="0 0 24 24"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
                                        Theo dõi Trang
                                    </a>
                                    <a href="https://zalo.me/0903579691" target="_blank" rel="noopener noreferrer" class="px-2.5 py-1.5 rounded bg-white border border-gray-300 hover:bg-gray-100 text-gray-700 text-xs font-semibold transition-colors">
                                        Nhắn tin
                                    </a>
                                </div>
                                <!-- Bài đăng thực tế nổi bật trên Fanpage -->
                                <div class="p-3 space-y-2 text-[11.5px] text-gray-600">
                                    <p class="leading-relaxed">
                                        <strong class="text-brand-dark">Quảng Cáo Creative Art:</strong> Hoàn thiện thi công bảng hiệu chữ nổi Mica viền Inox vàng gương &amp; hộp đèn LED vẫy tại Đà Nẵng. Liên hệ <strong>0903.579.691</strong> nhận ưu đãi thiết kế 3D!
                                    </p>
                                    <div class="grid grid-cols-3 gap-1.5 pt-1">
                                        <img src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w300" alt="Công trình 1" onerror="handleDriveError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', '1')" class="w-full aspect-square object-cover rounded">
                                        <img src="https://drive.google.com/thumbnail?id=1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb&sz=w300" alt="Công trình 2" onerror="handleDriveError(this, '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb', '2')" class="w-full aspect-square object-cover rounded">
                                        <img src="https://drive.google.com/thumbnail?id=1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e&sz=w300" alt="Công trình 3" onerror="handleDriveError(this, '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e', '3')" class="w-full aspect-square object-cover rounded">
                                    </div>
                                </div>
                            </div>
                        </div>
                        <p class="text-[11px] text-gray-500 mt-3 text-center">Cập nhật hình ảnh công trình thi công mỗi ngày</p>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- =====================================================================
         FOOTER CHUẨN FLATSOME (3 CỘT ĐƠN GIẢN, DỄ DỰNG LẠI TRÊN UX BUILDER)
         ===================================================================== -->
    <footer class="bg-brand-dark text-gray-300 pt-10 pb-6 w-full">
        <div class="site-container">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 pb-8 border-b border-white/10">
                <!-- Cột 1: Thông tin doanh nghiệp -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://drive.google.com/thumbnail?id=1jUKtcSAefQNcltp90PjLmi7gLwvf-A_V&sz=w300"
                            alt="Logo CÔNG TY TNHH CREATIVE ART"
                            onerror="handleDriveError(this, '1jUKtcSAefQNcltp90PjLmi7gLwvf-A_V', 'CREATIVE ART')"
                            class="h-10 w-auto bg-white p-1 rounded object-contain"
                        >
                        <div>
                            <div class="text-sm font-extrabold text-white">CÔNG TY TNHH CREATIVE ART</div>
                            <div class="text-xs text-amber-400">creativeart.com</div>
                        </div>
                    </div>
                    <p class="text-xs leading-relaxed text-gray-300">
                        Đơn vị thiết kế, gia công và thi công bảng hiệu quảng cáo, chữ nổi Mica/Inox, mặt dựng Alu, hộp đèn, đèn LED &amp; Neon Sign uy tín hàng đầu tại Đà Nẵng.
                    </p>
                    <ul class="space-y-1.5 text-xs">
                        <li><strong class="text-white">Địa chỉ:</strong> 123 Yên Thế, An Khê, Đà Nẵng</li>
                        <li><strong class="text-white">Hotline / Zalo:</strong> <a href="tel:0903579691" class="text-amber-400 font-bold hover:underline">0903.579.691</a></li>
                        <li><strong class="text-white">Website:</strong> creativeart.com</li>
                    </ul>
                </div>

                <!-- Cột 2: Danh mục dịch vụ -->
                <div>
                    <h4 class="text-xs font-extrabold uppercase text-white tracking-wider mb-3 pb-2 border-b border-white/15">Dịch Vụ Bảng Hiệu</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#cat-chu-noi" class="hover:text-amber-400 transition-colors">Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)</a></li>
                        <li><a href="#cat-hop-den" class="hover:text-amber-400 transition-colors">Bảng hiệu hộp đèn (Hiflex, Hút nổi, Siêu mỏng, LED vẫy)</a></li>
                        <li><a href="#cat-den-led" class="hover:text-amber-400 transition-colors">Bảng hiệu đèn LED ma trận, Neon Sign, Màn hình LED</a></li>
                        <li><a href="#cat-mat-dung" class="hover:text-amber-400 transition-colors">Ốp mặt dựng Alu, Vách ngăn CNC, Tranh 3D</a></li>
                        <li><a href="#cat-nganh-nghe" class="hover:text-amber-400 transition-colors">Bảng hiệu Spa, Cafe, Shop thời trang, Công ty</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Liên kết nhanh & Cam kết -->
                <div>
                    <h4 class="text-xs font-extrabold uppercase text-white tracking-wider mb-3 pb-2 border-b border-white/15">Thông Tin Hỗ Trợ</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#gioi-thieu" class="hover:text-amber-400 transition-colors">Giới thiệu Creative Art</a></li>
                        <li><a href="#du-an-da-lam" class="hover:text-amber-400 transition-colors">Dự án đã thi công thực tế</a></li>
                        <li><a href="#bang-gia" class="hover:text-amber-400 transition-colors">Bảng giá thi công bảng hiệu</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-400 transition-colors">Tin tức &amp; Kinh nghiệm làm bảng hiệu</a></li>
                        <li><a href="#bao-gia-nhanh" class="hover:text-amber-400 transition-colors">Gửi yêu cầu khảo sát &amp; báo giá</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-400">
                <p>&copy; 2026 <strong class="text-white">CÔNG TY TNHH CREATIVE ART</strong> (creativeart.com). All rights reserved.</p>
                <p>123 Yên Thế, An Khê, Đà Nẵng • Hotline: 0903.579.691</p>
            </div>
        </div>
    </footer>

    <!-- =====================================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         - Máy tính: Cụm nút nổi gọn đẹp bên phải dưới màn hình
         - Điện thoại: Thanh liên hệ cố định dưới đáy màn hình dễ bấm
         ===================================================================== -->
    <!-- Cụm nút nổi trên Máy tính (Desktop) -->
    <div class="hidden md:flex fixed right-4 bottom-5 z-40 flex-col items-end gap-2.5">
        <!-- Zalo -->
        <a href="https://zalo.me/0903579691" target="_blank" rel="noopener noreferrer" class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white px-3.5 py-2.5 rounded-full shadow-lg transition-all">
            <span class="text-xs font-extrabold tracking-wide">Zalo 0903.579.691</span>
            <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] flex items-center justify-center font-black text-[11px]">Z</span>
        </a>
        <!-- Facebook -->
        <a href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20Creative%20Art%20%C4%90%C3%A0%20N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white px-3.5 py-2.5 rounded-full shadow-lg transition-all">
            <span class="text-xs font-bold">Facebook Fanpage</span>
            <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
        </a>
        <!-- Hotline -->
        <a href="tel:0903579691" class="hotline-pulse flex items-center gap-2 bg-brand-primary hover:bg-brand-hover text-white px-4 py-2.5 rounded-full shadow-xl transition-all">
            <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M6.62 10.79a15.05 15.05 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24c1.12.37 2.33.57 3.58.57a1 1 0 011 1V20a1 1 0 01-1 1C10.61 21 3 13.39 3 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.25.2 2.46.57 3.58a1 1 0 01-.25 1.01l-2.2 2.2z"/></svg>
            <span class="text-xs font-extrabold tracking-wide">Hotline: 0903.579.691</span>
        </a>
    </div>

    <!-- Thanh liên hệ nổi cố định trên Điện thoại (Mobile) -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-gray-200 shadow-[0_-4px_12px_rgba(0,0,0,0.08)] grid grid-cols-3 gap-1.5 p-1.5 w-full">
        <a href="tel:0903579691" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-brand-primary text-white text-xs font-extrabold">
            <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24"><path d="M6.62 10.79a15.05 15.05 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24c1.12.37 2.33.57 3.58.57a1 1 0 011 1V20a1 1 0 01-1 1C10.61 21 3 13.39 3 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.25.2 2.46.57 3.58a1 1 0 01-.25 1.01l-2.2 2.2z"/></svg>
            <span>Hotline</span>
        </a>
        <a href="https://zalo.me/0903579691" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#0068FF] text-white text-xs font-extrabold">
            <span class="w-4 h-4 rounded-full bg-white text-[#0068FF] flex items-center justify-center text-[10px] font-black shrink-0">Z</span>
            <span>Chat Zalo</span>
        </a>
        <a href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20Creative%20Art%20%C4%90%C3%A0%20N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#1877F2] text-white text-xs font-extrabold">
            <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
            <span>Facebook</span>
        </a>
    </div>

    <!-- =====================================================================
         MOBILE DRAWER MENU (Danh mục chuẩn đẹp trên điện thoại)
         ===================================================================== -->
    <div id="mobileMenuOverlay" class="fixed inset-0 z-50 hidden">
        <div onclick="toggleMobileMenu(false)" class="absolute inset-0 bg-black/50 backdrop-blur-[1px]"></div>
        <div class="relative w-[84%] max-w-[320px] h-full bg-white shadow-2xl flex flex-col overflow-y-auto">
            <div class="flex items-center justify-between p-4 border-b border-gray-200 bg-brand-dark text-white">
                <span class="text-sm font-extrabold uppercase tracking-wide">Danh Mục Trang Web</span>
                <button type="button" onclick="toggleMobileMenu(false)" aria-label="Đóng menu" class="p-1.5 rounded hover:bg-white/10">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
                </button>
            </div>
            <ul class="divide-y divide-gray-100 text-xs font-bold uppercase text-brand-dark">
                <li><a href="#trang-chu" onclick="toggleMobileMenu(false)" class="block px-4 py-3.5 hover:bg-gray-50">TRANG CHỦ</a></li>
                <li><a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block px-4 py-3.5 hover:bg-gray-50">GIỚI THIỆU</a></li>
                <li>
                    <button type="button" onclick="toggleSubMenu('mobSubDichVu')" class="w-full flex items-center justify-between px-4 py-3.5 hover:bg-gray-50 uppercase">
                        <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                    </button>
                    <div id="mobSubDichVu" class="bg-gray-50 px-5 py-2 space-y-2 text-[12px] font-medium normal-case text-gray-700">
                        <a href="#cat-chu-noi" onclick="toggleMobileMenu(false)" class="block py-1 hover:text-brand-primary font-semibold">• Bảng hiệu chữ nổi</a>
                        <a href="#cat-hop-den" onclick="toggleMobileMenu(false)" class="block py-1 hover:text-brand-primary font-semibold">• Bảng hiệu hộp đèn</a>
                        <a href="#cat-den-led" onclick="toggleMobileMenu(false)" class="block py-1 hover:text-brand-primary font-semibold">• Bảng hiệu đèn LED &amp; Điện tử</a>
                        <a href="#cat-mat-dung" onclick="toggleMobileMenu(false)" class="block py-1 hover:text-brand-primary font-semibold">• Mặt dựng &amp; Trang trí nội ngoại thất</a>
                        <a href="#cat-nganh-nghe" onclick="toggleMobileMenu(false)" class="block py-1 hover:text-brand-primary font-semibold">• Dịch vụ theo ngành nghề</a>
                    </div>
                </li>
                <li>
                    <button type="button" onclick="toggleSubMenu('mobSubDuAn')" class="w-full flex items-center justify-between px-4 py-3.5 hover:bg-gray-50 uppercase">
                        <span>DỰ ÁN ĐÃ LÀM</span>
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                    </button>
                    <div id="mobSubDuAn" class="hidden bg-gray-50 px-5 py-2 space-y-2 text-[12px] font-medium normal-case text-gray-700">
                        <a href="#du-an-da-lam" onclick="toggleMobileMenu(false)" class="block py-1 hover:text-brand-primary">• Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                        <a href="#du-an-da-lam" onclick="toggleMobileMenu(false)" class="block py-1 hover:text-brand-primary">• Hộp đèn / LED vẫy</a>
                        <a href="#du-an-da-lam" onclick="toggleMobileMenu(false)" class="block py-1 hover:text-brand-primary">• Backdrop lễ tân / Văn phòng</a>
                        <a href="#du-an-da-lam" onclick="toggleMobileMenu(false)" class="block py-1 hover:text-brand-primary">• Chữ nổi nghệ thuật / Neon Sign</a>
                    </div>
                </li>
                <li><a href="#bang-gia" onclick="toggleMobileMenu(false)" class="block px-4 py-3.5 hover:bg-gray-50">BẢNG GIÁ</a></li>
                <li><a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-4 py-3.5 hover:bg-gray-50">TIN TỨC</a></li>
                <li><a href="#lien-he" onclick="toggleMobileMenu(false)" class="block px-4 py-3.5 hover:bg-gray-50">LIÊN HỆ</a></li>
            </ul>
            <div class="mt-auto p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
                <div class="font-bold text-brand-dark">CÔNG TY TNHH CREATIVE ART</div>
                <div>123 Yên Thế, An Khê, Đà Nẵng</div>
                <div>Hotline: <strong class="text-brand-primary">0903.579.691</strong></div>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         CART DRAWER (Giỏ hàng chuẩn Flatsome)
         ===================================================================== -->
    <div id="cartOverlay" class="fixed inset-0 z-50 hidden">
        <div onclick="toggleCart(false)" class="absolute inset-0 bg-black/50"></div>
        <div class="absolute right-0 top-0 bottom-0 w-[90%] max-w-[380px] bg-white shadow-2xl flex flex-col">
            <div class="flex items-center justify-between p-4 border-b border-gray-200 bg-brand-dark text-white">
                <h3 class="text-sm font-extrabold uppercase">Giỏ Hàng / Danh Sách Báo Giá</h3>
                <button type="button" onclick="toggleCart(false)" aria-label="Đóng giỏ hàng" class="p-1.5 rounded hover:bg-white/10">&times;</button>
            </div>
            <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
            <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
                <div class="flex items-center justify-between text-sm font-bold">
                    <span>Tạm tính:</span>
                    <span id="cartTotalText" class="text-brand-primary text-base">0₫</span>
                </div>
                <button type="button" onclick="checkoutFromCart()" class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-hover text-white font-bold text-xs uppercase transition-colors">
                    Gửi Đơn Yêu Cầu Báo Giá
                </button>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT
         ===================================================================== -->
    <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 md:p-6">
        <div onclick="closeDetailModal()" class="absolute inset-0 bg-black/60"></div>
        <div class="relative z-10 bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl border border-gray-200">
            <button type="button" onclick="closeDetailModal()" aria-label="Đóng" class="absolute top-3 right-3 z-20 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand-primary hover:text-white flex items-center justify-center font-bold text-lg transition-colors">&times;</button>
            <div id="detailModalBody" class="p-4 md:p-6"></div>
        </div>
    </div>

    <!-- TOAST THÔNG BÁO (KHÔNG DÙNG alert()) -->
    <div id="toastBox" class="fixed top-20 right-4 z-50 hidden max-w-xs bg-brand-dark text-white text-xs md:text-sm font-medium px-4 py-3 rounded-lg shadow-xl border-l-4 border-amber-400"></div>

    <!-- =====================================================================
         JAVASCRIPT: DỮ LIỆU SẢN PHẨM THỰC TẾ, SLIDER 3 GIÂY, GIỎ HÀNG & TÌM KIẾM
         ===================================================================== -->
    <script>
        /* Hàm tạo link ảnh trực tiếp từ Google Drive kèm cơ chế fallback an toàn */
        function getDriveImage(fileId, size = 800) {
            return `https://drive.google.com/thumbnail?id=${fileId}&sz=w${size}`;
        }

        function handleDriveError(img, fileId, fallbackText) {
            const step = parseInt(img.dataset.errStep || '0', 10);
            if (step === 0) {
                img.dataset.errStep = '1';
                img.src = `https://lh3.googleusercontent.com/d/${fileId}=s800`;
            } else if (step === 1) {
                img.dataset.errStep = '2';
                img.src = `https://placehold.co/600x600/16243B/F59E0B?text=${encodeURIComponent(fallbackText || 'CREATIVE ART')}`;
            }
        }

        /* Định dạng tiền tệ VNĐ chuẩn Flatsome WooCommerce */
        function formatVND(amount) {
            return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
        }

        /* ==============================================================
           DỮ LIỆU TOÀN BỘ SẢN PHẨM & DỰ ÁN THEO ĐÚNG DANH MỤC VÀ ẢNH GOOGLE DRIVE
           ============================================================== */
        const catalogData = [
            // 1. Bảng hiệu chữ nổi
            {
                id: 'sp-01',
                group: 'chu-noi',
                categoryLabel: 'Chữ nổi Mica (có đèn / không đèn)',
                name: 'Chữ nổi mica vàng, viền inox vàng gương',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                oldPrice: 1650000,
                price: 1390000,
                discount: 16,
                unit: '/ m²',
                desc: 'Mặt chữ Mica Đài Loan màu vàng xuyên sáng sắc nét, uốn viền Inox 304 vàng gương sang trọng, tích hợp LED module siêu sáng tiết kiệm điện.'
            },
            {
                id: 'sp-02',
                group: 'chu-noi',
                categoryLabel: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                name: 'Chữ nổi inox vàng đồng 304',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                oldPrice: 3400000,
                price: 2890000,
                discount: 15,
                unit: '/ m²',
                desc: 'Gia công từ tấm Inox 304 vàng đồng cao cấp chống gỉ sét ngoài trời, cắt Laser Fiber chuẩn xác, phù hợp bảng hiệu công ty, khách sạn, showroom.'
            },
            {
                id: 'sp-03',
                group: 'chu-noi',
                categoryLabel: 'Chữ nổi Tôn sơn tĩnh điện',
                name: 'Chữ Tôn Sơn Tĩnh Điện',
                driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                oldPrice: 1350000,
                price: 1120000,
                discount: 17,
                unit: '/ m²',
                desc: 'Chữ nổi Tôn (Tole) dày 1–1.2mm hàn chân chắc chắn, phủ sơn tĩnh điện bền màu chịu thời tiết khắc nghiệt, lý tưởng cho bộ chữ khổ lớn trên tòa nhà.'
            },
            {
                id: 'sp-04',
                group: 'chu-noi',
                categoryLabel: 'Chữ nổi Alu',
                name: 'Chữ nổi Alu',
                driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                oldPrice: 1100000,
                price: 890000,
                discount: 19,
                unit: '/ m²',
                desc: 'Chữ nổi cắt từ tấm Aluminium chống ăn mòn, trọng lượng nhẹ, độ bền cao, đa dạng màu sắc (vàng gương, bạc xước, đỏ, đen) với chi phí tối ưu.'
            },

            // 2. Bảng hiệu hộp đèn
            {
                id: 'sp-05',
                group: 'hop-den',
                categoryLabel: 'Hộp đèn bạt Hiflex / bạt 3M',
                name: 'Hộp đèn in bạt Hiflex',
                driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                oldPrice: 650000,
                price: 520000,
                discount: 20,
                unit: '/ m²',
                desc: 'Khung sắt hộp mạ kẽm chắc chắn, căng bạt Hiflex hoặc bạt 3M xuyên sáng in UV độ phân giải cao, chiếu sáng đều rực rỡ cả ban đêm.'
            },
            {
                id: 'sp-06',
                group: 'hop-den',
                categoryLabel: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                oldPrice: 1450000,
                price: 1190000,
                discount: 18,
                unit: '/ bộ',
                desc: 'Mặt Mica Đài Loan ép nhiệt hút nổi 3D 2 mặt kích thước 40x60cm, khung nhôm định hình sơn tĩnh điện, in UV trực tiếp hoặc dán decal sắc nét.'
            },
            {
                id: 'sp-07',
                group: 'hop-den',
                categoryLabel: 'Hộp đèn siêu mỏng (tranh điện)',
                name: 'Hộp đèn siêu mỏng',
                driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                oldPrice: 1200000,
                price: 980000,
                discount: 18,
                unit: '/ bộ',
                desc: 'Tranh điện nắp hít / nắp bật độ dày chỉ 1.5–2cm, tấm dẫn sáng công nghệ mới, dễ dàng thay đổi hình ảnh menu, poster quảng cáo trong nhà.'
            },
            {
                id: 'sp-08',
                group: 'hop-den',
                categoryLabel: 'Hộp đèn LED vẫy',
                name: 'Hộp Đèn LED Vẫy',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                oldPrice: 1600000,
                price: 1320000,
                discount: 18,
                unit: '/ bộ',
                desc: 'Biển LED vẫy 2 mặt thu hút ánh nhìn người đi đường từ hai chiều, hiệu ứng nhấp nháy nổi bật, tiết kiệm điện năng và chống nước tốt.'
            },

            // 3. Bảng hiệu đèn LED & Điện tử
            {
                id: 'sp-09',
                group: 'den-led',
                categoryLabel: 'Bảng hiệu LED ma trận (chạy chữ)',
                name: 'Biển LED ma trận',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                oldPrice: 2800000,
                price: 2350000,
                discount: 16,
                unit: '/ m²',
                desc: 'Module LED P10 đơn sắc hoặc Full Color, lập trình thay đổi nội dung chạy chữ linh hoạt qua điện thoại/Wifi, độ sáng cực cao ngoài trời.'
            },
            {
                id: 'sp-10',
                group: 'den-led',
                categoryLabel: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                name: 'Thi công đèn Neon Sign LED',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                oldPrice: 1500000,
                price: 1250000,
                discount: 17,
                unit: '/ bộ',
                desc: 'Uốn chữ nghệ thuật bằng dây LED Neon Silicon dẻo an toàn nguồn 12V, không nóng, chống vỡ, màu sắc rực rỡ cho quán cafe, bar, studio, shop.'
            },
            {
                id: 'sp-11',
                group: 'den-led',
                categoryLabel: 'Màn hình LED quảng cáo',
                name: 'Màn hình LED quảng cáo',
                driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                oldPrice: 16500000,
                price: 14200000,
                discount: 14,
                unit: '/ m²',
                desc: 'Thi công màn hình LED P2.5, P3, P4, P5 trong nhà và ngoài trời trình chiếu video sắc nét, tần số quét cao, chuyên cho hội trường và mặt tiền lớn.'
            },

            // 4. Mặt dựng & Trang trí nội ngoại thất
            {
                id: 'sp-12',
                group: 'mat-dung',
                categoryLabel: 'Ốp mặt dựng Alu (Aluminium)',
                name: 'thi công tấm ALu',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                oldPrice: 680000,
                price: 560000,
                discount: 18,
                unit: '/ m²',
                desc: 'Thi công ốp mặt dựng Aluminium ngoài trời & trong nhà bằng hệ khung sắt mạ kẽm chuẩn kỹ thuật, phay rãnh gấp góc thẩm mỹ, chống thấm nước.'
            },
            {
                id: 'sp-13',
                group: 'mat-dung',
                categoryLabel: 'Vách ngăn CNC / Cắt khắc Laser',
                name: 'Vách ngăn CNC',
                driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                oldPrice: 1400000,
                price: 1150000,
                discount: 18,
                unit: '/ m²',
                desc: 'Cắt khắc hoa văn vách ngăn CNC chính xác trên tấm nhựa Pima, gỗ MDF chống ẩm, Alu hoặc kim loại, tạo điểm nhấn sang trọng cho nội thất.'
            },
            {
                id: 'sp-14',
                group: 'mat-dung',
                categoryLabel: 'Tranh dán tường, decal kính văn phòng',
                name: 'Tranh Dán Tường 3D',
                driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                oldPrice: 320000,
                price: 250000,
                discount: 22,
                unit: '/ m²',
                desc: 'In UV tranh dán tường 3D vải lụa cao cấp và thi công decal mờ cắt logo kính văn phòng sắc nét, bền màu, dễ vệ sinh.'
            },

            // 5. Dịch vụ theo ngành nghề
            {
                id: 'sp-15',
                group: 'nganh-nghe',
                categoryLabel: 'Bảng hiệu Spa / Thẩm mỹ viện',
                name: 'Bảng Quảng Cáo Spa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                oldPrice: 9500000,
                price: 7900000,
                discount: 17,
                unit: '/ gói',
                desc: 'Thiết kế & thi công trọn gói bảng hiệu mặt tiền Spa, Thẩm mỹ viện phong cách sang trọng kết hợp mặt dựng Alu, chữ nổi Inox vàng gương & đèn hắt sáng.'
            },
            {
                id: 'sp-16',
                group: 'nganh-nghe',
                categoryLabel: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                name: 'Bảng hiệu Quán Cafe',
                driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                oldPrice: 7200000,
                price: 5950000,
                discount: 17,
                unit: '/ gói',
                desc: 'Bảng hiệu quán Cafe, Trà sữa, Nhà hàng thiết kế sáng tạo ấn tượng, kết hợp lam sóng, chữ nổi đèn LED và hộp đèn hút nổi thu hút khách hàng.'
            },
            {
                id: 'sp-17',
                group: 'nganh-nghe',
                categoryLabel: 'Bảng hiệu Shop thời trang / Showroom',
                name: 'Bảng hiệu Shop thời trang',
                driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                oldPrice: 8400000,
                price: 6990000,
                discount: 17,
                unit: '/ gói',
                desc: 'Thi công bảng hiệu Shop thời trang, Showroom hiện đại, làm nổi bật phong cách thương hiệu với chữ nổi phát sáng và hệ đèn pha rọi chuyên dụng.'
            },
            {
                id: 'sp-18',
                group: 'nganh-nghe',
                categoryLabel: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                name: 'Bảng hiệu Công ty',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                oldPrice: 5500000,
                price: 4650000,
                discount: 15,
                unit: '/ gói',
                desc: 'Làm bảng tên công ty Mica/Inox ăn mòn, bảng hiệu tòa nhà, bảng chỉ dẫn nhà xưởng chuẩn quy định pháp lý và đồng bộ bộ nhận diện doanh nghiệp.'
            },

            // 6. DỰ ÁN ĐÃ LÀM
            {
                id: 'da-01',
                group: 'du-an',
                categoryLabel: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                oldPrice: 12500000,
                price: 10800000,
                discount: 14,
                unit: '/ công trình',
                desc: 'Dự án thi công trọn gói bảng hiệu mặt tiền & ốp mặt dựng Alu kết hợp chữ nổi đèn LED nổi bật cho Quán sữa chua cô Tây tại Đà Nẵng.'
            },
            {
                id: 'da-02',
                group: 'du-an',
                categoryLabel: 'Hộp đèn / LED vẫy',
                name: 'văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                oldPrice: 9800000,
                price: 8400000,
                discount: 14,
                unit: '/ công trình',
                desc: 'Thi công hệ thống bảng hiệu hộp đèn & LED vẫy tiêu chuẩn doanh nghiệp cho văn phòng bảo hiểm nhân thọ Hàn Quốc, ánh sáng đồng đều, chuẩn màu thương hiệu.'
            },
            {
                id: 'da-03',
                group: 'du-an',
                categoryLabel: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                oldPrice: 8900000,
                price: 7500000,
                discount: 16,
                unit: '/ công trình',
                desc: 'Thiết kế và thi công vách Backdrop quầy lễ tân văn phòng chuyên nghiệp gắn logo chữ nổi Inox/Mica sáng chân sang trọng.'
            },
            {
                id: 'da-04',
                group: 'du-an',
                categoryLabel: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                oldPrice: 6400000,
                price: 5300000,
                discount: 17,
                unit: '/ công trình',
                desc: 'Gia công & lắp đặt bộ chữ nổi nghệ thuật kết hợp đèn Neon Sign ấn tượng, tạo không gian check-in cực thu hút cho cửa hàng.'
            }
        ];

        /* Dữ liệu bài viết tin tức trang chủ */
        const blogPosts = [
            {
                id: 'bv-1',
                title: 'Nên Chọn Chữ Nổi Mica Hay Chữ Nổi Inox Khi Làm Bảng Hiệu Mặt Tiền?',
                date: '18/12/2026',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                excerpt: 'So sánh chi tiết độ bền, tính thẩm mỹ, khả năng phát sáng ban đêm và chi phí giữa chữ nổi Mica Đài Loan và Inox 304.',
                content: 'Khi thi công bảng hiệu mặt tiền tại khu vực khí hậu nắng gió như Đà Nẵng, chữ nổi Mica nổi bật nhờ khả năng xuyên sáng rực rỡ vào ban đêm và màu sắc đa dạng. Trong khi đó, chữ nổi Inox 304 mang lại vẻ sang trọng, bền bỉ vượt thời gian không lo phai màu. Giải pháp được ưa chuộng nhất hiện nay tại Creative Art là kết hợp mặt Mica kết hợp viền Inox vàng gương — vừa đẳng cấp ban ngày vừa nổi bật ban đêm.'
            },
            {
                id: 'bv-2',
                title: 'Kinh Nghiệm Chọn Hộp Đèn Hút Nổi Mica & Biển LED Vẫy Thu Hút Khách',
                date: '12/12/2026',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                excerpt: 'Kích thước hộp đèn hút nổi chuẩn 40x60cm, 60x60cm và cách bố trí góc nhìn giúp tăng 2 lần lượt khách ghé cửa hàng.',
                content: 'Hộp đèn hút nổi Mica và hộp đèn LED vẫy đóng vai trò như "nhân viên tiếp thị 24/7" cho các tuyến phố đông đúc. Để đạt hiệu quả tối đa, bạn nên đặt hộp đèn vuông góc với hướng di chuyển, chọn độ cao từ 2.5m – 3m không bị tán cây che khuất, sử dụng nguồn LED chống nước IP65 để đảm bảo tuổi thọ lâu dài.'
            },
            {
                id: 'bv-3',
                title: 'Quy Trình Ốp Mặt Dựng Alu Chuẩn Kỹ Thuật Không Bong Tróc Tại Đà Nẵng',
                date: '05/12/2026',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Những tiêu chuẩn về khung sắt mạ kẽm, độ dày nhôm tấm Alu ngoài trời và kỹ thuật bắn keo Silicone chống thấm.',
                content: 'Mặt dựng Alu đẹp phải có bề mặt phẳng tuyệt đối, đường ron thẳng đều và không bị phồng rộp dưới nắng nóng miền Trung. Tại CÔNG TY TNHH CREATIVE ART, chúng tôi luôn sử dụng sắt hộp mạ kẽm dày từ 1.2mm, tấm Alu ngoài trời PVDF chuyên dụng và thi công gấp cạnh cẩn thận giúp công trình bền đẹp trên 7–10 năm.'
            },
            {
                id: 'bv-4',
                title: 'Xu Hướng Trang Trí Đèn LED Neon Sign Cho Quán Cafe & Shop Thời Trang',
                date: '28/11/2026',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                excerpt: 'Cách phối màu ánh sáng Neon Sign Silicon 12V tạo góc check-in ấn tượng, tiết kiệm điện và an toàn tuyệt đối.',
                content: 'Thay vì ống thủy tinh truyền thống dễ vỡ và tiêu hao điện năng, đèn LED Neon Sign thế hệ mới dùng ống Silicon dẻo kết hợp nền Mica trong suốt cắt CNC theo hình chữ. Ánh sáng êm dịu, dễ lắp đặt và có thể tạo hình logo, slogan độc quyền theo phong cách riêng của từng quán.'
            }
        ];

        /* ==============================================================
           RENDER THẺ SẢN PHẨM CHUẨN FLATSOME (2 CỘT MOBILE - 4 CỘT DESKTOP)
           ============================================================== */
        function createProductCardHTML(item) {
            return `
                <article class="flatsome-card group">
                    <div class="flatsome-card-img-wrap cursor-pointer" onclick="openProductDetail('${item.id}')">
                        <span class="flatsome-sale-badge">-${item.discount}%</span>
                        <img
                            src="${getDriveImage(item.driveId, 700)}"
                            alt="${item.name}"
                            loading="lazy"
                            onerror="handleDriveError(this, '${item.driveId}', '${item.name}')"
                            class="flatsome-card-img"
                        >
                    </div>
                    <div class="p-2.5 md:p-3 flex flex-col flex-1 justify-between">
                        <div>
                            <div class="text-[10px] uppercase tracking-wide text-gray-400 font-medium leading-tight mb-1 break-words">
                                ${item.categoryLabel}
                            </div>
                            <h3 onclick="openProductDetail('${item.id}')" class="flatsome-product-title cursor-pointer">
                                ${item.name}
                            </h3>
                        </div>
                        <div class="pt-1.5 border-t border-gray-100 mt-auto">
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                                <span class="text-[11px] text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                                <span class="text-xs md:text-sm font-extrabold text-brand-primary">${formatVND(item.price)}</span>
                                <span class="text-[10px] text-gray-500">${item.unit}</span>
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${item.id}')" class="flex-1 py-1.5 px-2 rounded bg-brand-dark hover:bg-brand-primary text-white text-[11px] font-bold transition-colors text-center">
                                    Thêm vào giỏ
                                </button>
                                <button type="button" onclick="openProductDetail('${item.id}')" aria-label="Xem chi tiết" class="py-1.5 px-2 rounded bg-gray-100 hover:bg-gray-200 text-brand-dark text-[11px] font-semibold transition-colors">
                                    Xem
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderAllCatalog() {
            const groups = {
                'chu-noi': document.getElementById('grid-chu-noi'),
                'hop-den': document.getElementById('grid-hop-den'),
                'den-led': document.getElementById('grid-den-led'),
                'mat-dung': document.getElementById('grid-mat-dung'),
                'nganh-nghe': document.getElementById('grid-nganh-nghe'),
                'du-an': document.getElementById('grid-du-an')
            };

            Object.keys(groups).forEach(key => {
                if (groups[key]) {
                    const items = catalogData.filter(item => item.group === key);
                    groups[key].innerHTML = items.map(createProductCardHTML).join('');
                }
            });
        }

        /* Render bài viết trang chủ */
        function renderBlogPosts() {
            const blogGrid = document.getElementById('blogGrid');
            if (!blogGrid) return;
            blogGrid.innerHTML = blogPosts.map(post => `
                <article onclick="openBlogDetail('${post.id}')" class="flatsome-card cursor-pointer group">
                    <div class="relative w-full aspect-[16/10] overflow-hidden bg-gray-100">
                        <img
                            src="${getDriveImage(post.driveId, 700)}"
                            alt="${post.title}"
                            loading="lazy"
                            onerror="handleDriveError(this, '${post.driveId}', 'Tin Tuc')"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-2.5 md:p-3.5 flex flex-col flex-1">
                        <span class="text-[10px] font-semibold text-gray-400 mb-1">${post.date}</span>
                        <h3 class="text-xs md:text-[13.5px] font-bold text-brand-dark group-hover:text-brand-primary leading-snug mb-1.5 break-words">
                            ${post.title}
                        </h3>
                        <p class="text-[11px] md:text-xs text-gray-600 leading-relaxed flex-1">
                            ${post.excerpt}
                        </p>
                        <span class="mt-2.5 inline-block text-[11px] font-bold text-brand-primary">Đọc tiếp &rarr;</span>
                    </div>
                </article>
            `).join('');
        }

        /* ==============================================================
           HERO BANNER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT CẢM ỨNG MOBILE
           ============================================================== */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderTimer = null;

        function updateSliderUI() {
            const track = document.getElementById('bannerTrack');
            if (track) {
                track.style.transform = `translateX(-${currentSlide * 100}%)`;
            }
            for (let i = 0; i < totalSlides; i++) {
                const dot = document.getElementById(`dot-${i}`);
                if (dot) {
                    if (i === currentSlide) {
                        dot.className = 'w-6 h-1.5 rounded-full bg-white transition-all';
                    } else {
                        dot.className = 'w-2.5 h-1.5 rounded-full bg-white/45 transition-all';
                    }
                }
            }
        }

        function nextSlide() {
            currentSlide = (currentSlide + 1) % totalSlides;
            updateSliderUI();
            resetSliderTimer();
        }

        function prevSlide() {
            currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
            updateSliderUI();
            resetSliderTimer();
        }

        function goToSlide(index) {
            currentSlide = index;
            updateSliderUI();
            resetSliderTimer();
        }

        function startSliderTimer() {
            stopSliderTimer();
            sliderTimer = setInterval(() => {
                currentSlide = (currentSlide + 1) % totalSlides;
                updateSliderUI();
            }, 3000); // Tự trượt đúng 3 giây
        }

        function stopSliderTimer() {
            if (sliderTimer) {
                clearInterval(sliderTimer);
                sliderTimer = null;
            }
        }

        function resetSliderTimer() {
            startSliderTimer();
        }

        function initSliderTouch() {
            const slider = document.getElementById('heroSlider');
            if (!slider) return;
            let touchStartX = 0;
            let touchEndX = 0;

            slider.addEventListener('mouseenter', stopSliderTimer);
            slider.addEventListener('mouseleave', startSliderTimer);

            slider.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].screenX;
                stopSliderTimer();
            }, { passive: true });

            slider.addEventListener('touchend', (e) => {
                touchEndX = e.changedTouches[0].screenX;
                const diff = touchStartX - touchEndX;
                if (Math.abs(diff) > 40) {
                    if (diff > 0) nextSlide();
                    else prevSlide();
                } else {
                    startSliderTimer();
                }
            }, { passive: true });
        }

        /* ==============================================================
           TÌM KIẾM SẢN PHẨM TRỰC TIẾP
           ============================================================== */
        function normalizeVN(str) {
            return str.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '').replace(/đ/g, 'd');
        }

        function handleSearchSubmit(e) {
            e.preventDefault();
            const query = (document.getElementById('searchInput').value || '').trim();
            const section = document.getElementById('searchResultSection');
            const titleEl = document.getElementById('searchResultTitle');
            const gridEl = document.getElementById('searchResultGrid');

            if (!query) {
                clearSearch();
                return;
            }

            const normQ = normalizeVN(query);
            const matched = catalogData.filter(item =>
                normalizeVN(item.name).includes(normQ) ||
                normalizeVN(item.categoryLabel).includes(normQ) ||
                normalizeVN(item.desc).includes(normQ)
            );

            section.classList.remove('hidden');
            titleEl.textContent = `Kết quả tìm kiếm cho "${query}" (${matched.length} sản phẩm)`;

            if (matched.length === 0) {
                gridEl.innerHTML = `<div class="col-span-full py-6 text-center text-xs md:text-sm text-gray-500">Không tìm thấy mẫu bảng hiệu phù hợp. Vui lòng gọi <strong>0903.579.691</strong> để được tư vấn theo yêu cầu riêng.</div>`;
            } else {
                gridEl.innerHTML = matched.map(createProductCardHTML).join('');
            }
            section.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        function clearSearch() {
            document.getElementById('searchInput').value = '';
            document.getElementById('searchResultSection').classList.add('hidden');
        }

        /* ==============================================================
           GIỎ HÀNG & BÁO GIÁ TƯƠNG TÁC
           ============================================================== */
        let cart = [];

        function addToCart(productId) {
            const product = catalogData.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ báo giá.`);
        }

        function changeCartQty(productId, delta) {
            const idx = cart.findIndex(c => c.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalText');

            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalPrice = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

            if (badge) badge.textContent = totalQty;
            if (totalEl) totalEl.textContent = formatVND(totalPrice);

            if (!container) return;
            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="py-12 text-center text-xs text-gray-500">
                        <p class="mb-2 font-semibold text-gray-700">Chưa có sản phẩm nào trong giỏ hàng.</p>
                        <p>Hãy chọn các mẫu bảng hiệu bạn quan tâm để nhận báo giá nhanh từ Creative Art.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex items-center gap-3 p-2.5 rounded-lg border border-gray-200 bg-white">
                    <img src="${getDriveImage(item.driveId, 200)}" alt="${item.name}" onerror="handleDriveError(this, '${item.driveId}', 'SP')" class="w-14 h-14 rounded object-cover shrink-0 bg-gray-100">
                    <div class="flex-1 min-w-0">
                        <div class="text-xs font-bold text-brand-dark leading-snug break-words">${item.name}</div>
                        <div class="text-xs font-extrabold text-brand-primary mt-0.5">${formatVND(item.price)}</div>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-gray-100 hover:bg-gray-200 font-bold text-xs">-</button>
                            <span class="text-xs font-bold">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-gray-100 hover:bg-gray-200 font-bold text-xs">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function checkoutFromCart() {
            if (cart.length === 0) {
                showToast('Giỏ hàng đang trống. Vui lòng chọn sản phẩm trước.');
                return;
            }
            const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
            const noteField = document.getElementById('qNote');
            if (noteField) {
                noteField.value = `Yêu cầu báo giá các sản phẩm đã chọn: ${summary}`;
            }
            toggleCart(false);
            document.getElementById('bao-gia-nhanh').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã chuyển danh sách sản phẩm vào form báo giá!');
        }

        /* ==============================================================
           MODAL CHI TIẾT SẢN PHẨM & BÀI VIẾT
           ============================================================== */
        function openProductDetail(productId) {
            const item = catalogData.find(p => p.id === productId);
            if (!item) return;
            const modal = document.getElementById('detailModal');
            const body = document.getElementById('detailModalBody');

            body.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-gray-200 bg-gray-100 aspect-square">
                        <span class="flatsome-sale-badge">-${item.discount}%</span>
                        <img src="${getDriveImage(item.driveId, 1000)}" alt="${item.name}" onerror="handleDriveError(this, '${item.driveId}', '${item.name}')" class="w-full h-full object-cover">
                    </div>
                    <div class="flex flex-col space-y-3">
                        <span class="text-[11px] font-bold uppercase text-gray-400">${item.categoryLabel}</span>
                        <h3 class="text-base md:text-lg font-extrabold text-brand-dark leading-snug">${item.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <span class="text-xs text-gray-400 line-through">${formatVND(item.oldPrice)}</span>
                            <span class="text-lg font-extrabold text-brand-primary">${formatVND(item.price)}</span>
                            <span class="text-xs text-gray-500">${item.unit}</span>
                        </div>
                        <p class="text-xs md:text-sm text-gray-600 leading-relaxed">${item.desc}</p>
                        <ul class="text-xs text-gray-700 space-y-1 bg-brand-light p-3 rounded-lg border border-gray-200">
                            <li>• Khảo sát &amp; tư vấn thiết kế tận nơi tại Đà Nẵng</li>
                            <li>• Gia công trực tiếp tại xưởng 123 Yên Thế, An Khê</li>
                            <li>• Bảo hành kỹ thuật &amp; ánh sáng dài hạn</li>
                        </ul>
                        <div class="flex gap-2 pt-1">
                            <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();" class="flex-1 py-2.5 px-3 rounded-lg bg-brand-primary hover:bg-brand-hover text-white text-xs font-bold uppercase">
                                Thêm vào giỏ
                            </button>
                            <a href="tel:0903579691" class="py-2.5 px-3.5 rounded-lg bg-brand-dark hover:bg-gray-800 text-white text-xs font-bold uppercase">
                                Gọi 0903.579.691
                            </a>
                        </div>
                    </div>
                </div>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function openBlogDetail(postId) {
            const post = blogPosts.find(b => b.id === postId);
            if (!post) return;
            const modal = document.getElementById('detailModal');
            const body = document.getElementById('detailModalBody');

            body.innerHTML = `
                <div class="space-y-3">
                    <span class="text-xs font-semibold text-brand-primary">${post.date} • Kiến thức bảng hiệu Creative Art</span>
                    <h3 class="text-base md:text-xl font-extrabold text-brand-dark leading-snug">${post.title}</h3>
                    <img src="${getDriveImage(post.driveId, 1000)}" alt="${post.title}" onerror="handleDriveError(this, '${post.driveId}', 'Tin Tuc')" class="w-full max-h-72 object-cover rounded-lg border border-gray-200">
                    <p class="text-xs md:text-sm text-gray-700 leading-relaxed">${post.content}</p>
                    <div class="p-3 bg-brand-light rounded-lg border border-gray-200 text-xs text-gray-700 flex flex-wrap items-center justify-between gap-2">
                        <span>Cần tư vấn thiết kế bảng hiệu thực tế?</span>
                        <a href="#bao-gia-nhanh" onclick="closeDetailModal()" class="font-bold text-brand-primary hover:underline">Nhận báo giá ngay &rarr;</a>
                    </div>
                </div>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detailModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* ==============================================================
           ĐÓNG MỞ MENU MOBILE, GIỎ HÀNG, FORM BÁO GIÁ & TOAST
           ============================================================== */
        function toggleMobileMenu(show) {
            const el = document.getElementById('mobileMenuOverlay');
            if (!el) return;
            el.classList.toggle('hidden', !show);
        }

        function toggleSubMenu(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        function toggleCart(show) {
            const el = document.getElementById('cartOverlay');
            if (!el) return;
            el.classList.toggle('hidden', !show);
        }

        function handleQuoteSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            if (!name || !phone) {
                showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
                return;
            }
            showToast(`Cảm ơn ${name}! Creative Art đã nhận yêu cầu và sẽ gọi lại số ${phone} ngay.`);
            document.getElementById('quoteForm').reset();
        }

        let toastTimeout = null;
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            if (!box) return;
            box.textContent = msg;
            box.classList.remove('hidden');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                box.classList.add('hidden');
            }, 3500);
        }

        /* Khởi chạy khi tải xong trang */
        window.onload = function () {
            renderAllCatalog();
            renderBlogPosts();
            updateCartUI();
            initSliderTouch();
            startSliderTimer();
        };
    </script>
</body>
</html>
