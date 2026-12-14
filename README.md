[pt_harizon_konsultan_bisnis_indonesia_corporate_website.html](https://github.com/user-attachments/files/36303170/pt_harizon_konsultan_bisnis_indonesia_corporate_website.html)
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PT. Harizon Konsultan Bisnis Indonesia — One-Stop Business Consultancy</title>
  <!-- Load Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Load Inter Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brandblack: {
              DEFAULT: '#111111',
              dark: '#0A0A0A',
              light: '#242424',
            },
            brandgold: {
              DEFAULT: '#E5AE19',
              bright: '#F4C430',
              deep: '#B8860B',
              ink: '#8F6500',
              pale: '#FDF9EC',
            },
            ivory: '#FAF8F3',
          },
        },
      },
    };
  </script>

  <style>
    /* Jet-black & warm golden ribbon gradient inspired by Harizon International logo */
    .harizon-dark-surface {
      background-color: #111111;
      background-image:
        radial-gradient(circle at 84% 18%, rgba(229, 174, 25, 0.18) 0%, transparent 44%),
        radial-gradient(circle at 14% 88%, rgba(244, 196, 48, 0.09) 0%, transparent 48%),
        linear-gradient(135deg, #0A0A0A 0%, #111111 58%, #1E1E1E 100%);
    }
    .harizon-gold-rule {
      background: linear-gradient(90deg, #E5AE19 0%, #F4C430 55%, rgba(229, 174, 25, 0) 100%);
    }
  </style>
</head>
<body class="bg-ivory text-brandblack font-sans antialiased selection:bg-brandgold selection:text-brandblack">

  <!-- Sticky Navigation Bar -->
  <header class="sticky top-0 z-50 bg-brandblack/95 backdrop-blur-md border-b border-brandgold/30 shadow-md">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-20 gap-3">
        <!-- Brand Logo + Name -->
        <a href="#top" class="flex items-center gap-3 min-w-0 group">
          <div class="h-12 sm:h-13 px-3.5 rounded-2xl bg-white flex items-center justify-center border border-brandgold/60 shadow-sm shrink-0 transition-transform duration-200 group-hover:scale-[1.02]">
            <span class="harizon-logo-slot inline-flex items-center justify-center"></span>
          </div>
          <div class="truncate">
            <span class="block text-white font-bold text-sm sm:text-base lg:text-lg tracking-tight truncate">
              PT. Harizon Konsultan Bisnis Indonesia
            </span>
            <span class="hidden sm:flex items-center gap-2 text-[11px] font-semibold text-brandgold tracking-wider uppercase">
              <span>Harizon International</span>
              <span class="text-white/40">•</span>
              <span data-i18n="nav_sub">One-Stop Business Consultancy</span>
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav aria-label="Primary Navigation" class="hidden lg:flex items-center gap-7 text-sm font-medium text-white">
          <a href="#about" class="hover:text-brandgold transition-colors py-2" data-i18n="nav_about">Tentang Kami</a>
          <a href="#services" class="hover:text-brandgold transition-colors py-2" data-i18n="nav_services">Layanan</a>
          <a href="#projects" class="hover:text-brandgold transition-colors py-2" data-i18n="nav_projects">Proyek &amp; Klien</a>
          <a href="#why-us" class="hover:text-brandgold transition-colors py-2" data-i18n="nav_why">Keunggulan</a>
          <a href="#contact" class="hover:text-brandgold transition-colors py-2" data-i18n="nav_contact">Kontak</a>
        </nav>

        <!-- Right Controls: Language Switcher & Mobile Menu Button -->
        <div class="flex items-center gap-2.5 shrink-0">
          <!-- ID / EN Language Switcher -->
          <div class="inline-flex items-center rounded-xl bg-brandblack-dark p-1 border border-brandgold/30" role="group" aria-label="Language Switcher">
            <button
              type="button"
              id="btn-lang-id"
              onclick="setLanguage('id')"
              class="px-2.5 py-1.5 rounded-lg text-xs font-bold transition-all bg-brandgold text-brandblack shadow-sm"
            >
              ID
            </button>
            <button
              type="button"
              id="btn-lang-en"
              onclick="setLanguage('en')"
              class="px-2.5 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-300 hover:text-brandgold-bright"
            >
              EN
            </button>
          </div>

          <!-- Mobile Hamburger Button -->
          <button
            type="button"
            id="mobile-menu-btn"
            onclick="toggleMobileMenu()"
            aria-expanded="false"
            aria-label="Toggle Menu"
            class="lg:hidden p-2.5 rounded-xl bg-brandblack-light text-white hover:text-brandgold border border-brandgold/25 transition"
          >
            <svg id="menu-icon-open" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
            </svg>
            <svg id="menu-icon-close" class="w-5 h-5 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Drawer -->
      <div id="mobile-menu" class="hidden lg:hidden pb-4 pt-2 border-t border-brandgold/20 space-y-1">
        <a href="#about" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-xl text-sm font-medium text-white hover:bg-brandblack-light hover:text-brandgold transition" data-i18n="nav_about">Tentang Kami</a>
        <a href="#services" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-xl text-sm font-medium text-white hover:bg-brandblack-light hover:text-brandgold transition" data-i18n="nav_services">Layanan</a>
        <a href="#projects" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-xl text-sm font-medium text-white hover:bg-brandblack-light hover:text-brandgold transition" data-i18n="nav_projects">Proyek &amp; Klien</a>
        <a href="#why-us" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-xl text-sm font-medium text-white hover:bg-brandblack-light hover:text-brandgold transition" data-i18n="nav_why">Keunggulan</a>
        <a href="#contact" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-xl text-sm font-medium text-white hover:bg-brandblack-light hover:text-brandgold transition" data-i18n="nav_contact">Kontak</a>
      </div>
    </div>
  </header>

  <main id="top">
    <!-- Hero Section -->
    <section class="harizon-dark-surface text-white relative overflow-hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-24 lg:py-28">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
          <!-- Left Hero Copy -->
          <div class="lg:col-span-7 space-y-6">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-brandgold/15 border border-brandgold/45 text-brandgold-bright text-xs sm:text-sm font-semibold">
              <span class="w-2 h-2 rounded-full bg-brandgold"></span>
              <span data-i18n="hero_badge">Harizon International • Mitra Konsultan Bisnis Terpadu di Indonesia</span>
            </div>

            <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight leading-tight">
              <span data-i18n="hero_title_1">Solusi Bisnis Terpercaya untuk</span>
              <span class="block text-brandgold mt-1" data-i18n="hero_title_2">Legalitas, Pajak, Akuntansi, Visa &amp; ERP Odoo</span>
            </h1>

            <p class="text-slate-200 text-base sm:text-lg leading-relaxed max-w-2xl" data-i18n="hero_desc">
              PT. Harizon Konsultan Bisnis Indonesia mendampingi pelaku usaha lokal dan investor asing (PT PMA) sejak pendirian badan usaha, kepatuhan pajak &amp; laporan keuangan, pengurusan VISA/ITAS &amp; Kemenaker, hingga implementasi sistem ERP Odoo.
            </p>

            <!-- CTA Buttons -->
            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3.5 pt-2">
              <a
                href="#contact"
                class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-2xl bg-brandgold hover:bg-brandgold-bright text-brandblack font-bold text-sm sm:text-base shadow-lg shadow-brandgold/20 transition-all"
                data-i18n="cta_consult"
              >
                Konsultasi Sekarang
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
                </svg>
              </a>
              <a
                href="#services"
                class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-2xl bg-white/10 hover:bg-white/15 text-white font-semibold text-sm sm:text-base border border-brandgold/35 backdrop-blur-sm transition-all"
                data-i18n="cta_services"
              >
                Lihat Layanan
              </a>
            </div>
          </div>

          <!-- Right Executive Highlight Card -->
          <div class="lg:col-span-5">
            <div class="rounded-3xl bg-white text-brandblack p-6 sm:p-8 shadow-2xl border-2 border-brandgold/50">
              <!-- Prominent Brand Plaque inside Executive Card -->
              <div class="mb-5 pb-4 border-b border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <div class="inline-flex items-center justify-center px-3.5 py-2 rounded-2xl bg-ivory border border-brandgold/40 self-start">
                  <span class="harizon-logo-slot inline-flex items-center justify-center"></span>
                </div>
                <span class="text-[11px] font-extrabold uppercase tracking-wider text-brandgold-ink" data-i18n="card_kicker">Cakupan Layanan Terpadu</span>
              </div>

              <div class="flex items-center justify-between pb-4 mb-5 border-b border-slate-200">
                <div>
                  <h2 class="text-lg sm:text-xl font-extrabold text-brandblack" data-i18n="card_heading">5 Pilar Pendampingan Bisnis</h2>
                </div>
                <div class="w-11 h-11 rounded-2xl bg-brandblack flex items-center justify-center text-brandgold font-extrabold text-base shrink-0 border border-brandgold/40">
                  5+
                </div>
              </div>

              <ul class="space-y-3.5 text-sm">
                <li class="flex items-start gap-3">
                  <span class="mt-1 w-5 h-5 rounded-full bg-brandgold/20 border border-brandgold text-brandblack flex items-center justify-center text-xs font-bold shrink-0">✓</span>
                  <span class="font-medium text-slate-800" data-i18n="pillar_1">Legalitas PT, Yayasan, CV Perorangan, NIB, OSS, NPWP &amp; Akta Notaris</span>
                </li>
                <li class="flex items-start gap-3">
                  <span class="mt-1 w-5 h-5 rounded-full bg-brandgold/20 border border-brandgold text-brandblack flex items-center justify-center text-xs font-bold shrink-0">✓</span>
                  <span class="font-medium text-slate-800" data-i18n="pillar_2">Konsultan Pajak Bulanan &amp; Tahunan (Perhitungan, Pelaporan &amp; Pembayaran)</span>
                </li>
                <li class="flex items-start gap-3">
                  <span class="mt-1 w-5 h-5 rounded-full bg-brandgold/20 border border-brandgold text-brandblack flex items-center justify-center text-xs font-bold shrink-0">✓</span>
                  <span class="font-medium text-slate-800" data-i18n="pillar_3">Sistem Manajemen ERP Berbasis Odoo (Implementasi &amp; Kustomisasi)</span>
                </li>
                <li class="flex items-start gap-3">
                  <span class="mt-1 w-5 h-5 rounded-full bg-brandgold/20 border border-brandgold text-brandblack flex items-center justify-center text-xs font-bold shrink-0">✓</span>
                  <span class="font-medium text-slate-800" data-i18n="pillar_4">Pengurusan VISA / ITAS Tenaga Kerja Asing &amp; Dokumen Kemenaker</span>
                </li>
                <li class="flex items-start gap-3">
                  <span class="mt-1 w-5 h-5 rounded-full bg-brandgold/20 border border-brandgold text-brandblack flex items-center justify-center text-xs font-bold shrink-0">✓</span>
                  <span class="font-medium text-slate-800" data-i18n="pillar_5">Akuntansi Profesional: Profit &amp; Loss, Neraca &amp; Laporan Tahunan</span>
                </li>
              </ul>

              <div class="mt-6 pt-4 border-t border-slate-200 flex items-center justify-between text-xs text-slate-600">
                <span data-i18n="card_footer_left">Kemitraan Notaris &amp; Tim Ahli</span>
                <span class="font-bold text-brandblack" data-i18n="card_footer_right">Lokal &amp; PT PMA</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- About Us & Vision/Mission Section -->
    <section id="about" class="py-16 sm:py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-3xl mb-12">
          <span class="text-xs sm:text-sm font-extrabold uppercase tracking-widest text-brandgold-ink" data-i18n="about_kicker">Tentang Kami</span>
          <h2 class="text-2xl sm:text-4xl font-extrabold text-brandblack mt-2 mb-4" data-i18n="about_title">
            Mitra Strategis Pertumbuhan Bisnis Lokal &amp; Investor Asing (PT PMA)
          </h2>
          <div class="h-1 w-24 rounded-full harizon-gold-rule mb-5"></div>
          <p class="text-slate-700 text-base sm:text-lg leading-relaxed" data-i18n="about_desc">
            PT. Harizon Konsultan Bisnis Indonesia hadir menyatukan kepatuhan hukum, pengelolaan perpajakan dan akuntansi, pengurusan keimigrasian serta ketenagakerjaan WNA, hingga transformasi digital berbasis ERP Odoo dalam satu ekosistem layanan yang terarah, transparan, dan akuntabel.
          </p>
        </div>

        <!-- Vision & Mission Cards -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 sm:gap-8">
          <!-- Vision -->
          <div class="rounded-3xl harizon-dark-surface text-white p-7 sm:p-9 shadow-lg border border-brandgold/30 relative overflow-hidden">
            <div class="w-12 h-12 rounded-2xl bg-brandgold/20 border border-brandgold/50 flex items-center justify-center text-brandgold mb-5">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
              </svg>
            </div>
            <h3 class="text-xl sm:text-2xl font-bold text-brandgold mb-3" data-i18n="vision_title">Visi Perusahaan</h3>
            <p class="text-slate-100 text-sm sm:text-base leading-relaxed" data-i18n="vision_desc">
              Menjadi konsultan bisnis terpadu yang paling tepercaya di Indonesia dalam mendukung legalitas, kepatuhan fiskal, tata kelola keuangan, serta transformasi digital perusahaan lokal maupun PT PMA secara berkelanjutan.
            </p>
          </div>

          <!-- Mission -->
          <div class="rounded-3xl bg-ivory border border-brandgold/35 p-7 sm:p-9 shadow-sm">
            <div class="w-12 h-12 rounded-2xl bg-brandgold/20 border border-brandgold/50 flex items-center justify-center text-brandblack mb-5">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <h3 class="text-xl sm:text-2xl font-bold text-brandblack mb-4" data-i18n="mission_title">Misi Utama</h3>
            <ul class="space-y-3 text-sm sm:text-base text-slate-800">
              <li class="flex items-start gap-3">
                <span class="w-2 h-2 rounded-full bg-brandgold-deep mt-2 shrink-0"></span>
                <span data-i18n="mission_1"><strong>Transparansi &amp; Kepatuhan:</strong> Menjalankan setiap proses perizinan, perpajakan, dan keimigrasian sesuai regulasi yang berlaku secara jelas dan terukur.</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="w-2 h-2 rounded-full bg-brandgold-deep mt-2 shrink-0"></span>
                <span data-i18n="mission_2"><strong>Akurasi Finansial:</strong> Menyajikan pembukuan, laporan laba rugi (Profit &amp; Loss), dan pelaporan pajak yang tepat waktu untuk pengambilan keputusan bisnis.</span>
              </li>
              <li class="flex items-start gap-3">
                <span class="w-2 h-2 rounded-full bg-brandgold-deep mt-2 shrink-0"></span>
                <span data-i18n="mission_3"><strong>Transformasi Digital:</strong> Mendorong efisiensi operasional melalui implementasi dan kustomisasi sistem ERP Odoo yang relevan dengan kebutuhan usaha.</span>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- 5 Core Services Section -->
    <section id="services" class="py-16 sm:py-24 bg-ivory border-y border-slate-200/90">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto mb-14">
          <span class="text-xs sm:text-sm font-extrabold uppercase tracking-widest text-brandgold-ink" data-i18n="services_kicker">Layanan &amp; Produk Kami</span>
          <h2 class="text-2xl sm:text-4xl font-extrabold text-brandblack mt-2 mb-4" data-i18n="services_title">
            5 Layanan Inti untuk Menopang Operasional Perusahaan
          </h2>
          <p class="text-slate-700 text-sm sm:text-base leading-relaxed" data-i18n="services_desc">
            Dirancang untuk menjawab kebutuhan legalitas awal, kepatuhan pajak, akuntansi, keimigrasian tenaga kerja asing, hingga sistem manajemen terintegrasi.
          </p>
        </div>

        <!-- Services Grid (5 Cards) -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 sm:gap-7">
          <!-- Service 1: Legalitas Usaha -->
          <article class="rounded-3xl bg-white p-7 border border-slate-200 hover:border-brandgold shadow-sm hover:shadow-xl transition-all flex flex-col">
            <div class="w-12 h-12 rounded-2xl bg-brandblack text-brandgold flex items-center justify-center mb-5 shrink-0 border border-brandgold/30">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />
              </svg>
            </div>
            <span class="text-xs font-extrabold uppercase tracking-wider text-brandgold-ink mb-1">01 • Legalitas</span>
            <h3 class="text-xl font-bold text-brandblack mb-3" data-i18n="srv1_title">Jasa Legalitas Usaha</h3>
            <p class="text-sm text-slate-700 leading-relaxed mb-4 flex-1" data-i18n="srv1_desc">
              Pendampingan legalitas awal untuk pendirian PT, Yayasan, dan CV Perorangan lengkap dengan pengurusan NIB, OSS, dan NPWP, serta kemitraan resmi dengan Notaris untuk pembuatan Akta Perusahaan dan perubahannya.
            </p>
            <div class="pt-3 border-t border-slate-100 text-xs font-semibold text-brandblack" data-i18n="srv1_tags">
              PT • Yayasan • CV Perorangan • NIB &amp; OSS • NPWP • Akta Notaris
            </div>
          </article>

          <!-- Service 2: Konsultan Pajak Terpadu -->
          <article class="rounded-3xl bg-white p-7 border border-slate-200 hover:border-brandgold shadow-sm hover:shadow-xl transition-all flex flex-col">
            <div class="w-12 h-12 rounded-2xl bg-brandblack text-brandgold flex items-center justify-center mb-5 shrink-0 border border-brandgold/30">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 14l6-6m-5.5.5h.01m4.99 5h.01M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16l3.5-2 3.5 2 3.5-2 3.5 2z" />
              </svg>
            </div>
            <span class="text-xs font-extrabold uppercase tracking-wider text-brandgold-ink mb-1">02 • Perpajakan</span>
            <h3 class="text-xl font-bold text-brandblack mb-3" data-i18n="srv2_title">Konsultan Pajak Terpadu</h3>
            <p class="text-sm text-slate-700 leading-relaxed mb-4 flex-1" data-i18n="srv2_desc">
              Layanan konsultasi pajak menyeluruh mulai dari perhitungan, pelaporan masa (bulanan) dan tahunan, hingga pendampingan pembayaran dari seluruh lingkup pajak perusahaan dan badan usaha.
            </p>
            <div class="pt-3 border-t border-slate-100 text-xs font-semibold text-brandblack" data-i18n="srv2_tags">
              Perhitungan • Pelaporan Masa &amp; Tahunan • Pembayaran Semua Lingkup Pajak
            </div>
          </article>

          <!-- Service 3: Sistem Manajemen ERP Odoo -->
          <article class="rounded-3xl bg-white p-7 border border-slate-200 hover:border-brandgold shadow-sm hover:shadow-xl transition-all flex flex-col">
            <div class="w-12 h-12 rounded-2xl bg-brandblack text-brandgold flex items-center justify-center mb-5 shrink-0 border border-brandgold/30">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 5a1 1 0 011-1h14a1 1 0 011 1v2a1 1 0 01-1 1H5a1 1 0 01-1-1V5zM4 13a1 1 0 011-1h6a1 1 0 011 1v6a1 1 0 01-1 1H5a1 1 0 01-1-1v-6zM16 13a1 1 0 011-1h2a1 1 0 011 1v6a1 1 0 01-1 1h-2a1 1 0 01-1-1v-6z" />
              </svg>
            </div>
            <span class="text-xs font-extrabold uppercase tracking-wider text-brandgold-ink mb-1">03 • Digitalisasi ERP</span>
            <h3 class="text-xl font-bold text-brandblack mb-3" data-i18n="srv3_title">Sistem Manajemen ERP Odoo</h3>
            <p class="text-sm text-slate-700 leading-relaxed mb-4 flex-1" data-i18n="srv3_desc">
              Implementasi dan kustomisasi sistem manajemen perusahaan berbasis Odoo untuk mengintegrasikan alur operasional, stok, penjualan, dan keuangan, dilengkapi pelatihan tim serta dukungan berkelanjutan.
            </p>
            <div class="pt-3 border-t border-slate-100 text-xs font-semibold text-brandblack" data-i18n="srv3_tags">
              Implementasi Odoo • Kustomisasi • Pelatihan Tim • Dukungan Teknis
            </div>
          </article>

          <!-- Service 4: Layanan VISA (ITAS) & Kemenaker -->
          <article class="rounded-3xl bg-white p-7 border border-slate-200 hover:border-brandgold shadow-sm hover:shadow-xl transition-all flex flex-col">
            <div class="w-12 h-12 rounded-2xl bg-brandblack text-brandgold flex items-center justify-center mb-5 shrink-0 border border-brandgold/30">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <span class="text-xs font-extrabold uppercase tracking-wider text-brandgold-ink mb-1">04 • Keimigrasian &amp; TKA</span>
            <h3 class="text-xl font-bold text-brandblack mb-3" data-i18n="srv4_title">Layanan VISA (ITAS) &amp; Kemenaker</h3>
            <p class="text-sm text-slate-700 leading-relaxed mb-4 flex-1" data-i18n="srv4_desc">
              Pengurusan VISA dan Izin Tinggal Terbatas (ITAS) bagi warga negara asing (foreigner) beserta pengurusan dokumen ketenagakerjaan resmi di Kementerian Ketenagakerjaan (Kemenaker) secara terstruktur.
            </p>
            <div class="pt-3 border-t border-slate-100 text-xs font-semibold text-brandblack" data-i18n="srv4_tags">
              VISA &amp; ITAS WNA • Pengurusan Kemenaker • Perpanjangan &amp; Kepatuhan
            </div>
          </article>

          <!-- Service 5: Konsultan Akuntansi -->
          <article class="rounded-3xl bg-white p-7 border border-slate-200 hover:border-brandgold shadow-sm hover:shadow-xl transition-all flex flex-col md:col-span-2 lg:col-span-2">
            <div class="flex flex-col sm:flex-row sm:items-start gap-5">
              <div class="w-12 h-12 rounded-2xl bg-brandblack text-brandgold flex items-center justify-center shrink-0 border border-brandgold/30">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
                </svg>
              </div>
              <div class="flex-1">
                <span class="text-xs font-extrabold uppercase tracking-wider text-brandgold-ink">05 • Akuntansi &amp; Pelaporan</span>
                <h3 class="text-xl font-bold text-brandblack mt-1 mb-2.5" data-i18n="srv5_title">Konsultan Akuntansi</h3>
                <p class="text-sm text-slate-700 leading-relaxed mb-4" data-i18n="srv5_desc">
                  Layanan pembukuan dan penyusunan laporan keuangan yang rapi serta standar, mencakup pembuatan Laporan Laba Rugi (Profit and Loss), Neraca, dan Laporan Keuangan Tahunan untuk evaluasi kinerja, kebutuhan perbankan, maupun pelaporan manajemen.
                </p>
                <div class="pt-3 border-t border-slate-100 text-xs font-semibold text-brandblack" data-i18n="srv5_tags">
                  Laporan Laba Rugi (Profit &amp; Loss) • Neraca Keuangan • Laporan Keuangan Tahunan
                </div>
              </div>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- Selected Projects & Clients Section -->
    <section id="projects" class="py-16 sm:py-24 bg-white border-b border-slate-200/90">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="max-w-3xl mb-12">
          <span class="text-xs sm:text-sm font-extrabold uppercase tracking-widest text-brandgold-ink" data-i18n="projects_kicker">Portofolio &amp; Kepercayaan Klien</span>
          <h2 class="text-2xl sm:text-4xl font-extrabold text-brandblack mt-2 mb-3" data-i18n="projects_title">
            Proyek &amp; Klien Kami
          </h2>
          <div class="h-1 w-24 rounded-full harizon-gold-rule mb-4"></div>
          <p class="text-slate-700 text-sm sm:text-base leading-relaxed" data-i18n="projects_desc">
            Perusahaan dan yayasan yang telah mempercayakan kebutuhan legalitas, perpajakan, akuntansi, keimigrasian, maupun sistem manajemen bisnis kepada PT. Harizon Konsultan Bisnis Indonesia.
          </p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <div class="rounded-3xl bg-ivory border border-slate-200 hover:border-brandgold p-6 shadow-sm hover:shadow-md transition flex flex-col justify-between">
            <div>
              <span class="inline-block text-xs font-extrabold uppercase tracking-wider text-brandgold-ink mb-2">01 • Client / Project</span>
              <h3 class="text-lg font-extrabold text-brandblack">PT SHENGAN ELECTRIC INDONESIA</h3>
            </div>
            <p class="text-xs font-semibold text-slate-600 mt-4 pt-3 border-t border-slate-200/80" data-i18n="proj_badge">
              PT. Harizon Konsultan Bisnis Indonesia
            </p>
          </div>

          <div class="rounded-3xl bg-ivory border border-slate-200 hover:border-brandgold p-6 shadow-sm hover:shadow-md transition flex flex-col justify-between">
            <div>
              <span class="inline-block text-xs font-extrabold uppercase tracking-wider text-brandgold-ink mb-2">02 • Client / Project</span>
              <h3 class="text-lg font-extrabold text-brandblack">Starbay Sciences &amp; Tech</h3>
            </div>
            <p class="text-xs font-semibold text-slate-600 mt-4 pt-3 border-t border-slate-200/80" data-i18n="proj_badge">
              PT. Harizon Konsultan Bisnis Indonesia
            </p>
          </div>

          <div class="rounded-3xl bg-ivory border border-slate-200 hover:border-brandgold p-6 shadow-sm hover:shadow-md transition flex flex-col justify-between">
            <div>
              <span class="inline-block text-xs font-extrabold uppercase tracking-wider text-brandgold-ink mb-2">03 • Client / Project</span>
              <h3 class="text-lg font-extrabold text-brandblack">Yayasan Grand Valley</h3>
            </div>
            <p class="text-xs font-semibold text-slate-600 mt-4 pt-3 border-t border-slate-200/80" data-i18n="proj_badge">
              PT. Harizon Konsultan Bisnis Indonesia
            </p>
          </div>

          <div class="rounded-3xl bg-ivory border border-slate-200 hover:border-brandgold p-6 shadow-sm hover:shadow-md transition flex flex-col justify-between">
            <div>
              <span class="inline-block text-xs font-extrabold uppercase tracking-wider text-brandgold-ink mb-2">04 • Client / Project</span>
              <h3 class="text-lg font-extrabold text-brandblack">PT CRECIMIENTO INDUSTRY INDONESIA</h3>
            </div>
            <p class="text-xs font-semibold text-slate-600 mt-4 pt-3 border-t border-slate-200/80" data-i18n="proj_badge">
              PT. Harizon Konsultan Bisnis Indonesia
            </p>
          </div>

          <div class="rounded-3xl bg-ivory border border-slate-200 hover:border-brandgold p-6 shadow-sm hover:shadow-md transition flex flex-col justify-between">
            <div>
              <span class="inline-block text-xs font-extrabold uppercase tracking-wider text-brandgold-ink mb-2">05 • Client / Project</span>
              <h3 class="text-lg font-extrabold text-brandblack">PT CRESCERE TRADING INDONESIA</h3>
            </div>
            <p class="text-xs font-semibold text-slate-600 mt-4 pt-3 border-t border-slate-200/80" data-i18n="proj_badge">
              PT. Harizon Konsultan Bisnis Indonesia
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Why Choose Us Section -->
    <section id="why-us" class="py-16 sm:py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6 mb-12">
          <div class="max-w-2xl">
            <span class="text-xs sm:text-sm font-extrabold uppercase tracking-widest text-brandgold-ink" data-i18n="why_kicker">Keunggulan Kami</span>
            <h2 class="text-2xl sm:text-4xl font-extrabold text-brandblack mt-2" data-i18n="why_title">
              Mengapa Memilih PT. Harizon Konsultan Bisnis Indonesia?
            </h2>
          </div>
          <p class="text-slate-700 text-sm sm:text-base max-w-md" data-i18n="why_sub">
            Pendekatan terintegrasi yang menghemat waktu koordinasi lintas vendor dan menjaga kepatuhan usaha Anda.
          </p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <div class="rounded-3xl bg-ivory border border-slate-200 hover:border-brandgold p-6 transition">
            <div class="text-2xl font-extrabold text-brandgold-ink mb-3">01</div>
            <h3 class="text-lg font-bold text-brandblack mb-2" data-i18n="why1_title">Solusi Satu Pintu</h3>
            <p class="text-sm text-slate-700 leading-relaxed" data-i18n="why1_desc">
              Legalitas, pajak, akuntansi, VISA/Kemenaker, hingga ERP Odoo terkelola selaras dalam satu mitra konsultan.
            </p>
          </div>

          <div class="rounded-3xl bg-ivory border border-slate-200 hover:border-brandgold p-6 transition">
            <div class="text-2xl font-extrabold text-brandgold-ink mb-3">02</div>
            <h3 class="text-lg font-bold text-brandblack mb-2" data-i18n="why2_title">Kemitraan Notaris</h3>
            <p class="text-sm text-slate-700 leading-relaxed" data-i18n="why2_desc">
              Bekerja sama dengan Notaris untuk penerbitan Akta Perusahaan yang sah dan sesuai ketentuan hukum.
            </p>
          </div>

          <div class="rounded-3xl bg-ivory border border-slate-200 hover:border-brandgold p-6 transition">
            <div class="text-2xl font-extrabold text-brandgold-ink mb-3">03</div>
            <h3 class="text-lg font-bold text-brandblack mb-2" data-i18n="why3_title">Kepatuhan &amp; Ketelitian</h3>
            <p class="text-sm text-slate-700 leading-relaxed" data-i18n="why3_desc">
              Perhitungan pajak, pelaporan, dan penyusunan Profit &amp; Loss serta laporan tahunan dikerjakan secara teliti.
            </p>
          </div>

          <div class="rounded-3xl bg-ivory border border-slate-200 hover:border-brandgold p-6 transition">
            <div class="text-2xl font-extrabold text-brandgold-ink mb-3">04</div>
            <h3 class="text-lg font-bold text-brandblack mb-2" data-i18n="why4_title">Siap Skala Bisnis</h3>
            <p class="text-sm text-slate-700 leading-relaxed" data-i18n="why4_desc">
              Mendukung usaha rintisan, badan usaha lokal, maupun perusahaan penanaman modal asing (PT PMA) dengan sistem ERP Odoo.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact & Interactive Consultation Inquiry Section -->
    <section id="contact" class="py-16 sm:py-24 harizon-dark-surface text-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-start">
          <!-- Left Contact Info -->
          <div class="lg:col-span-5 space-y-6">
            <div>
              <span class="text-xs sm:text-sm font-extrabold uppercase tracking-widest text-brandgold" data-i18n="contact_kicker">Hubungi Kami</span>
              <h2 class="text-2xl sm:text-4xl font-extrabold text-white mt-2 mb-3" data-i18n="contact_title">
                Jadwalkan Konsultasi Bisnis Anda
              </h2>
              <p class="text-slate-200 text-sm sm:text-base leading-relaxed" data-i18n="contact_desc">
                Sampaikan kebutuhan legalitas, perpajakan, akuntansi, VISA/Kemenaker, atau ERP Odoo perusahaan Anda. Tim kami siap membantu merespons kebutuhan Anda.
              </p>
            </div>

            <div class="space-y-4">
              <!-- Address -->
              <div class="rounded-2xl bg-white/10 border border-brandgold/25 p-4 flex items-start gap-3.5">
                <div class="w-10 h-10 rounded-xl bg-brandgold/20 text-brandgold flex items-center justify-center shrink-0 mt-0.5">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                    <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                  </svg>
                </div>
                <div>
                  <div class="text-xs font-bold uppercase tracking-wider text-brandgold" data-i18n="label_address">Alamat Kantor</div>
                  <div class="text-sm sm:text-base font-medium text-white mt-0.5">Jalan Singosari Raya No.27</div>
                </div>
              </div>

              <!-- WhatsApp / Phone -->
              <div class="rounded-2xl bg-white/10 border border-brandgold/25 p-4 flex items-start gap-3.5">
                <div class="w-10 h-10 rounded-xl bg-brandgold/20 text-brandgold flex items-center justify-center shrink-0 mt-0.5">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                  </svg>
                </div>
                <div>
                  <div class="text-xs font-bold uppercase tracking-wider text-brandgold">Telepon / WhatsApp</div>
                  <a href="https://wa.me/6281288459467" target="_blank" rel="noopener noreferrer" class="text-sm sm:text-base font-medium text-white hover:text-brandgold transition mt-0.5 inline-block">
                    +62 812-8845-9467
                  </a>
                </div>
              </div>

              <!-- Email -->
              <div class="rounded-2xl bg-white/10 border border-brandgold/25 p-4 flex items-start gap-3.5">
                <div class="w-10 h-10 rounded-xl bg-brandgold/20 text-brandgold flex items-center justify-center shrink-0 mt-0.5">
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                  </svg>
                </div>
                <div>
                  <div class="text-xs font-bold uppercase tracking-wider text-brandgold">Email</div>
                  <a href="mailto:harizonkonsultanbisnis@gmail.com" class="text-sm sm:text-base font-medium text-white hover:text-brandgold transition mt-0.5 inline-block break-all">
                    harizonkonsultanbisnis@gmail.com
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- Right Interactive Form -->
          <div class="lg:col-span-7">
            <div class="rounded-3xl bg-white text-brandblack p-6 sm:p-8 lg:p-10 shadow-2xl border-2 border-brandgold/40">
              <h3 class="text-xl sm:text-2xl font-extrabold text-brandblack mb-2" data-i18n="form_heading">Formulir Permintaan Konsultasi</h3>
              <p class="text-sm text-slate-600 mb-6" data-i18n="form_sub">
                Lengkapi data di bawah ini untuk mengajukan pertanyaan atau penawaran layanan.
              </p>

              <!-- Confirmation Feedback Box -->
              <div id="form-feedback" class="hidden mb-6 rounded-2xl border p-4 text-sm" role="status" aria-live="polite"></div>

              <form id="consultation-form" onsubmit="handleConsultationSubmit(event)" class="space-y-5" novalidate>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div>
                    <label for="client-name" class="block text-sm font-bold text-brandblack mb-1.5" data-i18n="field_name">Nama Lengkap *</label>
                    <input
                      type="text"
                      id="client-name"
                      name="name"
                      required
                      placeholder="Contoh: Budi Santoso"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-brandblack focus:ring-2 focus:ring-brandgold/50 outline-none text-sm transition"
                    />
                  </div>
                  <div>
                    <label for="client-company" class="block text-sm font-bold text-brandblack mb-1.5" data-i18n="field_company">Nama Perusahaan / Usaha</label>
                    <input
                      type="text"
                      id="client-company"
                      name="company"
                      placeholder="Contoh: PT Maju Jaya / Toko Mas..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-brandblack focus:ring-2 focus:ring-brandgold/50 outline-none text-sm transition"
                    />
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div>
                    <label for="client-email" class="block text-sm font-bold text-brandblack mb-1.5">Email *</label>
                    <input
                      type="email"
                      id="client-email"
                      name="email"
                      required
                      placeholder="nama@perusahaan.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-brandblack focus:ring-2 focus:ring-brandgold/50 outline-none text-sm transition"
                    />
                  </div>
                  <div>
                    <label for="client-phone" class="block text-sm font-bold text-brandblack mb-1.5" data-i18n="field_phone">No. WhatsApp / Telepon *</label>
                    <input
                      type="tel"
                      id="client-phone"
                      name="phone"
                      required
                      placeholder="0812xxxxxxxx"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-brandblack focus:ring-2 focus:ring-brandgold/50 outline-none text-sm transition"
                    />
                  </div>
                </div>

                <div>
                  <label for="client-service" class="block text-sm font-bold text-brandblack mb-1.5" data-i18n="field_service">Layanan yang Dibutuhkan *</label>
                  <select
                    id="client-service"
                    name="service"
                    required
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white focus:border-brandblack focus:ring-2 focus:ring-brandgold/50 outline-none text-sm transition"
                  >
                    <option value="" disabled selected data-i18n="opt_default">Pilih salah satu layanan...</option>
                    <option value="Jasa Legalitas Usaha" data-i18n="opt_legal">Jasa Legalitas Usaha (PT, Yayasan, CV Perorangan, NIB, OSS, NPWP &amp; Akta Notaris)</option>
                    <option value="Konsultan Pajak Terpadu" data-i18n="opt_tax">Konsultan Pajak Terpadu (Perhitungan, Pelaporan &amp; Pembayaran Pajak)</option>
                    <option value="Sistem Manajemen ERP Odoo" data-i18n="opt_erp">Sistem Manajemen ERP Odoo (Implementasi &amp; Kustomisasi)</option>
                    <option value="Layanan VISA (ITAS) & Kemenaker" data-i18n="opt_visa">Layanan VISA (ITAS) &amp; Kemenaker</option>
                    <option value="Konsultan Akuntansi" data-i18n="opt_acc">Konsultan Akuntansi (Profit &amp; Loss, Neraca &amp; Laporan Tahunan)</option>
                  </select>
                </div>

                <div>
                  <label for="client-message" class="block text-sm font-bold text-brandblack mb-1.5" data-i18n="field_message">Catatan / Detail Kebutuhan</label>
                  <textarea
                    id="client-message"
                    name="message"
                    rows="4"
                    placeholder="Ceritakan secara singkat kebutuhan bisnis Anda..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-brandblack focus:ring-2 focus:ring-brandgold/50 outline-none text-sm transition resize-y"
                  ></textarea>
                </div>

                <button
                  type="submit"
                  class="w-full py-3.5 px-6 rounded-2xl bg-brandblack hover:bg-brandblack-light text-brandgold font-bold text-sm sm:text-base shadow-md border border-brandgold/40 transition-all flex items-center justify-center gap-2"
                  data-i18n="btn_submit"
                >
                  Kirim Permintaan Konsultasi
                  <svg class="w-4 h-4 text-brandgold" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8" />
                  </svg>
                </button>
              </form>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer class="bg-brandblack-dark text-slate-300 py-10 border-t border-brandgold/20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
      <div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
        <div class="flex items-center gap-3">
          <div class="h-12 px-3 rounded-2xl bg-white flex items-center justify-center border border-brandgold/40 shrink-0">
            <span class="harizon-logo-slot inline-flex items-center justify-center"></span>
          </div>
          <div>
            <span class="font-bold text-white text-sm sm:text-base">PT. Harizon Konsultan Bisnis Indonesia</span>
            <span class="block text-xs text-slate-400">Jalan Singosari Raya No.27 • +62 812-8845-9467</span>
          </div>
        </div>

        <!-- Optional Local Logo File Override -->
        <div class="flex flex-wrap items-center gap-2 text-xs">
          <label for="custom-logo-input" class="cursor-pointer px-3 py-2 rounded-xl bg-brandblack-light hover:bg-brandblack text-brandgold border border-brandgold/35 font-semibold transition" data-i18n="logo_upload_btn">
            Ganti File Logo (.PNG/.JPG/.SVG)
          </label>
          <input id="custom-logo-input" type="file" accept="image/*" class="hidden" onchange="handleCustomLogoUpload(event)" />
          <button type="button" id="reset-logo-btn" onclick="resetCustomLogo()" class="hidden px-3 py-2 rounded-xl bg-white/10 hover:bg-white/20 text-white font-semibold transition" data-i18n="logo_reset_btn">
            Reset Logo Bawaan
          </button>
        </div>
      </div>

      <div class="pt-5 border-t border-white/10 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs sm:text-sm text-slate-400">
        <span>PT. Harizon Konsultan Bisnis Indonesia • Harizon International</span>
        <span data-i18n="footer_copy">© 2026 PT. Harizon Konsultan Bisnis Indonesia. Seluruh hak cipta dilindungi.</span>
      </div>
    </div>
  </footer>

  <!-- Interactive UI & Language Switcher Script -->
  <script>
    const translations = {
      id: {
        nav_sub: 'One-Stop Business Consultancy',
        nav_about: 'Tentang Kami',
        nav_services: 'Layanan',
        nav_projects: 'Proyek & Klien',
        nav_why: 'Keunggulan',
        nav_contact: 'Kontak',
        hero_badge: 'Mitra Konsultan Bisnis Terpadu di Indonesia',
        hero_title_1: 'Solusi Bisnis Terpercaya untuk',
        hero_title_2: 'Legalitas, Pajak, Akuntansi, Visa & ERP Odoo',
        hero_desc: 'PT. Harizon Konsultan Bisnis Indonesia mendampingi pelaku usaha lokal dan investor asing (PT PMA) sejak pendirian badan usaha, kepatuhan pajak & laporan keuangan, pengurusan VISA/ITAS & Kemenaker, hingga implementasi sistem ERP Odoo.',
        cta_consult: 'Konsultasi Sekarang',
        cta_services: 'Lihat Layanan',
        card_kicker: 'Cakupan Layanan Terpadu',
        card_heading: '5 Pilar Pendampingan Bisnis',
        pillar_1: 'Legalitas PT, Yayasan, CV Perorangan, NIB, OSS, NPWP & Akta Notaris',
        pillar_2: 'Konsultan Pajak Bulanan & Tahunan (Perhitungan, Pelaporan & Pembayaran)',
        pillar_3: 'Sistem Manajemen ERP Berbasis Odoo (Implementasi & Kustomisasi)',
        pillar_4: 'Pengurusan VISA / ITAS Tenaga Kerja Asing & Dokumen Kemenaker',
        pillar_5: 'Akuntansi Profesional: Profit & Loss, Neraca & Laporan Tahunan',
        card_footer_left: 'Kemitraan Notaris & Tim Ahli',
        card_footer_right: 'Lokal & PT PMA',
        about_kicker: 'Tentang Kami',
        about_title: 'Mitra Strategis Pertumbuhan Bisnis Lokal & Investor Asing (PT PMA)',
        about_desc: 'PT. Harizon Konsultan Bisnis Indonesia hadir menyatukan kepatuhan hukum, pengelolaan perpajakan dan akuntansi, pengurusan keimigrasian serta ketenagakerjaan WNA, hingga transformasi digital berbasis ERP Odoo dalam satu ekosistem layanan yang terarah, transparan, dan akuntabel.',
        vision_title: 'Visi Perusahaan',
        vision_desc: 'Menjadi konsultan bisnis terpadu yang paling tepercaya di Indonesia dalam mendukung legalitas, kepatuhan fiskal, tata kelola keuangan, serta transformasi digital perusahaan lokal maupun PT PMA secara berkelanjutan.',
        mission_title: 'Misi Utama',
        mission_1: '<strong>Transparansi & Kepatuhan:</strong> Menjalankan setiap proses perizinan, perpajakan, dan keimigrasian sesuai regulasi yang berlaku secara jelas dan terukur.',
        mission_2: '<strong>Akurasi Finansial:</strong> Menyajikan pembukuan, laporan laba rugi (Profit & Loss), dan pelaporan pajak yang tepat waktu untuk pengambilan keputusan bisnis.',
        mission_3: '<strong>Transformasi Digital:</strong> Mendorong efisiensi operasional melalui implementasi dan kustomisasi sistem ERP Odoo yang relevan dengan kebutuhan usaha.',
        services_kicker: 'Layanan & Produk Kami',
        services_title: '5 Layanan Inti untuk Menopang Operasional Perusahaan',
        services_desc: 'Dirancang untuk menjawab kebutuhan legalitas awal, kepatuhan pajak, akuntansi, keimigrasian tenaga kerja asing, hingga sistem manajemen terintegrasi.',
        srv1_title: 'Jasa Legalitas Usaha',
        srv1_desc: 'Pendampingan legalitas awal untuk pendirian PT, Yayasan, dan CV Perorangan lengkap dengan pengurusan NIB, OSS, dan NPWP, serta kemitraan resmi dengan Notaris untuk pembuatan Akta Perusahaan dan perubahannya.',
        srv1_tags: 'PT • Yayasan • CV Perorangan • NIB & OSS • NPWP • Akta Notaris',
        srv2_title: 'Konsultan Pajak Terpadu',
        srv2_desc: 'Layanan konsultasi pajak menyeluruh mulai dari perhitungan, pelaporan masa (bulanan) dan tahunan, hingga pendampingan pembayaran dari seluruh lingkup pajak perusahaan dan badan usaha.',
        srv2_tags: 'Perhitungan • Pelaporan Masa & Tahunan • Pembayaran Semua Lingkup Pajak',
        srv3_title: 'Sistem Manajemen ERP Odoo',
        srv3_desc: 'Implementasi dan kustomisasi sistem manajemen perusahaan berbasis Odoo untuk mengintegrasikan alur operasional, stok, penjualan, dan keuangan, dilengkapi pelatihan tim serta dukungan berkelanjutan.',
        srv3_tags: 'Implementasi Odoo • Kustomisasi • Pelatihan Tim • Dukungan Teknis',
        srv4_title: 'Layanan VISA (ITAS) & Kemenaker',
        srv4_desc: 'Pengurusan VISA dan Izin Tinggal Terbatas (ITAS) bagi warga negara asing (foreigner) beserta pengurusan dokumen ketenagakerjaan resmi di Kementerian Ketenagakerjaan (Kemenaker) secara terstruktur.',
        srv4_tags: 'VISA & ITAS WNA • Pengurusan Kemenaker • Perpanjangan & Kepatuhan',
        srv5_title: 'Konsultan Akuntansi',
        srv5_desc: 'Layanan pembukuan dan penyusunan laporan keuangan yang rapi serta standar, mencakup pembuatan Laporan Laba Rugi (Profit and Loss), Neraca, dan Laporan Keuangan Tahunan untuk evaluasi kinerja, kebutuhan perbankan, maupun pelaporan manajemen.',
        srv5_tags: 'Laporan Laba Rugi (Profit & Loss) • Neraca Keuangan • Laporan Keuangan Tahunan',
        projects_kicker: 'Portofolio & Kepercayaan Klien',
        projects_title: 'Proyek & Klien Kami',
        projects_desc: 'Perusahaan dan yayasan yang telah mempercayakan kebutuhan legalitas, perpajakan, akuntansi, keimigrasian, maupun sistem manajemen bisnis kepada PT. Harizon Konsultan Bisnis Indonesia.',
        proj_badge: 'PT. Harizon Konsultan Bisnis Indonesia',
        why_kicker: 'Keunggulan Kami',
        why_title: 'Mengapa Memilih PT. Harizon Konsultan Bisnis Indonesia?',
        why_sub: 'Pendekatan terintegrasi yang menghemat waktu koordinasi lintas vendor dan menjaga kepatuhan usaha Anda.',
        why1_title: 'Solusi Satu Pintu',
        why1_desc: 'Legalitas, pajak, akuntansi, VISA/Kemenaker, hingga ERP Odoo terkelola selaras dalam satu mitra konsultan.',
        why2_title: 'Kemitraan Notaris',
        why2_desc: 'Bekerja sama dengan Notaris untuk penerbitan Akta Perusahaan yang sah dan sesuai ketentuan hukum.',
        why3_title: 'Kepatuhan & Ketelitian',
        why3_desc: 'Perhitungan pajak, pelaporan, dan penyusunan Profit & Loss serta laporan tahunan dikerjakan secara teliti.',
        why4_title: 'Siap Skala Bisnis',
        why4_desc: 'Mendukung usaha rintisan, badan usaha lokal, maupun perusahaan penanaman modal asing (PT PMA) dengan sistem ERP Odoo.',
        contact_kicker: 'Hubungi Kami',
        contact_title: 'Jadwalkan Konsultasi Bisnis Anda',
        contact_desc: 'Sampaikan kebutuhan legalitas, perpajakan, akuntansi, VISA/Kemenaker, atau ERP Odoo perusahaan Anda. Tim kami siap membantu merespons kebutuhan Anda.',
        label_address: 'Alamat Kantor',
        form_heading: 'Formulir Permintaan Konsultasi',
        form_sub: 'Lengkapi data di bawah ini untuk mengajukan pertanyaan atau penawaran layanan.',
        field_name: 'Nama Lengkap *',
        field_company: 'Nama Perusahaan / Usaha',
        field_phone: 'No. WhatsApp / Telepon *',
        field_service: 'Layanan yang Dibutuhkan *',
        opt_default: 'Pilih salah satu layanan...',
        opt_legal: 'Jasa Legalitas Usaha (PT, Yayasan, CV Perorangan, NIB, OSS, NPWP & Akta Notaris)',
        opt_tax: 'Konsultan Pajak Terpadu (Perhitungan, Pelaporan & Pembayaran Pajak)',
        opt_erp: 'Sistem Manajemen ERP Odoo (Implementasi & Kustomisasi)',
        opt_visa: 'Layanan VISA (ITAS) & Kemenaker',
        opt_acc: 'Konsultan Akuntansi (Profit & Loss, Neraca & Laporan Tahunan)',
        field_message: 'Catatan / Detail Kebutuhan',
        btn_submit: 'Kirim Permintaan Konsultasi',
        logo_upload_btn: 'Ganti File Logo (.PNG/.JPG/.SVG)',
        logo_reset_btn: 'Reset Logo Bawaan',
        footer_copy: '© 2026 PT. Harizon Konsultan Bisnis Indonesia. Seluruh hak cipta dilindungi.',
        err_required: 'Mohon lengkapi Nama Lengkap, Email, No. WhatsApp/Telepon, dan Layanan yang Dibutuhkan.',
        err_email: 'Format alamat email belum valid. Silakan periksa kembali.',
        success_msg: 'Terima kasih, <strong>{name}</strong>! Permintaan konsultasi untuk layanan <strong>{service}</strong> telah tercatat. Anda juga dapat menghubungi kami langsung melalui WhatsApp <strong>+62 812-8845-9467</strong> atau email <strong>harizonkonsultanbisnis@gmail.com</strong>.'
      },
      en: {
        nav_sub: 'One-Stop Business Consultancy',
        nav_about: 'About Us',
        nav_services: 'Services',
        nav_projects: 'Projects & Clients',
        nav_why: 'Why Us',
        nav_contact: 'Contact',
        hero_badge: 'Trusted One-Stop Business Consultancy in Indonesia',
        hero_title_1: 'Reliable Business Solutions for',
        hero_title_2: 'Legality, Tax, Accounting, Visa & Odoo ERP',
        hero_desc: 'PT. Harizon Konsultan Bisnis Indonesia supports local businesses and foreign investors (PT PMA) from company setup, tax compliance & financial statements, VISA/ITAS & Ministry of Manpower (Kemenaker) permits, to Odoo ERP implementation.',
        cta_consult: 'Consult Now',
        cta_services: 'Explore Services',
        card_kicker: 'Integrated Service Scope',
        card_heading: '5 Core Advisory Pillars',
        pillar_1: 'PT, Foundation (Yayasan), Sole CV, NIB, OSS, NPWP & Notary Deeds (Akta)',
        pillar_2: 'Monthly & Annual Tax Advisory (Calculation, Filing & Payment)',
        pillar_3: 'Odoo-Based ERP Management System (Implementation & Customization)',
        pillar_4: 'Foreigner VISA / ITAS Processing & Kemenaker Work Permits',
        pillar_5: 'Accounting Advisory: Profit & Loss, Balance Sheet & Annual Reports',
        card_footer_left: 'Notary Partnership & Specialists',
        card_footer_right: 'Local & PT PMA',
        about_kicker: 'About Us',
        about_title: 'Strategic Partner for Local Enterprises & Foreign Investors (PT PMA)',
        about_desc: 'PT. Harizon Konsultan Bisnis Indonesia brings together legal compliance, tax and accounting management, foreign worker immigration & manpower licensing, and Odoo ERP digital transformation under one transparent, accountable roof.',
        vision_title: 'Our Vision',
        vision_desc: 'To be Indonesia’s most trusted integrated business consultancy in supporting legal certainty, tax compliance, sound financial governance, and sustainable digital transformation for local and PT PMA companies.',
        mission_title: 'Core Mission',
        mission_1: '<strong>Transparency & Compliance:</strong> Execute licensing, tax, and immigration procedures clearly and accurately in line with Indonesian regulations.',
        mission_2: '<strong>Financial Accuracy:</strong> Deliver timely bookkeeping, Profit & Loss statements, and tax filings to support confident business decisions.',
        mission_3: '<strong>Digital Transformation:</strong> Drive operational efficiency through tailored Odoo ERP system implementation and customization.',
        services_kicker: 'Our Services & Solutions',
        services_title: '5 Core Services Supporting Your Business Operations',
        services_desc: 'Designed to cover initial corporate legality, tax compliance, accounting, expatriate immigration, and integrated ERP management.',
        srv1_title: 'Corporate Legality Services',
        srv1_desc: 'Initial legal setup for PT, Yayasan (Foundations), and CV Perorangan including NIB, OSS, and NPWP registration, partnering with Notaries for Company Deeds (Akta) and amendments.',
        srv1_tags: 'PT • Yayasan • CV Perorangan • NIB & OSS • NPWP • Notary Deeds',
        srv2_title: 'Integrated Tax Consultant',
        srv2_desc: 'End-to-end tax consultancy covering tax calculations, monthly and annual filings, and payment assistance across all applicable corporate tax scopes.',
        srv2_tags: 'Tax Calculation • Monthly & Annual Filings • Full Tax Payment Support',
        srv3_title: 'Odoo ERP Management System',
        srv3_desc: 'Implementation and customization of Odoo-based ERP systems to unify operations, inventory, sales, and finance, complete with team training and ongoing support.',
        srv3_tags: 'Odoo Implementation • Customization • Team Training • Technical Support',
        srv4_title: 'VISA (ITAS) & Kemenaker Services',
        srv4_desc: 'Processing of VISA and Limited Stay Permits (ITAS) for foreign nationals alongside structured employment and legal permits at the Ministry of Manpower (Kemenaker).',
        srv4_tags: 'Foreigner VISA & ITAS • Kemenaker Processing • Renewals & Compliance',
        srv5_title: 'Accounting Consultant',
        srv5_desc: 'Structured bookkeeping and standardized financial reporting, including Profit & Loss statements, Balance Sheets, and Annual Financial Statements for performance review, banking, and management.',
        srv5_tags: 'Profit & Loss Statement • Balance Sheet • Annual Financial Report',
        projects_kicker: 'Portfolio & Client Trust',
        projects_title: 'Selected Projects & Clients',
        projects_desc: 'Companies and foundations that have entrusted their corporate legality, tax, accounting, immigration, or business management needs to PT. Harizon Konsultan Bisnis Indonesia.',
        proj_badge: 'PT. Harizon Konsultan Bisnis Indonesia',
        why_kicker: 'Why Choose Us',
        why_title: 'Why Partner with PT. Harizon Konsultan Bisnis Indonesia?',
        why_sub: 'An integrated approach that saves multi-vendor coordination time and keeps your operations compliant.',
        why1_title: 'One-Stop Solution',
        why1_desc: 'Legality, tax, accounting, VISA/Kemenaker, and Odoo ERP managed seamlessly with one consulting partner.',
        why2_title: 'Notary Partnership',
        why2_desc: 'Collaborating with Notaries to issue valid Company Deeds aligned with statutory requirements.',
        why3_title: 'Accuracy & Compliance',
        why3_desc: 'Tax calculations, filings, Profit & Loss statements, and annual reports handled with careful attention to detail.',
        why4_title: 'Built for Growth',
        why4_desc: 'Supporting startups, domestic companies, and foreign investment firms (PT PMA) with scalable Odoo ERP.',
        contact_kicker: 'Contact Us',
        contact_title: 'Schedule Your Business Consultation',
        contact_desc: 'Share your corporate legality, tax, accounting, VISA/Kemenaker, or Odoo ERP needs. Our team is ready to assist you.',
        label_address: 'Office Address',
        form_heading: 'Consultation Request Form',
        form_sub: 'Complete the form below to ask questions or request a service proposal.',
        field_name: 'Full Name *',
        field_company: 'Company / Business Name',
        field_phone: 'WhatsApp / Phone Number *',
        field_service: 'Required Service *',
        opt_default: 'Select a service...',
        opt_legal: 'Corporate Legality Services (PT, Yayasan, CV Perorangan, NIB, OSS, NPWP & Notary Deeds)',
        opt_tax: 'Integrated Tax Consultant (Calculation, Filing & Tax Payment)',
        opt_erp: 'Odoo ERP Management System (Implementation & Customization)',
        opt_visa: 'VISA (ITAS) & Kemenaker Services',
        opt_acc: 'Accounting Consultant (Profit & Loss, Balance Sheet & Annual Reports)',
        field_message: 'Notes / Requirement Details',
        btn_submit: 'Submit Consultation Request',
        logo_upload_btn: 'Upload Custom Logo (.PNG/.JPG/.SVG)',
        logo_reset_btn: 'Reset Default Logo',
        footer_copy: '© 2026 PT. Harizon Konsultan Bisnis Indonesia. All rights reserved.',
        err_required: 'Please complete your Full Name, Email, WhatsApp/Phone Number, and Required Service.',
        err_email: 'Please enter a valid email address.',
        success_msg: 'Thank you, <strong>{name}</strong>! Your consultation request for <strong>{service}</strong> has been recorded. You can also reach us directly via WhatsApp at <strong>+62 812-8845-9467</strong> or email <strong>harizonkonsultanbisnis@gmail.com</strong>.'
      }
    };

    let currentLang = 'id';
    let customLogoUrl = null;
    const defaultLogoMarkHTML = `
      <svg class="h-8 sm:h-9 w-auto block" viewBox="0 0 272 76" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Harizon International Logo">
        <defs>
          <linearGradient id="harizonRibbonGold" x1="102" y1="6" x2="132" y2="70" gradientUnits="userSpaceOnUse">
            <stop offset="0%" stop-color="#F8D246" />
            <stop offset="52%" stop-color="#E5AE19" />
            <stop offset="100%" stop-color="#C58904" />
          </linearGradient>
        </defs>
        <!-- Bold Italic 'Har' -->
        <text x="4" y="57" fill="#0B0B0B" font-family="Inter, 'Segoe UI', Arial, sans-serif" font-size="42" font-weight="900" font-style="italic" letter-spacing="-1.7">Har</text>
        <!-- Flowing Golden Ribbon 'i' with Dot -->
        <circle cx="122" cy="14.5" r="7.6" fill="url(#harizonRibbonGold)" />
        <path
          d="M126.5 27C119 23.8 107.5 29 109.5 41.5C111.5 54 130.5 56 126.5 65.5C124 70.8 110.5 70.2 106.5 63.2C102.5 56.8 110.8 44.5 122.5 31"
          stroke="url(#harizonRibbonGold)"
          stroke-width="7.2"
          stroke-linecap="round"
          stroke-linejoin="round"
        />
        <!-- 'International' positioned cleanly right above 'zon' -->
        <text x="139" y="23.5" fill="#0B0B0B" font-family="Inter, 'Segoe UI', Arial, sans-serif" font-size="14" font-weight="700" letter-spacing="0.2">International</text>
        <!-- Bold Italic 'zon' -->
        <text x="137" y="57" fill="#0B0B0B" font-family="Inter, 'Segoe UI', Arial, sans-serif" font-size="42" font-weight="900" font-style="italic" letter-spacing="-1.7">zon</text>
      </svg>
    `;

    function renderBrandLogos() {
      const slots = document.querySelectorAll('.harizon-logo-slot');
      slots.forEach((slot) => {
        if (customLogoUrl) {
          slot.innerHTML = `<img src="${customLogoUrl}" alt="Harizon International Logo" class="h-8 sm:h-9 w-auto max-w-[180px] object-contain block" />`;
        } else {
          slot.innerHTML = defaultLogoMarkHTML;
        }
      });
    }

    function handleCustomLogoUpload(event) {
      const file = event.target.files && event.target.files[0];
      if (!file) return;
      if (customLogoUrl) {
        URL.revokeObjectURL(customLogoUrl);
      }
      customLogoUrl = URL.createObjectURL(file);
      renderBrandLogos();
      const resetBtn = document.getElementById('reset-logo-btn');
      if (resetBtn) resetBtn.classList.remove('hidden');
    }

    function resetCustomLogo() {
      if (customLogoUrl) {
        URL.revokeObjectURL(customLogoUrl);
        customLogoUrl = null;
      }
      const input = document.getElementById('custom-logo-input');
      if (input) input.value = '';
      const resetBtn = document.getElementById('reset-logo-btn');
      if (resetBtn) resetBtn.classList.add('hidden');
      renderBrandLogos();
    }

    // Initialize logo slots and default language on load
    renderBrandLogos();

    function setLanguage(lang) {
      if (!translations[lang]) return;
      currentLang = lang;
      document.documentElement.lang = lang;

      const btnId = document.getElementById('btn-lang-id');
      const btnEn = document.getElementById('btn-lang-en');

      if (lang === 'id') {
        btnId.className = 'px-2.5 py-1.5 rounded-lg text-xs font-bold transition-all bg-brandgold text-brandblack shadow-sm';
        btnEn.className = 'px-2.5 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-300 hover:text-brandgold-bright';
      } else {
        btnEn.className = 'px-2.5 py-1.5 rounded-lg text-xs font-bold transition-all bg-brandgold text-brandblack shadow-sm';
        btnId.className = 'px-2.5 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-300 hover:text-brandgold-bright';
      }

      document.querySelectorAll('[data-i18n]').forEach((el) => {
        const key = el.getAttribute('data-i18n');
        if (translations[lang][key] !== undefined) {
          el.innerHTML = translations[lang][key];
        }
      });
    }

    function toggleMobileMenu() {
      const menu = document.getElementById('mobile-menu');
      const btn = document.getElementById('mobile-menu-btn');
      const openIcon = document.getElementById('menu-icon-open');
      const closeIcon = document.getElementById('menu-icon-close');

      const isHidden = menu.classList.contains('hidden');
      if (isHidden) {
        menu.classList.remove('hidden');
        btn.setAttribute('aria-expanded', 'true');
        openIcon.classList.add('hidden');
        closeIcon.classList.remove('hidden');
      } else {
        closeMobileMenu();
      }
    }

    function closeMobileMenu() {
      const menu = document.getElementById('mobile-menu');
      const btn = document.getElementById('mobile-menu-btn');
      const openIcon = document.getElementById('menu-icon-open');
      const closeIcon = document.getElementById('menu-icon-close');

      menu.classList.add('hidden');
      btn.setAttribute('aria-expanded', 'false');
      openIcon.classList.remove('hidden');
      closeIcon.classList.add('hidden');
    }

    function handleConsultationSubmit(event) {
      event.preventDefault();
      const feedback = document.getElementById('form-feedback');
      const nameInput = document.getElementById('client-name');
      const emailInput = document.getElementById('client-email');
      const phoneInput = document.getElementById('client-phone');
      const serviceSelect = document.getElementById('client-service');

      const name = nameInput.value.trim();
      const email = emailInput.value.trim();
      const phone = phoneInput.value.trim();
      const service = serviceSelect.value;

      const t = translations[currentLang];

      if (!name || !email || !phone || !service) {
        feedback.className = 'mb-6 rounded-2xl border border-red-300 bg-red-50 text-red-800 p-4 text-sm font-medium';
        feedback.innerHTML = t.err_required;
        feedback.classList.remove('hidden');
        return;
      }

      const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!emailPattern.test(email)) {
        feedback.className = 'mb-6 rounded-2xl border border-red-300 bg-red-50 text-red-800 p-4 text-sm font-medium';
        feedback.innerHTML = t.err_email;
        feedback.classList.remove('hidden');
        return;
      }

      const selectedOption = serviceSelect.options[serviceSelect.selectedIndex];
      const serviceLabel = selectedOption ? selectedOption.text : service;

      feedback.className = 'mb-6 rounded-2xl border border-emerald-300 bg-emerald-50 text-emerald-900 p-4 text-sm leading-relaxed';
      feedback.innerHTML = t.success_msg
        .replace('{name}', name)
        .replace('{service}', serviceLabel);
      feedback.classList.remove('hidden');

      event.target.reset();
    }
  </script>
</body>
</html>
