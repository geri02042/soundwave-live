<!DOCTYPE html>
<html lang="id" class="dark scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SoundWave Live — Transaksi Tiket Konser Realtime</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Space Grotesk -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Space Grotesk', 'sans-serif'],
                    },
                    colors: {
                        dark: {
                            950: '#07070b',
                            900: '#0d0d14',
                            800: '#14141f',
                            700: '#1f1f2e',
                        },
                        neon: {
                            purple: '#a855f7',
                            cyan: '#06b6d4',
                            pink: '#ec4899',
                            green: '#10b981'
                        }
                    },
                    animation: {
                        'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                        'float': 'float 6s ease-in-out infinite',
                        'slide-in': 'slideIn 0.4s cubic-bezier(0.16, 1, 0.3, 1) forwards',
                        'fade-out': 'fadeOut 0.4s ease forwards',
                    },
                    keyframes: {
                        float: {
                            '0%, 100%': { transform: 'translateY(0)' },
                            '50%': { transform: 'translateY(-8px)' },
                        },
                        slideIn: {
                            '0%': { transform: 'translateX(-100%)', opacity: '0' },
                            '100%': { transform: 'translateX(0)', opacity: '1' },
                        },
                        fadeOut: {
                            '0%': { opacity: '1', transform: 'translateY(0)' },
                            '100%': { opacity: '0', transform: 'translateY(10px)' },
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom Dark Scrollbar & Glow Effects */
        body {
            background-color: #07070b;
            color: #f3f4f6;
            overflow-x: hidden;
        }
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0d0d14;
        }
        ::-webkit-scrollbar-thumb {
            background: #2d2d44;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #a855f7;
        }
        .glass-panel {
            background: rgba(20, 20, 31, 0.72);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }
        .neon-border-purple {
            box-shadow: 0 0 20px rgba(168, 85, 247, 0.25);
        }
        .neon-border-cyan {
            box-shadow: 0 0 20px rgba(6, 182, 212, 0.25);
        }
        .neon-text-gradient {
            background: linear-gradient(135deg, #06b6d4 0%, #a855f7 50%, #ec4899 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .bg-grid-pattern {
            background-size: 40px 40px;
            background-image: linear-gradient(to right, rgba(255, 255, 255, 0.03) 1px, transparent 1px),
                              linear-gradient(to bottom, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
        }
        .venue-zone {
            transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
            cursor: pointer;
        }
        .venue-zone:hover {
            filter: brightness(1.25);
            transform: scale(1.02);
        }
        .venue-zone.selected {
            stroke: #ffffff;
            stroke-width: 3px;
            filter: drop-shadow(0 0 12px rgba(255, 255, 255, 0.6));
        }
        .stock-flash {
            animation: flashRed 0.6s ease;
        }
        @keyframes flashRed {
            0%, 100% { color: inherit; }
            50% { color: #f43f5e; transform: scale(1.1); }
        }
    </style>
</head>
<body class="bg-dark-950 text-gray-100 bg-grid-pattern min-h-screen flex flex-col">

    <!-- ==================== HEADER / NAVBAR ==================== -->
    <header class="sticky top-0 z-40 glass-panel border-b border-white/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 md:h-20">
                <!-- Logo -->
                <a href="#" onclick="switchTab('konser')" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-neon-cyan via-neon-purple to-neon-pink p-[2px] shadow-lg shadow-neon-purple/20">
                        <div class="w-full h-full bg-dark-950 rounded-[10px] flex items-center justify-center">
                            <i data-lucide="audio-waveform" class="w-5 h-5 text-neon-cyan group-hover:scale-110 transition-transform"></i>
                        </div>
                    </div>
                    <div>
                        <span class="font-display font-bold text-xl tracking-tight text-white">SoundWave<span class="text-neon-purple">.</span></span>
                        <span class="block text-[10px] font-semibold tracking-widest text-neon-cyan uppercase -mt-1">Live Tickets</span>
                    </div>
                </a>

                <!-- Navigasi Desktop -->
                <nav class="hidden md:flex items-center gap-2 bg-dark-900/80 p-1.5 rounded-xl border border-white/5">
                    <button onclick="switchTab('konser')" id="nav-konser" class="nav-btn px-4 py-2 rounded-lg text-sm font-medium transition-all bg-white/10 text-white shadow-sm">
                        Konser & Tiket
                    </button>
                    <button onclick="switchTab('tiket-saya')" id="nav-tiket-saya" class="nav-btn px-4 py-2 rounded-lg text-sm font-medium transition-all text-gray-400 hover:text-white flex items-center gap-2">
                        Tiket Saya
                        <span id="my-ticket-badge" class="hidden px-1.5 py-0.5 text-[10px] font-bold bg-neon-pink text-white rounded-full">0</span>
                    </button>
                    <button onclick="switchTab('live-status')" id="nav-live-status" class="nav-btn px-4 py-2 rounded-lg text-sm font-medium transition-all text-gray-400 hover:text-white">
                        Live Status
                    </button>
                </nav>

                <!-- Indikator LIVE & Mobile Menu Button -->
                <div class="flex items-center gap-3">
                    <div class="flex items-center gap-2 px-3 py-1.5 rounded-full bg-emerald-500/10 border border-emerald-500/30">
                        <span class="relative flex h-2.5 w-2.5">
                            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                            <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-500"></span>
                        </span>
                        <span class="text-xs font-bold tracking-wider text-emerald-400">LIVE</span>
                        <span class="hidden sm:inline text-[11px] text-emerald-400/70 border-l border-emerald-500/30 pl-2" id="live-viewers">1,284 online</span>
                    </div>
                </div>
            </div>
        </div>

        <!-- Mobile Navigasi Tab -->
        <div class="flex md:hidden border-t border-white/5 bg-dark-900/90 px-2 py-2 gap-1">
            <button onclick="switchTab('konser')" id="mnav-konser" class="flex-1 py-2 text-xs font-semibold rounded-lg bg-white/10 text-white">Konser</button>
            <button onclick="switchTab('tiket-saya')" id="mnav-tiket-saya" class="flex-1 py-2 text-xs font-semibold rounded-lg text-gray-400 flex items-center justify-center gap-1.5">
                Tiket Saya <span id="m-my-ticket-badge" class="hidden px-1.5 py-0.5 text-[10px] bg-neon-pink text-white rounded-full">0</span>
            </button>
            <button onclick="switchTab('live-status')" id="mnav-live-status" class="flex-1 py-2 text-xs font-semibold rounded-lg text-gray-400">Live Status</button>
        </div>
    </header>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 md:py-10">

        <!-- TAB 1: KONSER, VENUE & CHECKOUT -->
        <section id="tab-konser" class="space-y-10">
            
            <!-- HERO SECTION -->
            <div class="relative rounded-3xl overflow-hidden border border-white/10 neon-border-purple">
                <!-- Background Visual Gradient -->
                <div class="absolute inset-0 bg-gradient-to-br from-purple-900/50 via-dark-900 to-cyan-900/40 z-0"></div>
                <div class="absolute -top-24 -right-24 w-96 h-96 bg-neon-purple/20 rounded-full blur-3xl"></div>
                <div class="absolute -bottom-24 -left-24 w-96 h-96 bg-neon-cyan/20 rounded-full blur-3xl"></div>
                
                <div class="relative z-10 p-6 sm:p-10 lg:p-12 flex flex-col lg:flex-row items-start lg:items-center justify-between gap-8">
                    <div class="max-w-2xl space-y-5">
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 backdrop-blur-md border border-white/15 text-xs font-medium text-neon-cyan">
                            <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
                            Konser Musik Elektronik Terbesar Tahun Ini
                        </div>
                        <h1 class="font-display text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight leading-tight">
                            Neon Pulse <br>
                            <span class="neon-text-gradient">Festival 2026</span>
                        </h1>
                        <div class="flex flex-wrap items-center gap-y-2 gap-x-5 text-sm text-gray-300">
                            <span class="flex items-center gap-2">
                                <i data-lucide="calendar" class="w-4 h-4 text-neon-pink"></i>
                                Sabtu, 30 Januari 2027 • 18:00 WIB
                            </span>
                            <span class="flex items-center gap-2">
                                <i data-lucide="map-pin" class="w-4 h-4 text-neon-cyan"></i>
                                GBK Stadium, Jakarta
                            </span>
                        </div>
                        <div class="pt-2 flex flex-wrap gap-3">
                            <a href="#area-pemesanan" class="px-6 py-3.5 rounded-xl bg-gradient-to-r from-neon-purple to-neon-pink text-white font-semibold text-sm shadow-lg shadow-neon-purple/30 hover:opacity-90 hover:scale-[1.02] transition-all flex items-center gap-2">
                                <i data-lucide="ticket" class="w-4 h-4"></i>
                                Pesan Tiket Sekarang
                            </a>
                            <a href="#peta-venue" class="px-6 py-3.5 rounded-xl bg-white/5 hover:bg-white/10 border border-white/15 text-white font-semibold text-sm transition-all flex items-center gap-2">
                                <i data-lucide="map" class="w-4 h-4"></i>
                                Lihat Peta Kursi
                            </a>
                        </div>
                    </div>

                    <!-- Countdown Timer Card -->
                    <div class="w-full lg:w-auto glass-panel rounded-2xl p-6 border border-white/15">
                        <p class="text-xs font-semibold uppercase tracking-widest text-gray-400 mb-3 text-center">Menuju Gerbang Dibuka</p>
                        <div class="grid grid-cols-4 gap-3 text-center" id="hero-countdown">
                            <div class="bg-dark-950/80 border border-white/10 rounded-xl p-3 min-w-[64px]">
                                <span id="cd-days" class="font-display text-2xl sm:text-3xl font-bold text-white">31</span>
                                <span class="block text-[10px] text-gray-400 uppercase mt-1">Hari</span>
                            </div>
                            <div class="bg-dark-950/80 border border-white/10 rounded-xl p-3 min-w-[64px]">
                                <span id="cd-hours" class="font-display text-2xl sm:text-3xl font-bold text-neon-cyan">08</span>
                                <span class="block text-[10px] text-gray-400 uppercase mt-1">Jam</span>
                            </div>
                            <div class="bg-dark-950/80 border border-white/10 rounded-xl p-3 min-w-[64px]">
                                <span id="cd-mins" class="font-display text-2xl sm:text-3xl font-bold text-neon-purple">45</span>
                                <span class="block text-[10px] text-gray-400 uppercase mt-1">Menit</span>
                            </div>
                            <div class="bg-dark-950/80 border border-white/10 rounded-xl p-3 min-w-[64px]">
                                <span id="cd-secs" class="font-display text-2xl sm:text-3xl font-bold text-neon-pink">12</span>
                                <span class="block text-[10px] text-gray-400 uppercase mt-1">Detik</span>
                            </div>
                        </div>
                        <div class="mt-4 pt-3 border-t border-white/10 flex items-center justify-between text-xs text-gray-400">
                            <span>Status Penjualan:</span>
                            <span class="text-emerald-400 font-semibold flex items-center gap-1">
                                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
                                High Demand
                            </span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- PETA VENUE INTERAKTIF -->
            <div id="peta-venue" class="glass-panel rounded-3xl p-6 sm:p-8 border border-white/10">
                <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-6">
                    <div>
                        <h2 class="font-display text-2xl font-bold text-white flex items-center gap-2.5">
                            <i data-lucide="compass" class="w-6 h-6 text-neon-cyan"></i>
                            Peta Venue Interaktif
                        </h2>
                        <p class="text-sm text-gray-400 mt-1">Klik salah satu zona di bawah untuk memilih kategori tiket secara langsung.</p>
                    </div>
                    <!-- Legend -->
                    <div class="flex flex-wrap items-center gap-4 text-xs">
                        <span class="flex items-center gap-1.5"><span class="w-3 h-3 rounded-full bg-emerald-500"></span> Tersedia</span>
                        <span class="flex items-center gap-1.5"><span class="w-3 h-3 rounded-full bg-amber-500"></span> Hampir Habis (&lt;25%)</span>
                        <span class="flex items-center gap-1.5"><span class="w-3 h-3 rounded-full bg-rose-500"></span> Terjual Habis</span>
                    </div>
                </div>

                <!-- SVG Stage & Zones -->
                <div class="w-full overflow-hidden rounded-2xl bg-dark-950/90 border border-white/10 p-4 sm:p-8 flex flex-col items-center">
                    <svg viewBox="0 0 800 420" class="w-full max-w-3xl h-auto select-none">
                        <defs>
                            <linearGradient id="stageGrad" x1="0%" y1="0%" x2="100%" y2="0%">
                                <stop offset="0%" style="stop-color:#06b6d4;stop-opacity:0.9" />
                                <stop offset="50%" style="stop-color:#a855f7;stop-opacity:0.9" />
                                <stop offset="100%" style="stop-color:#ec4899;stop-opacity:0.9" />
                            </linearGradient>
                            <filter id="glow">
                                <feGaussianBlur stdDeviation="4" result="coloredBlur"/>
                                <feMerge>
                                    <feMergeNode in="coloredBlur"/>
                                    <feMergeNode in="SourceGraphic"/>
                                </feMerge>
                            </filter>
                        </defs>

                        <!-- PANGGUNG UTAMA -->
                        <rect x="200" y="20" width="400" height="55" rx="12" fill="url(#stageGrad)" filter="url(#glow)" />
                        <text x="400" y="53" text-anchor="middle" fill="#ffffff" font-family="Space Grotesk, sans-serif" font-weight="700" font-size="18" letter-spacing="4">MAIN STAGE</text>

                        <!-- VIP FRONT ROW -->
                        <g id="zone-vip" class="venue-zone" onclick="selectZone('vip')">
                            <rect x="220" y="95" width="360" height="65" rx="10" fill="#a855f7" fill-opacity="0.35" stroke="#a855f7" stroke-width="2" />
                            <text x="400" y="124" text-anchor="middle" fill="#ffffff" font-weight="700" font-size="15">VIP FRONT ROW</text>
                            <text id="map-status-vip" x="400" y="145" text-anchor="middle" fill="#e9d5ff" font-size="12">Memuat...</text>
                        </g>

                        <!-- CAT 1 STANDING -->
                        <g id="zone-cat1" class="venue-zone" onclick="selectZone('cat1')">
                            <rect x="160" y="178" width="480" height="75" rx="10" fill="#06b6d4" fill-opacity="0.3" stroke="#06b6d4" stroke-width="2" />
                            <text x="400" y="212" text-anchor="middle" fill="#ffffff" font-weight="700" font-size="15">CAT 1 STANDING</text>
                            <text id="map-status-cat1" x="400" y="233" text-anchor="middle" fill="#cffafe" font-size="12">Memuat...</text>
                        </g>

                        <!-- CAT 2 SEATED (Left & Right merged visually) -->
                        <g id="zone-cat2" class="venue-zone" onclick="selectZone('cat2')">
                            <rect x="80" y="272" width="310" height="75" rx="10" fill="#ec4899" fill-opacity="0.28" stroke="#ec4899" stroke-width="2" />
                            <rect x="410" y="272" width="310" height="75" rx="10" fill="#ec4899" fill-opacity="0.28" stroke="#ec4899" stroke-width="2" />
                            <text x="235" y="306" text-anchor="middle" fill="#ffffff" font-weight="700" font-size="14">CAT 2 SEATED (A)</text>
                            <text x="565" y="306" text-anchor="middle" fill="#ffffff" font-weight="700" font-size="14">CAT 2 SEATED (B)</text>
                            <text id="map-status-cat2-a" x="235" y="327" text-anchor="middle" fill="#fce7f3" font-size="12">Memuat...</text>
                            <text id="map-status-cat2-b" x="565" y="327" text-anchor="middle" fill="#fce7f3" font-size="12">Memuat...</text>
                        </g>

                        <!-- FESTIVAL PASS -->
                        <g id="zone-festival" class="venue-zone" onclick="selectZone('festival')">
                            <rect x="120" y="365" width="560" height="45" rx="10" fill="#10b981" fill-opacity="0.25" stroke="#10b981" stroke-width="2" />
                            <text x="400" y="393" text-anchor="middle" fill="#ffffff" font-weight="700" font-size="14">FESTIVAL PASS • <tspan id="map-status-festival" font-weight="400" fill="#d1fae5">Memuat...</tspan></text>
                        </g>
                    </svg>
                </div>
            </div>

            <!-- KATALOG TIKET & PANEL CHECKOUT -->
            <div id="area-pemesanan" class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                
                <!-- Kiri: 4 Kategori Tiket Realtime (7 cols) -->
                <div class="lg:col-span-7 space-y-4">
                    <div class="flex items-center justify-between mb-2">
                        <h2 class="font-display text-2xl font-bold text-white flex items-center gap-2.5">
                            <i data-lucide="layers" class="w-6 h-6 text-neon-purple"></i>
                            Pilih Kategori Tiket
                        </h2>
                        <span class="text-xs text-gray-400">Kuota update otomatis</span>
                    </div>

                    <div id="ticket-catalog" class="space-y-4">
                        <!-- Diisi oleh JavaScript -->
                    </div>
                </div>

                <!-- Kanan: Panel Checkout Realtime (5 cols) -->
                <div class="lg:col-span-5 lg:sticky lg:top-24">
                    <div class="glass-panel rounded-3xl p-6 border border-white/15 neon-border-cyan space-y-6">
                        <div class="flex items-center justify-between border-b border-white/10 pb-4">
                            <h3 class="font-display text-xl font-bold text-white">Ringkasan Pesanan</h3>
                            <span id="cart-item-count" class="px-2.5 py-1 rounded-full bg-neon-cyan/20 text-neon-cyan text-xs font-bold">0 Tiket</span>
                        </div>

                        <!-- Daftar Tiket Terpilih -->
                        <div id="cart-summary-list" class="space-y-2.5 text-sm">
                            <div class="text-center py-6 text-gray-500 border border-dashed border-white/10 rounded-xl">
                                Belum ada tiket dipilih.<br>Silakan klik tombol <strong class="text-white">+</strong> pada kategori.
                            </div>
                        </div>

                        <!-- Rincian Harga -->
                        <div class="space-y-2 pt-4 border-t border-white/10 text-sm">
                            <div class="flex justify-between text-gray-400">
                                <span>Subtotal Tiket</span>
                                <span id="summary-subtotal" class="text-white font-medium">Rp 0</span>
                            </div>
                            <div class="flex justify-between text-gray-400">
                                <span>Biaya Admin & Layanan (5%)</span>
                                <span id="summary-admin" class="text-white font-medium">Rp 0</span>
                            </div>
                            <div class="flex justify-between text-lg font-bold pt-2 border-t border-white/10">
                                <span class="text-white">Total Bayar</span>
                                <span id="summary-total" class="text-neon-cyan font-display">Rp 0</span>
                            </div>
                        </div>

                        <!-- Form Data Pemesan -->
                        <form id="checkout-form" onsubmit="handleCheckout(event)" class="space-y-4 pt-2">
                            <h4 class="text-xs font-bold uppercase tracking-wider text-gray-400">Data Pemesan</h4>
                            <div>
                                <input type="text" id="buyer-name" required placeholder="Nama Lengkap (sesuai KTP)" class="w-full px-4 py-3 rounded-xl bg-dark-950/80 border border-white/10 focus:border-neon-purple focus:outline-none focus:ring-1 focus:ring-neon-purple text-sm text-white placeholder-gray-500">
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <input type="email" id="buyer-email" required placeholder="Alamat Email" class="w-full px-4 py-3 rounded-xl bg-dark-950/80 border border-white/10 focus:border-neon-purple focus:outline-none focus:ring-1 focus:ring-neon-purple text-sm text-white placeholder-gray-500">
                                <input type="tel" id="buyer-phone" required placeholder="No. WhatsApp (08...)" class="w-full px-4 py-3 rounded-xl bg-dark-950/80 border border-white/10 focus:border-neon-purple focus:outline-none focus:ring-1 focus:ring-neon-purple text-sm text-white placeholder-gray-500">
                            </div>

                            <!-- Metode Pembayaran -->
                            <div class="space-y-2 pt-1">
                                <h4 class="text-xs font-bold uppercase tracking-wider text-gray-400">Metode Pembayaran</h4>
                                <div class="grid grid-cols-3 gap-2">
                                    <label class="cursor-pointer">
                                        <input type="radio" name="payment-method" value="QRIS" checked class="peer sr-only">
                                        <div class="p-3 rounded-xl border border-white/10 bg-dark-950/60 peer-checked:border-neon-cyan peer-checked:bg-neon-cyan/10 text-center transition-all">
                                            <i data-lucide="qr-code" class="w-5 h-5 mx-auto mb-1 text-neon-cyan"></i>
                                            <span class="text-xs font-semibold block">QRIS</span>
                                        </div>
                                    </label>
                                    <label class="cursor-pointer">
                                        <input type="radio" name="payment-method" value="VA" class="peer sr-only">
                                        <div class="p-3 rounded-xl border border-white/10 bg-dark-950/60 peer-checked:border-neon-purple peer-checked:bg-neon-purple/10 text-center transition-all">
                                            <i data-lucide="building-2" class="w-5 h-5 mx-auto mb-1 text-neon-purple"></i>
                                            <span class="text-xs font-semibold block">Virtual Acc</span>
                                        </div>
                                    </label>
                                    <label class="cursor-pointer">
                                        <input type="radio" name="payment-method" value="EWALLET" class="peer sr-only">
                                        <div class="p-3 rounded-xl border border-white/10 bg-dark-950/60 peer-checked:border-neon-pink peer-checked:bg-neon-pink/10 text-center transition-all">
                                            <i data-lucide="wallet" class="w-5 h-5 mx-auto mb-1 text-neon-pink"></i>
                                            <span class="text-xs font-semibold block">E-Wallet</span>
                                        </div>
                                    </label>
                                </div>
                            </div>

                            <button type="submit" id="btn-pay" class="w-full py-3.5 rounded-xl bg-gradient-to-r from-neon-cyan via-neon-purple to-neon-pink text-white font-bold text-sm shadow-lg shadow-neon-purple/30 hover:opacity-95 active:scale-[0.98] transition-all flex items-center justify-center gap-2 disabled:opacity-40 disabled:cursor-not-allowed">
                                <i data-lucide="shield-check" class="w-4 h-4"></i>
                                Bayar Sekarang
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- TAB 2: TIKET SAYA (E-TICKET DIGITAL) -->
        <section id="tab-tiket-saya" class="hidden space-y-6">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 border-b border-white/10 pb-5">
                <div>
                    <h2 class="font-display text-3xl font-bold text-white">Tiket Saya</h2>
                    <p class="text-sm text-gray-400 mt-1">Riwayat e-ticket digital Anda tersimpan aman di browser (localStorage).</p>
                </div>
                <button onclick="switchTab('konser')" class="self-start sm:self-auto px-4 py-2 rounded-xl bg-white/10 hover:bg-white/15 text-sm font-medium transition-all flex items-center gap-2">
                    <i data-lucide="plus" class="w-4 h-4"></i> Beli Tiket Lagi
                </button>
            </div>

            <div id="my-tickets-container" class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- Diisi oleh JS -->
            </div>
        </section>

        <!-- TAB 3: LIVE STATUS & STATISTIK REALTIME -->
        <section id="tab-live-status" class="hidden space-y-6">
            <div class="border-b border-white/10 pb-5">
                <h2 class="font-display text-3xl font-bold text-white flex items-center gap-3">
                    Live Status & Traffic Server
                    <span class="px-2.5 py-1 text-xs font-bold rounded-full bg-emerald-500/20 text-emerald-400 border border-emerald-500/30">OPTIMAL</span>
                </h2>
                <p class="text-sm text-gray-400 mt-1">Pemantauan transaksi tiket Neon Pulse Festival 2026 secara realtime.</p>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                <div class="glass-panel rounded-2xl p-5 border border-white/10">
                    <span class="text-xs text-gray-400 font-medium">Total Tiket Tersisa</span>
                    <div id="stat-remaining" class="font-display text-3xl font-bold text-neon-cyan mt-2">0</div>
                </div>
                <div class="glass-panel rounded-2xl p-5 border border-white/10">
                    <span class="text-xs text-gray-400 font-medium">Total Terjual Realtime</span>
                    <div id="stat-sold" class="font-display text-3xl font-bold text-neon-purple mt-2">0</div>
                </div>
                <div class="glass-panel rounded-2xl p-5 border border-white/10">
                    <span class="text-xs text-gray-400 font-medium">Pengunjung Aktif</span>
                    <div id="stat-viewers" class="font-display text-3xl font-bold text-emerald-400 mt-2">1,284</div>
                </div>
                <div class="glass-panel rounded-2xl p-5 border border-white/10">
                    <span class="text-xs text-gray-400 font-medium">Latensi Koneksi</span>
                    <div class="font-display text-3xl font-bold text-neon-pink mt-2"><span id="stat-ping">18</span> ms</div>
                </div>
            </div>

            <div class="glass-panel rounded-3xl p-6 border border-white/10">
                <h3 class="font-display text-lg font-bold text-white mb-4">Log Transaksi Publik Terbaru</h3>
                <div id="live-status-log" class="space-y-3 max-h-96 overflow-y-auto pr-2">
                    <!-- Diisi JS -->
                </div>
            </div>
        </section>

    </main>

    <!-- ==================== FOOTER ==================== -->
    <footer class="border-t border-white/10 bg-dark-900/60 mt-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-gray-500">
            <div class="flex items-center gap-2">
                <span class="font-display font-bold text-white text-sm">SoundWave Live</span>
                <span>• © 2026 Hak Cipta Dilindungi.</span>
            </div>
            <p>Sistem Simulasi Transaksi Tiket Konser Realtime</p>
        </div>
    </footer>

    <!-- ==================== LIVE ACTIVITY FEED (Pojok Kiri Bawah) ==================== -->
    <div id="live-activity-toast-container" class="fixed bottom-4 left-4 z-30 flex flex-col gap-2 max-w-[320px] sm:max-w-sm pointer-events-none"></div>

    <!-- ==================== MODAL PEMBAYARAN ==================== -->
    <div id="payment-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 backdrop-blur-sm p-4">
        <div class="glass-panel w-full max-w-md rounded-3xl border border-white/20 p-6 sm:p-7 relative shadow-2xl neon-border-purple animate-slide-in" style="animation: none;">
            <button onclick="closePaymentModal()" class="absolute top-5 right-5 p-2 rounded-full hover:bg-white/10 text-gray-400 hover:text-white transition-all">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>

            <div class="text-center mb-5">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-amber-500/15 border border-amber-500/30 text-amber-400 text-xs font-bold mb-2">
                    <i data-lucide="clock" class="w-3.5 h-3.5"></i>
                    Selesaikan dalam <span id="payment-countdown">10:00</span>
                </div>
                <h3 class="font-display text-2xl font-bold text-white">Menunggu Pembayaran</h3>
                <p id="modal-payment-method" class="text-xs text-gray-400 mt-1">Metode: QRIS Instan</p>
            </div>

            <!-- Konten Dinamis QRIS / VA -->
            <div class="bg-dark-950/90 border border-white/10 rounded-2xl p-5 flex flex-col items-center justify-center mb-5">
                <div id="modal-qr-box" class="bg-white p-3 rounded-xl mb-3">
                    <!-- SVG Mock QR Code -->
                    <svg viewBox="0 0 120 120" class="w-36 h-36">
                        <rect width="120" height="120" fill="#ffffff"/>
                        <rect x="10" y="10" width="30" height="30" fill="#000"/>
                        <rect x="15" y="15" width="20" height="20" fill="#fff"/>
                        <rect x="20" y="20" width="10" height="10" fill="#000"/>
                        <rect x="80" y="10" width="30" height="30" fill="#000"/>
                        <rect x="85" y="15" width="20" height="20" fill="#fff"/>
                        <rect x="90" y="20" width="10" height="10" fill="#000"/>
                        <rect x="10" y="80" width="30" height="30" fill="#000"/>
                        <rect x="15" y="85" width="20" height="20" fill="#fff"/>
                        <rect x="20" y="90" width="10" height="10" fill="#000"/>
                        <rect x="48" y="15" width="8" height="8" fill="#000"/>
                        <rect x="60" y="25" width="10" height="10" fill="#000"/>
                        <rect x="45" y="45" width="30" height="30" fill="#000"/>
                        <rect x="52" y="52" width="16" height="16" fill="#fff"/>
                        <rect x="56" y="56" width="8" height="8" fill="#a855f7"/>
                        <rect x="82" y="50" width="12" height="12" fill="#000"/>
                        <rect x="15" y="52" width="15" height="10" fill="#000"/>
                        <rect x="50" y="85" width="12" height="20" fill="#000"/>
                        <rect x="75" y="82" width="25" height="10" fill="#000"/>
                        <rect x="88" y="98" width="16" height="12" fill="#000"/>
                    </svg>
                </div>

                <div id="modal-va-box" class="hidden w-full text-center space-y-2 mb-2">
                    <span class="text-xs text-gray-400">Nomor Virtual Account / Kode Bayar:</span>
                    <div class="flex items-center justify-between bg-dark-800 border border-white/10 rounded-xl px-4 py-3">
                        <span id="modal-va-number" class="font-mono text-lg font-bold text-neon-cyan tracking-wider">8808 1234 5678 90</span>
                        <button onclick="copyVaNumber()" class="text-xs font-semibold text-neon-purple hover:text-white transition-colors">Salin</button>
                    </div>
                </div>

                <div class="text-center">
                    <span class="text-xs text-gray-400">Total Tagihan</span>
                    <div id="modal-total-amount" class="font-display text-2xl font-bold text-neon-cyan">Rp 0</div>
                </div>
            </div>

            <div class="space-y-3">
                <button onclick="confirmPayment()" class="w-full py-3.5 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-500 text-white font-bold text-sm shadow-lg shadow-emerald-500/25 hover:opacity-95 transition-all flex items-center justify-center gap-2">
                    <i data-lucide="check-circle-2" class="w-4 h-4"></i>
                    Konfirmasi Pembayaran (Simulasi)
                </button>
                <button onclick="closePaymentModal()" class="w-full py-2.5 rounded-xl bg-white/5 hover:bg-white/10 text-gray-300 text-xs font-semibold transition-all">
                    Batalkan Transaksi
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== NOTIFIKASI TOAST GLOBAL ==================== -->
    <div id="global-toast" class="fixed top-20 right-4 z-50 hidden px-5 py-3.5 rounded-2xl glass-panel border border-emerald-500/40 shadow-2xl items-center gap-3 max-w-sm">
        <div id="toast-icon" class="w-8 h-8 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center shrink-0">
            <i data-lucide="check" class="w-4 h-4"></i>
        </div>
        <p id="toast-message" class="text-sm text-white font-medium"></p>
    </div>

    <!-- ==================== JAVASCRIPT LOGIC ==================== -->
    <script>
        // --- 1. DATA TIKET & STATE ---
        const ticketCategories = [
            {
                id: 'vip',
                name: 'VIP Front Row',
                price: 2750000,
                totalQuota: 50,
                remaining: 18,
                color: 'purple',
                badge: 'Paling Laris',
                perks: 'Akses Paling Depan • Exclusive Lanyard • Fast Track Entry'
            },
            {
                id: 'cat1',
                name: 'CAT 1 Standing',
                price: 1650000,
                totalQuota: 150,
                remaining: 64,
                color: 'cyan',
                badge: 'Favorit',
                perks: 'Area Festival Depan • Free Lightstick'
            },
            {
                id: 'cat2',
                name: 'CAT 2 Seated',
                price: 1200000,
                totalQuota: 200,
                remaining: 92,
                color: 'pink',
                badge: 'Nyaman',
                perks: 'Kursi Bernomor • Pandangan Luas Tribun'
            },
            {
                id: 'festival',
                name: 'Festival Pass',
                price: 750000,
                totalQuota: 300,
                remaining: 145,
                color: 'emerald',
                badge: 'Hemat',
                perks: 'Area Berdiri Reguler • Akses Food Court'
            }
        ];

        let cart = { vip: 0, cat1: 0, cat2: 0, festival: 0 };
        let myTickets = [];
        let publicLogs = [];
        let paymentTimerInterval = null;
        let pendingOrder = null;

        // Nama & Kota acak untuk simulasi Live Activity Feed
        const dummyNames = ['Budi', 'Siti', 'Raka', 'Dina', 'Fajar', 'Nadia', 'Rizky', 'Ayu', 'Dimas', 'Putri', 'Bagas', 'Laras'];
        const dummyCities = ['Jakarta', 'Bandung', 'Surabaya', 'Palembang', 'Medan', 'Yogyakarta', 'Makassar', 'Semarang', 'Bali'];

        // Format Rupiah
        const formatRp = (num) => 'Rp ' + num.toLocaleString('id-ID');

        // Load data dari localStorage saat halaman dibuka
        function loadSavedTickets() {
            try {
                const saved = localStorage.getItem('soundwave_my_tickets');
                if (saved) myTickets = JSON.parse(saved);
            } catch (e) {
                myTickets = [];
            }
            updateTicketBadge();
        }

        function saveTickets() {
            try {
                localStorage.setItem('soundwave_my_tickets', JSON.stringify(myTickets));
            } catch (e) {
                console.warn('Gagal menyimpan ke localStorage');
            }
            updateTicketBadge();
        }

        function updateTicketBadge() {
            const count = myTickets.length;
            const b1 = document.getElementById('my-ticket-badge');
            const b2 = document.getElementById('m-my-ticket-badge');
            if (count > 0) {
                b1.textContent = count;
                b2.textContent = count;
                b1.classList.remove('hidden');
                b2.classList.remove('hidden');
            } else {
                b1.classList.add('hidden');
                b2.classList.add('hidden');
            }
        }

        // --- 2. NAVIGASI TAB ---
        function switchTab(tabName) {
            const tabs = ['konser', 'tiket-saya', 'live-status'];
            tabs.forEach(t => {
                document.getElementById(`tab-${t}`).classList.add('hidden');
                const deskBtn = document.getElementById(`nav-${t}`);
                const mobBtn = document.getElementById(`mnav-${t}`);
                if (deskBtn) deskBtn.className = 'nav-btn px-4 py-2 rounded-lg text-sm font-medium transition-all text-gray-400 hover:text-white flex items-center gap-2';
                if (mobBtn) mobBtn.className = 'flex-1 py-2 text-xs font-semibold rounded-lg text-gray-400 flex items-center justify-center gap-1.5';
            });

            document.getElementById(`tab-${tabName}`).classList.remove('hidden');
            const activeDesk = document.getElementById(`nav-${tabName}`);
            const activeMob = document.getElementById(`mnav-${tabName}`);
            if (activeDesk) activeDesk.className = 'nav-btn px-4 py-2 rounded-lg text-sm font-medium transition-all bg-white/10 text-white shadow-sm flex items-center gap-2';
            if (activeMob) activeMob.className = 'flex-1 py-2 text-xs font-semibold rounded-lg bg-white/10 text-white flex items-center justify-center gap-1.5';

            if (tabName === 'tiket-saya') renderMyTickets();
            if (tabName === 'live-status') renderLiveStatus();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // --- 3. RENDER KATALOG TIKET & PETA VENUE ---
        function getStatusInfo(cat) {
            if (cat.remaining <= 0) return { text: 'Terjual Habis', color: 'text-rose-400', bar: 'bg-rose-500', hex: '#f43f5e' };
            const pct = (cat.remaining / cat.totalQuota) * 100;
            if (pct <= 25) return { text: 'Hampir Habis', color: 'text-amber-400', bar: 'bg-amber-500', hex: '#f59e0b' };
            return { text: 'Tersedia', color: 'text-emerald-400', bar: 'bg-emerald-500', hex: '#10b981' };
        }

        function renderCatalog() {
            const container = document.getElementById('ticket-catalog');
            container.innerHTML = ticketCategories.map(cat => {
                const status = getStatusInfo(cat);
                const pct = Math.max(0, Math.round((cat.remaining / cat.totalQuota) * 100));
                const qty = cart[cat.id];
                const accentBorder = qty > 0 ? `border-neon-${cat.color} shadow-lg shadow-neon-${cat.color}/20` : 'border-white/10 hover:border-white/25';

                return `
                <div id="card-${cat.id}" class="glass-panel rounded-2xl p-5 border ${accentBorder} transition-all duration-300">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                        <div class="space-y-1.5 flex-1">
                            <div class="flex flex-wrap items-center gap-2">
                                <h3 class="font-display text-lg font-bold text-white">${cat.name}</h3>
                                <span class="px-2 py-0.5 text-[10px] font-bold rounded-full bg-white/10 text-gray-200">${cat.badge}</span>
                                <span class="text-xs font-semibold ${status.color}">• ${status.text}</span>
                            </div>
                            <p class="text-xs text-gray-400">${cat.perks}</p>
                            <div class="font-display text-xl font-bold text-neon-${cat.color} pt-1">${formatRp(cat.price)}</div>
                        </div>

                        <!-- Kontrol + / - -->
                        <div class="flex items-center gap-3 self-end sm:self-center">
                            <button onclick="updateQty('${cat.id}', -1)" ${qty <= 0 ? 'disabled' : ''} class="w-9 h-9 rounded-xl bg-white/5 hover:bg-white/15 border border-white/10 flex items-center justify-center text-white disabled:opacity-30 disabled:cursor-not-allowed transition-all">
                                <i data-lucide="minus" class="w-4 h-4"></i>
                            </button>
                            <span class="w-7 text-center font-display font-bold text-lg text-white">${qty}</span>
                            <button onclick="updateQty('${cat.id}', 1)" ${cat.remaining <= qty || cat.remaining <= 0 ? 'disabled' : ''} class="w-9 h-9 rounded-xl bg-gradient-to-br from-neon-purple to-neon-pink hover:opacity-90 flex items-center justify-center text-white disabled:opacity-30 disabled:cursor-not-allowed transition-all shadow-md">
                                <i data-lucide="plus" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>

                    <!-- Progress Bar Kuota Realtime -->
                    <div class="mt-4 pt-3 border-t border-white/5">
                        <div class="flex justify-between text-xs mb-1.5">
                            <span class="text-gray-400">Sisa kuota realtime</span>
                            <span id="stock-text-${cat.id}" class="font-semibold text-gray-200">${cat.remaining} / ${cat.totalQuota} tiket (${pct}%)</span>
                        </div>
                        <div class="w-full h-2 bg-dark-950 rounded-full overflow-hidden">
                            <div class="h-full ${status.bar} rounded-full transition-all duration-500" style="width: ${pct}%"></div>
                        </div>
                    </div>
                </div>`;
            }).join('');

            updateMapStatus();
            lucide.createIcons();
        }

        function updateMapStatus() {
            const vip = ticketCategories.find(c => c.id === 'vip');
            const cat1 = ticketCategories.find(c => c.id === 'cat1');
            const cat2 = ticketCategories.find(c => c.id === 'cat2');
            const fest = ticketCategories.find(c => c.id === 'festival');

            const setMapText = (id, cat) => {
                const el = document.getElementById(id);
                if (!el) return;
                const st = getStatusInfo(cat);
                el.textContent = cat.remaining > 0 ? `${st.text} (${cat.remaining} sisa)` : 'Terjual Habis';
            };

            setMapText('map-status-vip', vip);
            setMapText('map-status-cat1', cat1);
            setMapText('map-status-cat2-a', cat2);
            setMapText('map-status-cat2-b', cat2);
            setMapText('map-status-festival', fest);
        }

        function selectZone(zoneId) {
            // Highlight SVG zone
            document.querySelectorAll('.venue-zone').forEach(z => z.classList.remove('selected'));
            const activeZone = document.getElementById(`zone-${zoneId}`);
            if (activeZone) activeZone.classList.add('selected');

            // Scroll ke kartu tiket dan tambahkan efek sorot
            const card = document.getElementById(`card-${zoneId}`);
            if (card) {
                card.scrollIntoView({ behavior: 'smooth', block: 'center' });
                card.classList.add('ring-2', 'ring-white');
                setTimeout(() => card.classList.remove('ring-2', 'ring-white'), 1200);
            }
            const cat = ticketCategories.find(c => c.id === zoneId);
            if (cat) showToast(`Zona ${cat.name} dipilih • Sisa ${cat.remaining} tiket`, 'info');
        }

        // --- 4. KERANJANG & CHECKOUT ---
        function updateQty(id, delta) {
            const cat = ticketCategories.find(c => c.id === id);
            if (!cat) return;
            const next = cart[id] + delta;
            if (next < 0) return;
            if (next > cat.remaining) {
                showToast('Jumlah melebihi sisa kuota tiket saat ini!', 'error');
                return;
            }
            if (next > 6) {
                showToast('Maksimal 6 tiket per kategori dalam satu transaksi.', 'error');
                return;
            }
            cart[id] = next;
            renderCatalog();
            renderCartSummary();
        }

        function renderCartSummary() {
            const listEl = document.getElementById('cart-summary-list');
            let subtotal = 0;
            let totalQty = 0;
            let html = '';

            ticketCategories.forEach(cat => {
                const qty = cart[cat.id];
                if (qty > 0) {
                    const lineTotal = qty * cat.price;
                    subtotal += lineTotal;
                    totalQty += qty;
                    html += `
                    <div class="flex items-center justify-between bg-dark-950/60 p-3 rounded-xl border border-white/5">
                        <div>
                            <div class="font-semibold text-white text-sm">${cat.name}</div>
                            <div class="text-xs text-gray-400">${qty} x ${formatRp(cat.price)}</div>
                        </div>
                        <div class="font-semibold text-neon-cyan text-sm">${formatRp(lineTotal)}</div>
                    </div>`;
                }
            });

            if (totalQty === 0) {
                html = `<div class="text-center py-6 text-gray-500 border border-dashed border-white/10 rounded-xl">Belum ada tiket dipilih.<br>Silakan klik tombol <strong class="text-white">+</strong> pada kategori.</div>`;
            }

            const adminFee = Math.round(subtotal * 0.05);
            const grandTotal = subtotal + adminFee;

            listEl.innerHTML = html;
            document.getElementById('cart-item-count').textContent = `${totalQty} Tiket`;
            document.getElementById('summary-subtotal').textContent = formatRp(subtotal);
            document.getElementById('summary-admin').textContent = formatRp(adminFee);
            document.getElementById('summary-total').textContent = formatRp(grandTotal);
            document.getElementById('btn-pay').disabled = totalQty === 0;
        }

        function handleCheckout(e) {
            e.preventDefault();
            const totalQty = Object.values(cart).reduce((a, b) => a + b, 0);
            if (totalQty === 0) {
                showToast('Pilih minimal 1 tiket terlebih dahulu!', 'error');
                return;
            }

            const name = document.getElementById('buyer-name').value.trim();
            const email = document.getElementById('buyer-email').value.trim();
            const phone = document.getElementById('buyer-phone').value.trim();
            const method = document.querySelector('input[name="payment-method"]:checked').value;

            let subtotal = 0;
            const items = [];
            ticketCategories.forEach(cat => {
                if (cart[cat.id] > 0) {
                    items.push({ id: cat.id, name: cat.name, qty: cart[cat.id], price: cat.price });
                    subtotal += cart[cat.id] * cat.price;
                }
            });
            const adminFee = Math.round(subtotal * 0.05);
            const total = subtotal + adminFee;

            pendingOrder = {
                txId: 'SW-' + Date.now().toString().slice(-6) + Math.floor(Math.random() * 90 + 10),
                buyerName: name,
                buyerEmail: email,
                buyerPhone: phone,
                method,
                items,
                total,
                date: new Date().toLocaleString('id-ID', { dateStyle: 'medium', timeStyle: 'short' })
            };

            openPaymentModal();
        }

        function openPaymentModal() {
            const modal = document.getElementById('payment-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');

            const methodLabel = pendingOrder.method === 'QRIS' ? 'QRIS Instan (Scan QR)' :
                                pendingOrder.method === 'VA' ? 'Virtual Account (BCA/Mandiri/BNI)' : 'E-Wallet (GoPay/OVO/Dana)';
            document.getElementById('modal-payment-method').textContent = `Metode: ${methodLabel}`;
            document.getElementById('modal-total-amount').textContent = formatRp(pendingOrder.total);

            if (pendingOrder.method === 'QRIS') {
                document.getElementById('modal-qr-box').classList.remove('hidden');
                document.getElementById('modal-va-box').classList.add('hidden');
            } else {
                document.getElementById('modal-qr-box').classList.add('hidden');
                document.getElementById('modal-va-box').classList.remove('hidden');
                document.getElementById('modal-va-number').textContent = `8808 ${Math.floor(1000+Math.random()*9000)} ${Math.floor(1000+Math.random()*9000)} ${Math.floor(10+Math.random()*90)}`;
            }

            // Countdown 10 menit
            let timeLeft = 600;
            clearInterval(paymentTimerInterval);
            paymentTimerInterval = setInterval(() => {
                timeLeft--;
                const m = String(Math.floor(timeLeft / 60)).padStart(2, '0');
                const s = String(timeLeft % 60).padStart(2, '0');
                document.getElementById('payment-countdown').textContent = `${m}:${s}`;
                if (timeLeft <= 0) {
                    closePaymentModal();
                    showToast('Waktu pembayaran habis. Transaksi dibatalkan.', 'error');
                }
            }, 1000);
            lucide.createIcons();
        }

        function closePaymentModal() {
            const modal = document.getElementById('payment-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            clearInterval(paymentTimerInterval);
        }

        function copyVaNumber() {
            const va = document.getElementById('modal-va-number').textContent;
            const temp = document.createElement('textarea');
            temp.value = va;
            document.body.appendChild(temp);
            temp.select();
            document.execCommand('copy');
            document.body.removeChild(temp);
            showToast('Nomor Virtual Account berhasil disalin!', 'success');
        }

        function confirmPayment() {
            if (!pendingOrder) return;

            // Kurangi stok tiket secara realtime
            pendingOrder.items.forEach(item => {
                const cat = ticketCategories.find(c => c.id === item.id);
                if (cat) {
                    cat.remaining = Math.max(0, cat.remaining - item.qty);
                }
            });

            // Simpan ke Tiket Saya & localStorage
            myTickets.unshift(pendingOrder);
            saveTickets();

            // Tambahkan ke log publik
            const summaryItem = pendingOrder.items.map(i => `${i.qty} ${i.name}`).join(', ');
            pushActivityToast(`${pendingOrder.buyerName} baru saja membeli ${summaryItem}`, 'Anda');

            // Reset keranjang & form
            cart = { vip: 0, cat1: 0, cat2: 0, festival: 0 };
            document.getElementById('checkout-form').reset();
            closePaymentModal();
            renderCatalog();
            renderCartSummary();
            showToast(`Pembayaran sukses! E-Ticket #${pendingOrder.txId} masuk ke Tiket Saya.`, 'success');

            // Pindah ke tab Tiket Saya agar langsung terlihat
            setTimeout(() => switchTab('tiket-saya'), 800);
            pendingOrder = null;
        }

        // --- 5. RENDER TIKET SAYA ---
        function renderMyTickets() {
            const container = document.getElementById('my-tickets-container');
            if (myTickets.length === 0) {
                container.innerHTML = `
                <div class="col-span-full glass-panel rounded-3xl p-12 text-center border border-dashed border-white/15">
                    <i data-lucide="ticket-x" class="w-12 h-12 mx-auto text-gray-500 mb-3"></i>
                    <h3 class="font-display text-xl font-bold text-white">Belum Ada Tiket</h3>
                    <p class="text-sm text-gray-400 mt-1 mb-5">Anda belum memiliki e-ticket untuk Neon Pulse Festival 2026.</p>
                    <button onclick="switchTab('konser')" class="px-6 py-2.5 rounded-xl bg-gradient-to-r from-neon-purple to-neon-pink text-white text-sm font-semibold">Pesan Tiket Sekarang</button>
                </div>`;
                lucide.createIcons();
                return;
            }

            container.innerHTML = myTickets.map(tx => `
                <div class="glass-panel rounded-3xl overflow-hidden border border-white/15 flex flex-col sm:flex-row">
                    <!-- Kiri: Info Tiket -->
                    <div class="p-6 flex-1 flex flex-col justify-between space-y-4">
                        <div>
                            <div class="flex items-center justify-between gap-2 mb-2">
                                <span class="px-2.5 py-0.5 rounded-full bg-emerald-500/20 text-emerald-400 text-[10px] font-bold uppercase tracking-wider">LUNAS • E-TICKET</span>
                                <span class="font-mono text-xs text-gray-400">#${tx.txId}</span>
                            </div>
                            <h3 class="font-display text-xl font-bold text-white">Neon Pulse Festival 2026</h3>
                            <p class="text-xs text-neon-cyan mt-0.5">GBK Stadium Jakarta • 30 Jan 2027</p>
                        </div>

                        <div class="space-y-1.5 text-xs bg-dark-950/60 p-3 rounded-xl border border-white/5">
                            ${tx.items.map(i => `<div class="flex justify-between"><span class="text-gray-300 font-medium">${i.qty}x ${i.name}</span><span class="text-gray-400">${formatRp(i.price * i.qty)}</span></div>`).join('')}
                            <div class="border-t border-white/10 pt-1.5 flex justify-between font-bold text-white">
                                <span>Total Dibayar (${tx.method})</span>
                                <span class="text-neon-pink">${formatRp(tx.total)}</span>
                            </div>
                        </div>

                        <div class="text-[11px] text-gray-400 flex items-center justify-between">
                            <span>Pemesan: <strong class="text-gray-200">${tx.buyerName}</strong></span>
                            <span>${tx.date}</span>
                        </div>
                    </div>

                    <!-- Kanan: Barcode / QR E-Ticket -->
                    <div class="bg-dark-900/90 sm:w-44 p-5 border-t sm:border-t-0 sm:border-l border-dashed border-white/20 flex flex-col items-center justify-center text-center">
                        <div class="bg-white p-2 rounded-xl mb-2">
                            <svg viewBox="0 0 80 80" class="w-24 h-24">
                                <rect width="80" height="80" fill="#fff"/>
                                <rect x="6" y="6" width="20" height="20" fill="#000"/>
                                <rect x="10" y="10" width="12" height="12" fill="#fff"/>
                                <rect x="13" y="13" width="6" height="6" fill="#000"/>
                                <rect x="54" y="6" width="20" height="20" fill="#000"/>
                                <rect x="58" y="10" width="12" height="12" fill="#fff"/>
                                <rect x="61" y="13" width="6" height="6" fill="#000"/>
                                <rect x="6" y="54" width="20" height="20" fill="#000"/>
                                <rect x="10" y="58" width="12" height="12" fill="#fff"/>
                                <rect x="13" y="61" width="6" height="6" fill="#000"/>
                                <rect x="32" y="12" width="16" height="16" fill="#a855f7"/>
                                <rect x="32" y="34" width="22" height="10" fill="#000"/>
                                <rect x="38" y="52" width="12" height="18" fill="#000"/>
                                <rect x="58" y="48" width="14" height="14" fill="#06b6d4"/>
                            </svg>
                        </div>
                        <span class="font-mono text-[10px] font-bold tracking-widest text-gray-300">${tx.txId}</span>
                        <span class="text-[10px] text-gray-500 mt-1">Scan di Gate Utama</span>
                    </div>
                </div>
            `).join('');
            lucide.createIcons();
        }

        // --- 6. LIVE STATUS & SIMULASI TRAFFIC REALTIME ---
        function renderLiveStatus() {
            const rem = ticketCategories.reduce((a, c) => a + c.remaining, 0);
            const tot = ticketCategories.reduce((a, c) => a + c.totalQuota, 0);
            document.getElementById('stat-remaining').textContent = rem.toLocaleString('id-ID');
            document.getElementById('stat-sold').textContent = (tot - rem).toLocaleString('id-ID');

            const logEl = document.getElementById('live-status-log');
            logEl.innerHTML = publicLogs.length === 0
                ? '<p class="text-sm text-gray-500">Menunggu transaksi masuk...</p>'
                : publicLogs.map(log => `
                    <div class="flex items-center justify-between p-3 rounded-xl bg-dark-950/60 border border-white/5 text-sm">
                        <div class="flex items-center gap-3">
                            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
                            <span class="text-gray-200">${log.text}</span>
                        </div>
                        <span class="text-xs text-gray-500 shrink-0">${log.time}</span>
                    </div>
                `).join('');
        }

        function pushActivityToast(text, tag = 'LIVE') {
            const now = new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
            publicLogs.unshift({ text, time: now });
            if (publicLogs.length > 25) publicLogs.pop();

            // Jika sedang di tab live-status, refresh log
            if (!document.getElementById('tab-live-status').classList.contains('hidden')) {
                renderLiveStatus();
            }

            const container = document.getElementById('live-activity-toast-container');
            const toast = document.createElement('div');
            toast.className = 'glass-panel border border-white/15 rounded-2xl p-3.5 shadow-xl flex items-start gap-3 animate-slide-in pointer-events-auto';
            toast.innerHTML = `
                <div class="w-8 h-8 rounded-full bg-gradient-to-br from-neon-purple to-neon-cyan flex items-center justify-center shrink-0 text-white font-bold text-xs">
                    <i data-lucide="shopping-bag" class="w-4 h-4"></i>
                </div>
                <div class="text-xs leading-relaxed">
                    <p class="text-gray-100 font-medium">${text}</p>
                    <span class="text-[10px] text-emerald-400 font-semibold">${tag} • Baru saja</span>
                </div>
            `;
            container.appendChild(toast);
            lucide.createIcons();

            setTimeout(() => {
                toast.classList.add('animate-fade-out');
                setTimeout(() => toast.remove(), 400);
            }, 4500);
        }

        // Simulasi Pembeli Lain Secara Realtime (setiap 7-11 detik)
        function startRealtimeSimulation() {
            setInterval(() => {
                const available = ticketCategories.filter(c => c.remaining > 2);
                if (available.length === 0) return;

                const cat = available[Math.floor(Math.random() * available.length)];
                const qty = Math.min(cat.remaining - 1, Math.floor(Math.random() * 2) + 1);
                const name = dummyNames[Math.floor(Math.random() * dummyNames.length)];
                const city = dummyCities[Math.floor(Math.random() * dummyCities.length)];

                cat.remaining -= qty;
                if (cart[cat.id] > cat.remaining) {
                    cart[cat.id] = cat.remaining;
                    renderCartSummary();
                }

                renderCatalog();
                const stockEl = document.getElementById(`stock-text-${cat.id}`);
                if (stockEl) stockEl.classList.add('stock-flash');

                pushActivityToast(`<strong class="text-white">${name}</strong> dari ${city} baru saja membeli ${qty} tiket <span class="text-neon-cyan">${cat.name}</span>`);
            }, 8500);

            // Update jumlah penonton online & ping
            setInterval(() => {
                const viewers = 1240 + Math.floor(Math.random() * 90);
                document.getElementById('live-viewers').textContent = `${viewers.toLocaleString('id-ID')} online`;
                const vStat = document.getElementById('stat-viewers');
                if (vStat) vStat.textContent = viewers.toLocaleString('id-ID');
                const pStat = document.getElementById('stat-ping');
                if (pStat) pStat.textContent = 14 + Math.floor(Math.random() * 14);
            }, 3500);
        }

        // --- 7. HERO COUNTDOWN ---
        function startHeroCountdown() {
            const target = new Date('2027-01-30T18:00:00+07:00').getTime();
            const update = () => {
                const now = Date.now();
                const diff = Math.max(0, target - now);
                const d = Math.floor(diff / (1000 * 60 * 60 * 24));
                const h = Math.floor((diff / (1000 * 60 * 60)) % 24);
                const m = Math.floor((diff / 1000 / 60) % 60);
                const s = Math.floor((diff / 1000) % 60);
                document.getElementById('cd-days').textContent = String(d).padStart(2, '0');
                document.getElementById('cd-hours').textContent = String(h).padStart(2, '0');
                document.getElementById('cd-mins').textContent = String(m).padStart(2, '0');
                document.getElementById('cd-secs').textContent = String(s).padStart(2, '0');
            };
            update();
            setInterval(update, 1000);
        }

        // Toast Notifikasi Global
        function showToast(msg, type = 'success') {
            const toast = document.getElementById('global-toast');
            const msgEl = document.getElementById('toast-message');
            const iconBox = document.getElementById('toast-icon');
            msgEl.textContent = msg;

            if (type === 'error') {
                toast.className = 'fixed top-20 right-4 z-50 flex px-5 py-3.5 rounded-2xl glass-panel border border-rose-500/40 shadow-2xl items-center gap-3 max-w-sm';
                iconBox.className = 'w-8 h-8 rounded-full bg-rose-500/20 text-rose-400 flex items-center justify-center shrink-0';
                iconBox.innerHTML = '<i data-lucide="alert-circle" class="w-4 h-4"></i>';
            } else if (type === 'info') {
                toast.className = 'fixed top-20 right-4 z-50 flex px-5 py-3.5 rounded-2xl glass-panel border border-neon-cyan/40 shadow-2xl items-center gap-3 max-w-sm';
                iconBox.className = 'w-8 h-8 rounded-full bg-neon-cyan/20 text-neon-cyan flex items-center justify-center shrink-0';
                iconBox.innerHTML = '<i data-lucide="info" class="w-4 h-4"></i>';
            } else {
                toast.className = 'fixed top-20 right-4 z-50 flex px-5 py-3.5 rounded-2xl glass-panel border border-emerald-500/40 shadow-2xl items-center gap-3 max-w-sm';
                iconBox.className = 'w-8 h-8 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center shrink-0';
                iconBox.innerHTML = '<i data-lucide="check" class="w-4 h-4"></i>';
            }
            lucide.createIcons();
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => {
                toast.classList.add('hidden');
                toast.classList.remove('flex');
            }, 3500);
        }

        // Inisialisasi saat halaman siap
        window.addEventListener('DOMContentLoaded', () => {
            loadSavedTickets();
            renderCatalog();
            renderCartSummary();
            startHeroCountdown();
            startRealtimeSimulation();
            lucide.createIcons();
        });
    </script>
</body>
</html>
