# bhandaridipesh5.github.io<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dipesh Bhandary | Science Maths in Nepali</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter, Playfair Display, and Noto Serif Devanagari -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Noto+Serif+Devanagari:wght@400;600;700&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,400;1,600&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['"Playfair Display"', '"Noto Serif Devanagari"', 'serif'],
                        nepali: ['"Noto Serif Devanagari"', '"Playfair Display"', 'serif'],
                    },
                    colors: {
                        navy: {
                            800: '#1e293b',
                            900: '#0f172a',
                            950: '#020617',
                        },
                        indigoaccent: {
                            50: '#eef2ff',
                            100: '#e0e7ff',
                            600: '#4f46e5',
                            700: '#4338ca',
                        },
                        amberbrand: {
                            50: '#fffbeb',
                            100: '#fef3c7',
                            500: '#f59e0b',
                            600: '#d97706',
                            700: '#b45309',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #f8fafc;
            color: #1e293b;
        }
        .bg-grid-pattern {
            background-image: radial-gradient(#cbd5e1 1px, transparent 1px);
            background-size: 24px 24px;
        }
        .modal-enter {
            animation: modalFadeIn 0.25s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
        @keyframes modalFadeIn {
            from { opacity: 0; transform: scale(0.96) translateY(8px); }
            to { opacity: 1; transform: scale(1) translateY(0); }
        }
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        /* Subtle astrophile starfield texture for deep-indigo hero & footer */
        .bg-starfield {
            background-color: #0b1120;
            background-image:
                radial-gradient(1.5px 1.5px at 20% 30%, rgba(255, 255, 255, 0.75), transparent),
                radial-gradient(1px 1px at 45% 70%, rgba(255, 255, 255, 0.55), transparent),
                radial-gradient(1.5px 1.5px at 70% 25%, rgba(251, 191, 36, 0.65), transparent),
                radial-gradient(1px 1px at 85% 60%, rgba(165, 180, 252, 0.65), transparent),
                radial-gradient(1px 1px at 10% 80%, rgba(255, 255, 255, 0.45), transparent),
                radial-gradient(1.5px 1.5px at 60% 85%, rgba(255, 255, 255, 0.5), transparent),
                radial-gradient(1px 1px at 32% 15%, rgba(165, 180, 252, 0.55), transparent),
                radial-gradient(1px 1px at 92% 18%, rgba(255, 255, 255, 0.6), transparent);
            background-size: 260px 260px;
        }
    </style>
</head>
<body class="antialiased selection:bg-amber-100 selection:text-navy-900 flex flex-col min-h-screen">

    <!-- 1. STICKY GLASSMORPHISM NAVBAR -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-200/80 transition-all">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16 sm:h-20">
                <!-- Brand Logo -->
                <a href="#home" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-xl bg-navy-900 text-amberbrand-500 flex items-center justify-center shadow-sm group-hover:bg-indigoaccent-600 group-hover:text-white transition-colors">
                        <i data-lucide="atom" class="w-5 h-5"></i>
                    </div>
                    <div class="flex flex-col">
                        <span class="font-bold text-navy-900 text-base sm:text-lg leading-tight tracking-tight">Dipesh Bhandary</span>
                        <span class="text-[11px] sm:text-xs font-medium text-amberbrand-600 tracking-wide">Science Maths in Nepali</span>
                    </div>
                </a>

                <!-- Desktop Navigation Links -->
                <nav class="hidden lg:flex items-center gap-1">
                    <a href="#home" class="px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-navy-900 hover:bg-slate-100 transition-colors">Home</a>
                    <a href="#videos" class="px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-navy-900 hover:bg-slate-100 transition-colors">YouTube</a>
                    <a href="#notes" class="px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-navy-900 hover:bg-slate-100 transition-colors">Notes</a>
                    <a href="#literature" class="px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-navy-900 hover:bg-slate-100 transition-colors">Literature</a>
                    <a href="#books" class="px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-navy-900 hover:bg-slate-100 transition-colors">Books</a>
                    <a href="#student-corner" class="px-3 py-2 rounded-lg text-sm font-medium text-slate-700 hover:text-navy-900 hover:bg-slate-100 transition-colors">Student Corner</a>
                    <a href="#about" class="ml-2 px-4 py-2 rounded-xl text-sm font-semibold bg-navy-900 text-white hover:bg-indigoaccent-600 shadow-sm transition-colors">Connect</a>
                    <button id="open-editor-btn" type="button" class="ml-2 inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-sm font-semibold bg-amberbrand-500 text-navy-950 hover:bg-amberbrand-400 shadow-sm transition-colors">
                        <i data-lucide="sliders-horizontal" class="w-4 h-4"></i> Edit Site
                    </button>
                </nav>

                <!-- Mobile Hamburger Button -->
                <div class="flex items-center gap-2 lg:hidden">
                    <button id="open-editor-btn-mobile" type="button" aria-label="Edit Site" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl text-xs font-semibold bg-amberbrand-500 text-navy-950 hover:bg-amberbrand-400 transition-colors">
                        <i data-lucide="sliders-horizontal" class="w-4 h-4"></i> Edit
                    </button>
                    <button id="mobile-menu-btn" aria-label="Toggle Menu" class="p-2 rounded-xl text-slate-600 hover:bg-slate-100 hover:text-navy-900 transition-colors">
                        <i data-lucide="menu" class="w-6 h-6"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Menu Dropdown -->
        <div id="mobile-menu" class="hidden lg:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-4 space-y-1 shadow-lg">
            <a href="#home" class="mobile-link block px-4 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-slate-100">Home</a>
            <a href="#videos" class="mobile-link block px-4 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-slate-100">YouTube Lessons</a>
            <a href="#notes" class="mobile-link block px-4 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-slate-100">Student Notes</a>
            <a href="#literature" class="mobile-link block px-4 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-slate-100">Literature (साहित्य)</a>
            <a href="#books" class="mobile-link block px-4 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-slate-100">Book Summaries</a>
            <a href="#student-corner" class="mobile-link block px-4 py-2.5 rounded-xl text-sm font-medium text-slate-700 hover:bg-slate-100">Student Corner</a>
            <a href="#about" class="mobile-link block px-4 py-2.5 rounded-xl text-sm font-semibold text-indigoaccent-700 bg-indigoaccent-50">About &amp; Connect</a>
            <button id="mobile-editor-link" type="button" class="w-full text-left px-4 py-2.5 rounded-xl text-sm font-semibold text-amberbrand-700 bg-amberbrand-50">Edit Site / Customize</button>
        </div>
    </header>

    <main class="flex-grow">

        <!-- 2. HERO SECTION (Subtle Cosmic / Starfield Accent) -->
        <section id="home" class="relative overflow-hidden bg-starfield text-white border-b border-indigo-950/60">
            <div class="absolute inset-0 bg-gradient-to-br from-navy-950/70 via-indigo-950/50 to-navy-900/80 pointer-events-none"></div>
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 sm:py-24 relative z-10">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                    
                    <!-- Hero Left Content -->
                    <div class="lg:col-span-7 text-center lg:text-left">
                        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/10 backdrop-blur-sm border border-indigo-300/25 text-amberbrand-400 text-xs sm:text-sm font-semibold mb-6">
                            <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
                            B.Sc. in Physics &bull; Astrophile &bull; Literature Enthusiast
                        </div>

                        <h1 id="hero-name" class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-white tracking-tight leading-[1.15] mb-5">
                            Dipesh Bhandary
                        </h1>

                        <p id="hero-bio" class="text-base sm:text-lg text-slate-200 max-w-2xl mx-auto lg:mx-0 leading-relaxed mb-8">
                            Secondary Level Science Teacher at <strong class="text-white">Gyan Jyoti Pathshala</strong>, Tulsipur-01, Bhamake, Dang (Since 2023). Creator of <strong class="text-amberbrand-400">Science Maths in Nepali</strong>&mdash;blending physics, the cosmos, and Nepali literature.
                        </p>

                        <!-- Primary CTA Buttons -->
                        <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 mb-10">
                            <a id="hero-youtube-link" href="https://youtube.com/@sciencemathsinnepali-7" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-xl bg-red-600 text-white font-semibold shadow-lg hover:bg-red-700 transition-all hover:-translate-y-0.5">
                                <i data-lucide="youtube" class="w-5 h-5"></i>
                                Watch on YouTube
                            </a>
                            <a href="#notes" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-xl bg-white/10 hover:bg-white/20 text-white border border-white/20 font-semibold backdrop-blur-sm transition-all hover:-translate-y-0.5">
                                <i data-lucide="book-open" class="w-5 h-5"></i>
                                Explore Study Notes
                            </a>
                        </div>

                        <!-- Quick Stats Strip -->
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 pt-6 border-t border-white/15">
                            <div class="text-center lg:text-left">
                                <div class="text-xl sm:text-2xl font-extrabold text-white">B.Sc.</div>
                                <div class="text-xs font-medium text-slate-300">In Physics</div>
                            </div>
                            <div class="text-center lg:text-left">
                                <div class="text-xl sm:text-2xl font-extrabold text-amberbrand-400">2023</div>
                                <div class="text-xs font-medium text-slate-300">Teaching Since</div>
                            </div>
                            <div class="text-center lg:text-left">
                                <div class="text-xl sm:text-2xl font-extrabold text-indigo-300">Cosmos</div>
                                <div class="text-xs font-medium text-slate-300">Astrophile</div>
                            </div>
                            <div class="text-center lg:text-left">
                                <div class="text-xl sm:text-2xl font-extrabold text-red-400">साहित्य</div>
                                <div class="text-xs font-medium text-slate-300">Literature &amp; Books</div>
                            </div>
                        </div>
                    </div>

                    <!-- Hero Right: Dedicated Framed Profile Photo Slot with Starlight Glow -->
                    <div class="lg:col-span-5 flex justify-center">
                        <div class="relative w-full max-w-sm">
                            <!-- Cosmic / Starlight border glow -->
                            <div class="absolute -inset-2 bg-gradient-to-tr from-indigo-500/50 via-amberbrand-500/40 to-sky-400/50 rounded-[2rem] blur-2xl opacity-75"></div>
                            
                            <div class="relative bg-slate-900/90 rounded-3xl p-4 border border-indigo-300/30 shadow-2xl">
                                <!-- 
                                    ======================================================
                                    YOUR PROFILE PHOTO SLOT:
                                    Replace the `src` URL below with your own photo URL 
                                    (e.g., "./images/dipesh.jpg" or a hosted image link).
                                    ======================================================
                                -->
                                <div class="aspect-[4/5] rounded-2xl overflow-hidden bg-slate-800 relative group">
                                    <img 
                                        id="hero-profile-img"
                                        src="https://placehold.co/600x750/0f172a/f59e0b?text=Your+Photo+Here+(Dipesh)" 
                                        alt="Dipesh Bhandary - Science & Maths Teacher"
                                        onerror="this.src='https://placehold.co/600x750/0f172a/ffffff?text=Dipesh+Bhandary'"
                                        class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105"
                                    >
                                    <div class="absolute bottom-3 left-3 right-3 bg-navy-950/85 backdrop-blur-sm text-white px-4 py-3 rounded-xl flex items-center justify-between border border-white/10">
                                        <div>
                                            <p id="hero-school-label" class="text-[11px] uppercase tracking-wider text-amberbrand-400 font-semibold">Gyan Jyoti Pathshala</p>
                                            <p id="hero-card-name" class="text-sm font-bold">Dipesh Bhandary</p>
                                        </div>
                                        <span class="p-2 rounded-lg bg-indigoaccent-600">
                                            <i data-lucide="telescope" class="w-4 h-4"></i>
                                        </span>
                                    </div>
                                </div>
                                <p id="hero-quote" class="text-center font-serif italic text-slate-300 text-sm mt-3 px-2">
                                    "From classroom optics to the mysteries of the night sky."
                                </p>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- 2B. ABOUT ME & CREDENTIALS STRIP -->
        <section id="bio" class="bg-white border-b border-slate-200/80 py-14 sm:py-16">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="max-w-3xl mx-auto text-center mb-10">
                    <span class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-indigoaccent-700 bg-indigoaccent-50 px-3 py-1 rounded-full mb-3">
                        <i data-lucide="user" class="w-3.5 h-3.5"></i> About Me
                    </span>
                    <h2 class="text-2xl sm:text-3xl font-bold text-navy-900 tracking-tight mb-4">Science, Stars &amp; Storytelling</h2>
                    <p class="text-slate-600 text-sm sm:text-base leading-relaxed">
                        I love explaining how the universe works&mdash;from everyday classroom optics and motion to the quiet mysteries of the night sky. Alongside teaching Science at <strong class="text-navy-900">Gyan Jyoti Pathshala</strong>, I express human thoughts and reflections through Nepali literature (<span class="font-nepali">साहित्य</span>) and share lessons from inspiring books.
                    </p>
                </div>

                <!-- 4-Item Credential Strip -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                    <div class="bg-slate-50 rounded-2xl p-5 border border-slate-200/80 flex items-start gap-4">
                        <div class="w-11 h-11 rounded-xl bg-indigoaccent-100 text-indigoaccent-700 flex items-center justify-center shrink-0">
                            <i data-lucide="graduation-cap" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Education</p>
                            <p class="text-sm sm:text-base font-bold text-navy-900 mt-0.5">B.Sc. in Physics</p>
                        </div>
                    </div>

                    <div class="bg-slate-50 rounded-2xl p-5 border border-slate-200/80 flex items-start gap-4">
                        <div class="w-11 h-11 rounded-xl bg-amberbrand-100 text-amberbrand-700 flex items-center justify-center shrink-0">
                            <i data-lucide="briefcase" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Current Role</p>
                            <p class="text-sm sm:text-base font-bold text-navy-900 mt-0.5">Secondary Level Science Teacher (Since 2023)</p>
                        </div>
                    </div>

                    <div class="bg-slate-50 rounded-2xl p-5 border border-slate-200/80 flex items-start gap-4">
                        <div class="w-11 h-11 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0">
                            <i data-lucide="school" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">School</p>
                            <p class="text-sm sm:text-base font-bold text-navy-900 mt-0.5">Gyan Jyoti Pathshala, Tulsipur-01, Bhamake, Dang</p>
                        </div>
                    </div>

                    <div class="bg-slate-50 rounded-2xl p-5 border border-slate-200/80 flex items-start gap-4">
                        <div class="w-11 h-11 rounded-xl bg-purple-100 text-purple-700 flex items-center justify-center shrink-0">
                            <i data-lucide="sparkles" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <p class="text-xs font-semibold uppercase tracking-wider text-slate-500">Passions</p>
                            <p class="text-sm sm:text-base font-bold text-navy-900 mt-0.5">Physics, Astronomy (Astrophile) &amp; Literature (साहित्य)</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 3. YOUTUBE CHANNEL SECTION -->
        <section id="videos" class="py-16 sm:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <!-- Channel Banner Card -->
            <div class="bg-gradient-to-r from-navy-900 via-navy-800 to-indigoaccent-700 rounded-3xl p-6 sm:p-10 text-white shadow-xl mb-12 flex flex-col md:flex-row items-start md:items-center justify-between gap-6">
                <div class="max-w-2xl">
                    <span class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-amberbrand-500 bg-white/10 px-3 py-1 rounded-full mb-3">
                        <i data-lucide="youtube" class="w-3.5 h-3.5"></i> Official Channel
                    </span>
                    <h2 class="text-2xl sm:text-4xl font-bold tracking-tight mb-2">Science Maths in Nepali</h2>
                    <p class="text-slate-200 text-sm sm:text-base leading-relaxed">
                        Easy-to-understand video lessons on Class 9 &amp; 10 Science, Mathematics, and insightful Nepali book summaries. Join our growing community of learners!
                    </p>
                </div>
                <a href="https://youtube.com/@sciencemathsinnepali-7" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-red-600 hover:bg-red-700 text-white font-semibold text-sm shadow-lg transition-all hover:scale-105 shrink-0">
                    <i data-lucide="youtube" class="w-5 h-5"></i>
                    Subscribe on YouTube
                </a>
            </div>

            <!-- Video Lessons Grid -->
            <div id="video-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Populated dynamically via videosData -->
            </div>
        </section>

        <!-- 4. STUDENT STUDY NOTES & RESOURCES -->
        <section id="notes" class="py-16 sm:py-24 bg-white border-y border-slate-200/80">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-2xl mx-auto mb-12">
                    <span class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-indigoaccent-700 bg-indigoaccent-50 px-3 py-1 rounded-full mb-3">
                        <i data-lucide="book-marked" class="w-3.5 h-3.5"></i> Study Hub
                    </span>
                    <h2 class="text-3xl sm:text-4xl font-bold text-navy-900 tracking-tight">Student Notes &amp; Resources</h2>
                    <p class="text-slate-600 mt-3">Searchable chapter notes, key formulas, and exam papers organized for quick revision.</p>
                </div>

                <!-- Controls: Filter Pills & Search -->
                <div class="flex flex-col md:flex-row items-stretch md:items-center justify-between gap-4 mb-8 bg-slate-50 p-3 rounded-2xl border border-slate-200/80">
                    <div id="notes-filters" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1 md:pb-0">
                        <button data-filter="All" class="note-filter-btn px-4 py-2 rounded-xl text-sm font-semibold bg-navy-900 text-white shadow-sm transition-all shrink-0">All</button>
                        <button data-filter="Class 10" class="note-filter-btn px-4 py-2 rounded-xl text-sm font-medium text-slate-600 hover:bg-white hover:text-navy-900 transition-all shrink-0">Class 10</button>
                        <button data-filter="Class 9" class="note-filter-btn px-4 py-2 rounded-xl text-sm font-medium text-slate-600 hover:bg-white hover:text-navy-900 transition-all shrink-0">Class 9</button>
                        <button data-filter="Class 1-8" class="note-filter-btn px-4 py-2 rounded-xl text-sm font-medium text-slate-600 hover:bg-white hover:text-navy-900 transition-all shrink-0">Class 1-8</button>
                        <button data-filter="Exam Papers" class="note-filter-btn px-4 py-2 rounded-xl text-sm font-medium text-slate-600 hover:bg-white hover:text-navy-900 transition-all shrink-0">Exam Papers</button>
                    </div>

                    <div class="relative w-full md:w-72">
                        <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                        <input 
                            type="text" 
                            id="notes-search" 
                            placeholder="Search notes (e.g., Lenses, DNA)..." 
                            class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-white border border-slate-200 text-sm text-navy-900 placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-indigoaccent-500 transition-all"
                        >
                    </div>
                </div>

                <!-- Notes Grid -->
                <div id="notes-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    <!-- Populated dynamically via notesData -->
                </div>

                <div id="notes-empty" class="hidden text-center py-12 px-4">
                    <div class="w-12 h-12 rounded-2xl bg-slate-100 text-slate-400 flex items-center justify-center mx-auto mb-3">
                        <i data-lucide="file-search" class="w-6 h-6"></i>
                    </div>
                    <h3 class="text-base font-semibold text-navy-900">No matching notes found</h3>
                    <p class="text-sm text-slate-500 mt-1">Try a different keyword or filter tab.</p>
                </div>
            </div>
        </section>

        <!-- 5. LITERATURE SECTION (साहित्य) -->
        <section id="literature" class="py-16 sm:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10">
                <div>
                    <span class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-amberbrand-700 bg-amberbrand-50 px-3 py-1 rounded-full mb-3">
                        <i data-lucide="feather" class="w-3.5 h-3.5"></i> Literary Space
                    </span>
                    <h2 class="text-3xl sm:text-4xl font-bold text-navy-900 font-serif tracking-tight">Literature <span class="font-nepali text-amberbrand-600">(साहित्य)</span></h2>
                    <p class="text-slate-600 mt-2 max-w-xl">A quiet corner for Nepali &amp; English poetry, gajals, reflective essays, and personal articles.</p>
                </div>

                <!-- Category Filter Pills -->
                <div id="lit-filters" class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1 md:pb-0">
                    <button data-lit="All" class="lit-filter-btn px-4 py-2 rounded-xl text-sm font-semibold bg-amberbrand-600 text-white shadow-sm transition-all shrink-0">All</button>
                    <button data-lit="Poetry / Gajal" class="lit-filter-btn px-4 py-2 rounded-xl text-sm font-medium text-slate-600 bg-white border border-slate-200 hover:text-navy-900 transition-all shrink-0">Poetry / Gajal</button>
                    <button data-lit="Essays" class="lit-filter-btn px-4 py-2 rounded-xl text-sm font-medium text-slate-600 bg-white border border-slate-200 hover:text-navy-900 transition-all shrink-0">Essays</button>
                    <button data-lit="Articles" class="lit-filter-btn px-4 py-2 rounded-xl text-sm font-medium text-slate-600 bg-white border border-slate-200 hover:text-navy-900 transition-all shrink-0">Articles</button>
                </div>
            </div>

            <div id="literature-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Populated dynamically via literatureData -->
            </div>
        </section>

        <!-- 6. BOOK SUMMARIES & READING CORNER -->
        <section id="books" class="py-16 sm:py-24 bg-navy-900 text-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
                    <div>
                        <span class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-amberbrand-500 bg-white/10 px-3 py-1 rounded-full mb-3">
                            <i data-lucide="library" class="w-3.5 h-3.5"></i> Reading Corner
                        </span>
                        <h2 class="text-3xl sm:text-4xl font-bold font-serif tracking-tight">Book Summaries</h2>
                        <p class="text-slate-300 mt-2 max-w-xl">Lessons and key takeaways from books I've read—summarized simply in Nepali and English.</p>
                    </div>
                </div>

                <div id="books-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    <!-- Populated dynamically via booksData -->
                </div>
            </div>
        </section>

        <!-- 7. STUDENT CORNER (CLASSROOM & STUDENT PHOTOS) -->
        <section id="student-corner" class="py-16 sm:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-2xl mx-auto mb-12">
                <span class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-indigoaccent-700 bg-indigoaccent-50 px-3 py-1 rounded-full mb-3">
                    <i data-lucide="smile" class="w-3.5 h-3.5"></i> Classroom Joy
                </span>
                <h2 class="text-3xl sm:text-4xl font-bold text-navy-900 tracking-tight">Student Corner</h2>
                <p class="text-slate-600 mt-3">Celebrating our amazing students at <strong>Gyan Jyoti Pathshala</strong>&mdash;group presentations, science models, creative projects, and everyday classroom moments.</p>
            </div>

            <!-- Photo Gallery Grid -->
            <div id="student-gallery-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Populated dynamically via studentPhotosData -->
            </div>
        </section>

        <!-- 7B. DIRECT CONTACT & SOCIAL CARD -->
        <section id="contact" class="py-12 sm:py-16 bg-white border-t border-slate-200/80">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="bg-gradient-to-br from-slate-50 to-indigoaccent-50/50 rounded-3xl p-6 sm:p-10 border border-slate-200/90 shadow-sm">
                    <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-8">
                        <div class="max-w-xl">
                            <span class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-indigoaccent-700 bg-white px-3 py-1 rounded-full border border-indigoaccent-100 mb-3">
                                <i data-lucide="phone-call" class="w-3.5 h-3.5"></i> Direct Contact
                            </span>
                            <h2 class="text-2xl sm:text-3xl font-bold text-navy-900 tracking-tight mb-2">Reach Out to Dipesh Bhandary</h2>
                            <p class="text-slate-600 text-sm sm:text-base">
                                Have questions about Class 9/10 Science notes, collaborations, or literature? Call, message on WhatsApp, or connect on Instagram.
                            </p>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5 shrink-0">
                            <a id="contact-phone-link" href="tel:+9779763767672" class="flex items-center gap-3 px-4 py-3.5 rounded-2xl bg-navy-900 text-white hover:bg-indigoaccent-700 transition-colors shadow-sm">
                                <i data-lucide="phone" class="w-5 h-5 text-amberbrand-400 shrink-0"></i>
                                <div>
                                    <p class="text-[11px] uppercase tracking-wider text-slate-300">Call</p>
                                    <p id="contact-phone-text" class="text-sm font-bold">+977 9763767672</p>
                                </div>
                            </a>

                            <a id="contact-whatsapp-link" href="https://wa.me/9779763767672" target="_blank" rel="noopener noreferrer" class="flex items-center gap-3 px-4 py-3.5 rounded-2xl bg-emerald-600 text-white hover:bg-emerald-700 transition-colors shadow-sm">
                                <i data-lucide="message-circle" class="w-5 h-5 shrink-0"></i>
                                <div>
                                    <p class="text-[11px] uppercase tracking-wider text-emerald-100">WhatsApp</p>
                                    <p class="text-sm font-bold">Chat Now</p>
                                </div>
                            </a>

                            <a id="contact-instagram-link" href="https://instagram.com" target="_blank" rel="noopener noreferrer" class="flex items-center gap-3 px-4 py-3.5 rounded-2xl bg-white text-navy-900 border border-slate-200 hover:border-amberbrand-500 transition-colors shadow-sm">
                                <i data-lucide="instagram" class="w-5 h-5 text-pink-600 shrink-0"></i>
                                <div>
                                    <p class="text-[11px] uppercase tracking-wider text-slate-500">Instagram</p>
                                    <p id="contact-instagram-handle" class="text-sm font-bold">@dipesh.bhandary</p>
                                </div>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- 8. ABOUT & CONNECT FOOTER -->
    <footer id="about" class="bg-starfield text-slate-300 pt-16 pb-10 border-t border-indigo-950/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 pb-12 border-b border-slate-800/80">
                
                <!-- Bio Column -->
                <div class="lg:col-span-5">
                    <div class="flex items-center gap-3 mb-5">
                        <div class="w-10 h-10 rounded-xl bg-amberbrand-500 text-navy-950 flex items-center justify-center">
                            <i data-lucide="atom" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <h3 class="font-bold text-white text-lg leading-tight">Dipesh Bhandary</h3>
                            <p class="text-xs text-amberbrand-400">Gyan Jyoti Pathshala, Tulsipur-01, Bhamake, Dang</p>
                        </div>
                    </div>
                    <p class="text-slate-300 text-sm leading-relaxed mb-6">
                        Secondary Level Science Teacher (since 2023) with a B.Sc. in Physics. Through <em>Science Maths in Nepali</em>, I bring Physics, Astronomy, and Mathematics closer to students&mdash;while sharing Nepali literature and book summaries for lifelong learners.
                    </p>
                    
                    <!-- Social Links -->
                    <div class="flex flex-wrap items-center gap-2.5">
                        <a id="footer-youtube-link" href="https://youtube.com/@sciencemathsinnepali-7" target="_blank" rel="noopener noreferrer" aria-label="YouTube" class="inline-flex items-center gap-2 px-3.5 py-2.5 rounded-xl bg-red-600 hover:bg-red-700 text-white text-sm font-medium transition-colors">
                            <i data-lucide="youtube" class="w-4 h-4"></i> YouTube
                        </a>
                        <a id="footer-instagram-link" href="https://instagram.com" target="_blank" rel="noopener noreferrer" aria-label="Instagram" class="inline-flex items-center gap-2 px-3.5 py-2.5 rounded-xl bg-pink-600 hover:bg-pink-700 text-white text-sm font-medium transition-colors">
                            <i data-lucide="instagram" class="w-4 h-4"></i> Instagram
                        </a>
                        <a id="footer-whatsapp-link" href="https://wa.me/9779763767672" target="_blank" rel="noopener noreferrer" aria-label="WhatsApp" class="inline-flex items-center gap-2 px-3.5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-medium transition-colors">
                            <i data-lucide="message-circle" class="w-4 h-4"></i> WhatsApp
                        </a>
                        <a id="footer-email-link" href="mailto:contact@example.com" aria-label="Email" class="inline-flex items-center gap-2 px-3.5 py-2.5 rounded-xl bg-slate-800 hover:bg-indigoaccent-600 text-white text-sm font-medium transition-colors">
                            <i data-lucide="mail" class="w-4 h-4"></i> Email
                        </a>
                    </div>
                    <p class="text-xs text-slate-400 mt-4">
                        Phone: <a id="footer-phone-link" href="tel:+9779763767672" class="text-amberbrand-400 hover:underline font-medium">+977 9763767672</a>
                    </p>
                </div>

                <!-- Quick Contact Form -->
                <div class="lg:col-span-7">
                    <form id="contact-form" class="bg-slate-900/90 p-6 sm:p-8 rounded-2xl border border-slate-800">
                        <h4 class="text-white font-semibold text-lg mb-4">Get in Touch / Request a Topic</h4>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-4">
                            <input type="text" required placeholder="Your Name" class="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-800 text-white text-sm placeholder:text-slate-500 focus:outline-none focus:border-amberbrand-500">
                            <input type="email" required placeholder="Email Address" class="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-800 text-white text-sm placeholder:text-slate-500 focus:outline-none focus:border-amberbrand-500">
                        </div>
                        <textarea rows="3" required placeholder="Write a message, suggest a book summary, or request a Science/Maths lesson..." class="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-800 text-white text-sm placeholder:text-slate-500 focus:outline-none focus:border-amberbrand-500 resize-none mb-4"></textarea>
                        <button type="submit" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-amberbrand-500 hover:bg-amberbrand-600 text-navy-950 font-semibold text-sm transition-colors">
                            <i data-lucide="send" class="w-4 h-4"></i> Send Message
                        </button>
                    </form>
                </div>
            </div>

            <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-400">
                <p>&copy; 2026 Dipesh Bhandary &bull; Gyan Jyoti Pathshala, Tulsipur-01, Bhamake, Dang &bull; Teaching Since 2023</p>
                <a href="https://youtube.com/@sciencemathsinnepali-7" target="_blank" rel="noopener noreferrer" class="hover:text-amberbrand-400 transition-colors">Science Maths in Nepali (YouTube)</a>
            </div>
        </div>
    </footer>

    <!-- ==================== MODALS ==================== -->

    <!-- Universal Reader Modal (Notes, Literature, Book Summaries) -->
    <div id="reader-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 sm:p-6 bg-navy-950/75 backdrop-blur-sm">
        <div class="bg-white rounded-3xl max-w-2xl w-full max-h-[88vh] flex flex-col shadow-2xl border border-slate-200 modal-enter overflow-hidden">
            <div class="px-6 py-4 border-b border-slate-200 flex items-center justify-between bg-slate-50">
                <div class="flex items-center gap-2">
                    <span id="modal-badge" class="px-2.5 py-1 rounded-lg text-xs font-semibold"></span>
                    <span id="modal-meta" class="text-xs text-slate-500"></span>
                </div>
                <button id="close-reader-modal" class="p-2 rounded-xl text-slate-500 hover:bg-slate-200 hover:text-navy-900 transition-colors">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="p-6 sm:p-8 overflow-y-auto flex-grow">
                <h3 id="modal-title" class="text-2xl sm:text-3xl font-bold text-navy-900 mb-4 leading-snug"></h3>
                <div id="modal-content" class="text-slate-700 leading-relaxed space-y-4"></div>
            </div>
            <div class="px-6 py-4 border-t border-slate-200 bg-slate-50 flex items-center justify-between gap-3">
                <a id="modal-action-btn" href="#" target="_blank" rel="noopener noreferrer" class="hidden inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-indigoaccent-600 text-white text-sm font-medium hover:bg-indigoaccent-700 transition-colors">
                    <i data-lucide="download" class="w-4 h-4"></i> Download PDF
                </a>
                <button id="modal-print-btn" class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-navy-900 text-white text-sm font-medium hover:bg-slate-800 transition-colors">
                    <i data-lucide="printer" class="w-4 h-4"></i> Print / Save
                </button>
                <button id="modal-done-btn" class="ml-auto px-4 py-2 rounded-xl text-sm font-medium text-slate-600 hover:bg-slate-200 transition-colors">Close</button>
            </div>
        </div>
    </div>

    <!-- Video Preview / Embed Modal -->
    <div id="video-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 sm:p-6 bg-navy-950/85 backdrop-blur-sm">
        <div class="bg-navy-900 rounded-3xl max-w-3xl w-full overflow-hidden shadow-2xl border border-slate-700 modal-enter">
            <div class="px-6 py-4 border-b border-slate-800 flex items-center justify-between">
                <h3 id="video-modal-title" class="text-white font-semibold text-base sm:text-lg truncate pr-4"></h3>
                <button id="close-video-modal" class="p-2 rounded-xl text-slate-400 hover:bg-slate-800 hover:text-white transition-colors">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div id="video-modal-body" class="aspect-video bg-slate-950 flex flex-col items-center justify-center p-6 text-center">
                <!-- Dynamically filled with iframe (if youtubeId is added) or direct link fallback -->
            </div>
        </div>
    </div>

    <!-- Student Gallery Lightbox -->
    <div id="lightbox-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 sm:p-6 bg-navy-950/90 backdrop-blur-md">
        <button id="close-lightbox" class="absolute top-4 right-4 sm:top-6 sm:right-6 p-3 rounded-full bg-white/10 text-white hover:bg-white/20 transition-colors">
            <i data-lucide="x" class="w-6 h-6"></i>
        </button>
        <div class="max-w-4xl w-full modal-enter text-center">
            <img id="lightbox-img" src="" alt="Student Moment" class="max-h-[75vh] w-auto mx-auto rounded-2xl shadow-2xl border border-white/10">
            <p id="lightbox-caption" class="text-white text-sm sm:text-base mt-4 font-medium"></p>
        </div>
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-6 right-6 z-50 hidden items-center gap-3 bg-navy-900 text-white px-5 py-3.5 rounded-2xl shadow-xl border border-slate-700">
        <div class="w-7 h-7 rounded-full bg-amberbrand-500 text-navy-950 flex items-center justify-center shrink-0">
            <i data-lucide="check" class="w-4 h-4"></i>
        </div>
        <span id="toast-message" class="text-sm font-medium">Thank you! Your message has been received.</span>
    </div>

    <!-- ==================== EDIT SITE / CUSTOMIZE DRAWER ==================== -->
    <div id="editor-drawer" class="fixed inset-0 z-50 hidden justify-end bg-navy-950/70 backdrop-blur-sm">
        <div class="bg-white w-full max-w-2xl h-full flex flex-col shadow-2xl border-l border-slate-200 overflow-hidden">
            <div class="px-6 py-4 bg-navy-900 text-white flex items-center justify-between gap-4">
                <div>
                    <h3 class="font-bold text-lg leading-tight">Edit Site &amp; Customize</h3>
                    <p class="text-xs text-slate-300">Changes save automatically in your browser (localStorage)</p>
                </div>
                <button id="close-editor-btn" type="button" class="p-2 rounded-xl text-slate-300 hover:bg-slate-800 hover:text-white transition-colors">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <!-- Toolbar Actions -->
            <div class="px-6 py-3 bg-slate-50 border-b border-slate-200 flex flex-wrap items-center justify-between gap-2">
                <div class="flex items-center gap-2">
                    <button id="export-json-btn" type="button" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white border border-slate-300 text-xs font-semibold text-navy-900 hover:bg-slate-100">
                        <i data-lucide="download" class="w-3.5 h-3.5"></i> Export JSON
                    </button>
                    <label class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white border border-slate-300 text-xs font-semibold text-navy-900 hover:bg-slate-100 cursor-pointer">
                        <i data-lucide="upload" class="w-3.5 h-3.5"></i> Import JSON
                        <input id="import-json-input" type="file" accept="application/json" class="hidden">
                    </label>
                </div>
                <button id="reset-defaults-btn" type="button" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-red-50 border border-red-200 text-xs font-semibold text-red-700 hover:bg-red-100">
                    <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i> Reset Defaults
                </button>
            </div>

            <!-- Editor Tabs -->
            <div class="px-6 pt-3 bg-white border-b border-slate-200 flex gap-2 overflow-x-auto no-scrollbar">
                <button data-editor-tab="profile" class="editor-tab px-3.5 py-2 rounded-t-xl text-xs font-semibold bg-navy-900 text-white shrink-0">Profile &amp; Links</button>
                <button data-editor-tab="videos" class="editor-tab px-3.5 py-2 rounded-t-xl text-xs font-semibold text-slate-600 hover:bg-slate-100 shrink-0">Videos</button>
                <button data-editor-tab="notes" class="editor-tab px-3.5 py-2 rounded-t-xl text-xs font-semibold text-slate-600 hover:bg-slate-100 shrink-0">Notes</button>
                <button data-editor-tab="literature" class="editor-tab px-3.5 py-2 rounded-t-xl text-xs font-semibold text-slate-600 hover:bg-slate-100 shrink-0">Literature</button>
                <button data-editor-tab="books" class="editor-tab px-3.5 py-2 rounded-t-xl text-xs font-semibold text-slate-600 hover:bg-slate-100 shrink-0">Books</button>
                <button data-editor-tab="gallery" class="editor-tab px-3.5 py-2 rounded-t-xl text-xs font-semibold text-slate-600 hover:bg-slate-100 shrink-0">Gallery</button>
            </div>

            <!-- Editor Body -->
            <div id="editor-body" class="p-6 overflow-y-auto flex-grow space-y-4"></div>
        </div>
    </div>

    <!-- =========================================================================
         EASY-TO-EDIT DATA ARRAYS & INTERACTIVITY
         ========================================================================= -->
    <script>
        const STORAGE_KEY = 'dipesh_site_data_v1';

        const defaultSiteData = {
            profile: {
                name: 'Dipesh Bhandary',
                school: 'Gyan Jyoti Pathshala',
                bio: 'Secondary Level Science Teacher at Gyan Jyoti Pathshala, Tulsipur-01, Bhamake, Dang (Since 2023). Creator of Science Maths in Nepali—blending physics, the cosmos, and Nepali literature.',
                quote: '"From classroom optics to the mysteries of the night sky."',
                profilePhoto: 'https://placehold.co/600x750/0f172a/f59e0b?text=Your+Photo+Here+(Dipesh)',
                phone: '+977 9763767672',
                email: 'contact@example.com',
                youtubeUrl: 'https://youtube.com/@sciencemathsinnepali-7',
                instagramUrl: 'https://instagram.com',
                instagramHandle: '@dipesh.bhandary'
            },
            videos: [
                {
                    title: "Class 10 Lenses & Optics — Complete Concept in Nepali",
                    category: "Class 10",
                    duration: "18:24",
                    youtubeId: "",
                    thumbnail: "https://placehold.co/640x360/0f172a/f59e0b?text=Class+10+Lenses+%26+Optics",
                    url: "https://youtube.com/@sciencemathsinnepali-7"
                },
                {
                    title: "Human Eye & Defects of Vision (Myopia & Hypermetropia)",
                    category: "Class 10",
                    duration: "14:50",
                    youtubeId: "",
                    thumbnail: "https://placehold.co/640x360/1e293b/818cf8?text=Human+Eye+Explained",
                    url: "https://youtube.com/@sciencemathsinnepali-7"
                },
                {
                    title: "Kingdom Plantae & Animalia — Quick Revision",
                    category: "Class 9",
                    duration: "21:15",
                    youtubeId: "",
                    thumbnail: "https://placehold.co/640x360/0f766e/ffffff?text=Plantae+%26+Animalia",
                    url: "https://youtube.com/@sciencemathsinnepali-7"
                }
            ],
            notes: [
                {
                    title: "Lenses & Optical Instruments",
                    category: "Class 10",
                    subject: "Physics",
                    summary: "Concave & convex lenses, ray diagrams, magnification, power of a lens, and solved numericals.",
                    pdfUrl: "#",
                    content: `<p><strong>Lens:</strong> Transparent medium bounded by two surfaces, at least one curved.</p><p><strong>Power Formula:</strong> P = 1 / f (in meters). SI unit is <strong>Dioptre (D)</strong>.</p>`
                },
                {
                    title: "Human Eye & Defects of Vision",
                    category: "Class 10",
                    subject: "Physics / Biology",
                    summary: "Structure of the eye, accommodation, myopia, hypermetropia, and corrective lenses.",
                    pdfUrl: "#",
                    content: `<p><strong>Myopia:</strong> Corrected by a <em>concave lens</em>. <strong>Hypermetropia:</strong> Corrected by a <em>convex lens</em>.</p>`
                },
                {
                    title: "Nature & Environment",
                    category: "Class 9",
                    subject: "Science",
                    summary: "Ecosystems, biodiversity in Nepal, environmental conservation, and climate awareness.",
                    pdfUrl: "#",
                    content: `<p>Every ecosystem balances <strong>Biotic</strong> and <strong>Abiotic</strong> components.</p>`
                }
            ],
            literature: [
                {
                    title: "यात्रा र सपना (Journey & Dreams)",
                    category: "Poetry / Gajal",
                    date: "2026",
                    isNepali: true,
                    preview: "सपना देख्न छोड्नु हुन्न, रात जति लामो भए पनि,<br>बिहानी अवश्य आउँछ, अँध्यारो जति गाढा भए पनि।",
                    fullContent: `<div class="font-nepali text-lg leading-loose text-slate-800 space-y-4 text-center py-2"><p>सपना देख्न छोड्नु हुन्न, रात जति लामो भए पनि,<br>बिहानी अवश्य आउँछ, अँध्यारो जति गाढा भए पनि।</p><p class="text-sm text-amberbrand-700 font-sans pt-3">— Dipesh Bhandary</p></div>`
                },
                {
                    title: "The Classroom as a Garden",
                    category: "Essays",
                    date: "2026",
                    isNepali: false,
                    preview: "Every student grows at their own pace. A teacher's role isn't to force every flower to bloom on the same day, but to nurture the soil.",
                    fullContent: `<p>When we walk into a classroom in Tulsipur, we see dozens of unique worlds. Teaching becomes meaningful when we nurture curiosity and kindness.</p>`
                }
            ],
            books: [
                {
                    title: "The Courage to Be Disliked",
                    author: "Ichiro Kishimi & Fumitake Koga",
                    language: "Nepali Summary",
                    featured: true,
                    cover: "https://placehold.co/400x520/78350f/fef3c7?text=The+Courage+to+Be+Disliked",
                    summary: "एड्लरियन मनोविज्ञानमा आधारित अद्भुत पुस्तक — अरूको अपेक्षाभन्दा माथि उठेर वर्तमानमा कसरी खुसी र स्वतन्त्र भएर बाँच्ने?",
                    fullContent: `<div class="font-nepali space-y-3 text-slate-800"><p><strong>मुख्य सन्देश:</strong> हाम्रो विगतले हाम्रो भविष्य निर्धारण गर्दैन। कार्यको विभाजन सिक्नुपर्छ।</p></div>`
                }
            ],
            gallery: [
                {
                    src: "https://placehold.co/800x600/312e81/ffffff?text=Yoga+Group+Presentation",
                    caption: "Student Group Presentation on Yoga & Wellness"
                },
                {
                    src: "https://placehold.co/800x600/0f766e/ffffff?text=Sanitation+%26+Junk+Food+Awareness",
                    caption: "Awareness Presentation: Sanitation & Avoiding Junk Food"
                },
                {
                    src: "https://placehold.co/800x600/b45309/ffffff?text=Science+Models+Exhibition",
                    caption: "Creative Science Models Built by Our Students"
                }
            ]
        };

        function loadSiteData() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) return structuredClone(defaultSiteData);
                const parsed = JSON.parse(raw);
                return {
                    ...structuredClone(defaultSiteData),
                    ...parsed,
                    profile: { ...defaultSiteData.profile, ...(parsed.profile || {}) }
                };
            } catch {
                return structuredClone(defaultSiteData);
            }
        }

        let siteData = loadSiteData();
        let activeEditorTab = 'profile';

        function saveSiteData(message = 'Saved to browser') {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(siteData));
            } catch {
                // Ignore storage quota errors
            }
            applyProfileAndContact();
            renderVideos();
            renderNotes();
            renderLiterature();
            renderBooks();
            renderGallery();
            showToast(message);
        }

        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-message').textContent = msg;
            toast.classList.remove('hidden');
            toast.classList.add('flex');
            clearTimeout(window.__toastTimer);
            window.__toastTimer = setTimeout(() => {
                toast.classList.add('hidden');
                toast.classList.remove('flex');
            }, 3000);
        }

        function sanitizePhoneDigits(phone) {
            return (phone || '').replace(/[^\d]/g, '');
        }

        function applyProfileAndContact() {
            const p = siteData.profile;
            const digits = sanitizePhoneDigits(p.phone);
            document.getElementById('hero-name').textContent = p.name;
            document.getElementById('hero-card-name').textContent = p.name;
            document.getElementById('hero-school-label').textContent = p.school;
            document.getElementById('hero-bio').textContent = p.bio;
            document.getElementById('hero-quote').textContent = p.quote;
            document.getElementById('hero-profile-img').src = p.profilePhoto;
            document.getElementById('hero-youtube-link').href = p.youtubeUrl;

            document.getElementById('contact-phone-text').textContent = p.phone;
            document.getElementById('contact-phone-link').href = `tel:+${digits}`;
            document.getElementById('contact-whatsapp-link').href = `https://wa.me/${digits}`;
            document.getElementById('contact-instagram-link').href = p.instagramUrl;
            document.getElementById('contact-instagram-handle').textContent = p.instagramHandle;

            document.getElementById('footer-youtube-link').href = p.youtubeUrl;
            document.getElementById('footer-instagram-link').href = p.instagramUrl;
            document.getElementById('footer-whatsapp-link').href = `https://wa.me/${digits}`;
            document.getElementById('footer-email-link').href = `mailto:${p.email}`;
            document.getElementById('footer-phone-link').href = `tel:+${digits}`;
            document.getElementById('footer-phone-link').textContent = p.phone;
        }

        function renderVideos() {
            const videoGrid = document.getElementById('video-grid');
            videoGrid.innerHTML = '';
            siteData.videos.forEach(video => {
                const card = document.createElement('div');
                card.className = "group bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-lg transition-all cursor-pointer flex flex-col";
                card.innerHTML = `
                    <div class="relative aspect-video bg-slate-100 overflow-hidden">
                        <img src="${video.thumbnail}" alt="${video.title}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                        <div class="absolute inset-0 bg-navy-900/20 flex items-center justify-center">
                            <div class="w-12 h-12 rounded-full bg-white/95 text-red-600 flex items-center justify-center shadow-md group-hover:scale-110 transition-transform">
                                <i data-lucide="play" class="w-5 h-5 fill-current ml-0.5"></i>
                            </div>
                        </div>
                        <span class="absolute bottom-2 right-2 px-2 py-0.5 rounded-md bg-navy-900/85 text-white text-xs font-medium">${video.duration}</span>
                    </div>
                    <div class="p-4 flex flex-col flex-grow">
                        <span class="text-xs font-semibold text-indigoaccent-600 mb-1.5">${video.category}</span>
                        <h3 class="font-semibold text-navy-900 text-sm sm:text-base leading-snug group-hover:text-indigoaccent-600 transition-colors">${video.title}</h3>
                    </div>
                `;
                card.addEventListener('click', () => openVideoModal(video));
                videoGrid.appendChild(card);
            });
            lucide.createIcons();
        }

        let activeNoteFilter = 'All';
        const notesGrid = document.getElementById('notes-grid');
        const notesEmpty = document.getElementById('notes-empty');
        const notesSearch = document.getElementById('notes-search');

        function renderNotes() {
            const query = notesSearch.value.trim().toLowerCase();
            const filtered = siteData.notes.filter(note => {
                const matchCat = activeNoteFilter === 'All' || note.category === activeNoteFilter;
                const matchSearch = note.title.toLowerCase().includes(query) || note.summary.toLowerCase().includes(query) || note.subject.toLowerCase().includes(query);
                return matchCat && matchSearch;
            });
            notesGrid.innerHTML = '';
            notesEmpty.classList.toggle('hidden', filtered.length > 0);
            filtered.forEach(note => {
                const card = document.createElement('div');
                card.className = "bg-slate-50 hover:bg-white rounded-2xl p-6 border border-slate-200 hover:border-indigoaccent-300 hover:shadow-md transition-all flex flex-col justify-between";
                card.innerHTML = `
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <span class="px-2.5 py-1 rounded-lg bg-indigoaccent-100 text-indigoaccent-700 text-xs font-semibold">${note.category}</span>
                            <span class="text-xs font-medium text-slate-500">${note.subject}</span>
                        </div>
                        <h3 class="text-lg font-bold text-navy-900 mb-2">${note.title}</h3>
                        <p class="text-sm text-slate-600 leading-relaxed mb-5">${note.summary}</p>
                    </div>
                    <button class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-white border border-slate-200 text-navy-900 text-sm font-semibold hover:bg-navy-900 hover:text-white transition-colors">
                        <i data-lucide="file-text" class="w-4 h-4"></i> Preview / Read Note
                    </button>
                `;
                card.querySelector('button').addEventListener('click', () => {
                    openReaderModal({
                        badge: note.category,
                        badgeClass: 'bg-indigoaccent-100 text-indigoaccent-700',
                        meta: note.subject,
                        title: note.title,
                        content: note.content,
                        pdfUrl: note.pdfUrl
                    });
                });
                notesGrid.appendChild(card);
            });
            lucide.createIcons();
        }
        document.querySelectorAll('.note-filter-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.note-filter-btn').forEach(b => b.className = "note-filter-btn px-4 py-2 rounded-xl text-sm font-medium text-slate-600 hover:bg-white hover:text-navy-900 transition-all shrink-0");
                btn.className = "note-filter-btn px-4 py-2 rounded-xl text-sm font-semibold bg-navy-900 text-white shadow-sm transition-all shrink-0";
                activeNoteFilter = btn.dataset.filter;
                renderNotes();
            });
        });
        notesSearch.addEventListener('input', renderNotes);

        // 3. Render Literature
        let activeLitFilter = 'All';
        const litGrid = document.getElementById('literature-grid');
        function renderLiterature() {
            const filtered = siteData.literature.filter(item => activeLitFilter === 'All' || item.category === activeLitFilter);
            litGrid.innerHTML = '';
            filtered.forEach(item => {
                const card = document.createElement('div');
                card.className = "bg-white hover:shadow-md rounded-2xl p-6 border border-amberbrand-200/80 transition-all flex flex-col justify-between";
                card.innerHTML = `
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <span class="px-2.5 py-1 rounded-lg bg-amberbrand-100 text-amberbrand-700 text-xs font-semibold">${item.category}</span>
                            <span class="text-xs text-slate-500">${item.date}</span>
                        </div>
                        <h3 class="text-lg font-bold text-navy-900 mb-3 ${item.isNepali ? 'font-nepali' : 'font-serif'}">${item.title}</h3>
                        <p class="text-sm leading-relaxed mb-5 ${item.isNepali ? 'font-nepali text-slate-700 text-base leading-loose' : 'text-slate-600'}">${item.preview}</p>
                    </div>
                    <button class="inline-flex items-center gap-1.5 text-sm font-semibold text-amberbrand-700 hover:text-amberbrand-600 transition-colors">
                        Read Full <i data-lucide="arrow-right" class="w-4 h-4"></i>
                    </button>
                `;
                card.querySelector('button').addEventListener('click', () => {
                    openReaderModal({
                        badge: item.category,
                        badgeClass: 'bg-amberbrand-100 text-amberbrand-700',
                        meta: item.date,
                        title: item.title,
                        content: item.fullContent,
                        pdfUrl: null
                    });
                });
                litGrid.appendChild(card);
            });
            lucide.createIcons();
        }
        document.querySelectorAll('.lit-filter-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.lit-filter-btn').forEach(b => b.className = "lit-filter-btn px-4 py-2 rounded-xl text-sm font-medium text-slate-600 bg-white border border-slate-200 hover:text-navy-900 transition-all shrink-0");
                btn.className = "lit-filter-btn px-4 py-2 rounded-xl text-sm font-semibold bg-amberbrand-600 text-white shadow-sm transition-all shrink-0";
                activeLitFilter = btn.dataset.lit;
                renderLiterature();
            });
        });

        // 4. Render Book Summaries
        const booksGrid = document.getElementById('books-grid');
        function renderBooks() {
            booksGrid.innerHTML = '';
            siteData.books.forEach(book => {
                const card = document.createElement('div');
                card.className = `rounded-2xl p-5 border flex flex-col justify-between transition-all ${book.featured ? 'bg-slate-800/90 border-amberbrand-500/60 shadow-lg' : 'bg-slate-800/50 border-slate-700 hover:border-slate-500'}`;
                card.innerHTML = `
                    <div class="flex gap-4 mb-4">
                        <img src="${book.cover}" alt="${book.title}" class="w-20 h-28 object-cover rounded-xl shadow-md shrink-0">
                        <div>
                            <span class="inline-block px-2 py-0.5 rounded text-[11px] font-semibold mb-2 ${book.featured ? 'bg-amberbrand-500 text-navy-950' : 'bg-slate-700 text-slate-300'}">${book.language}</span>
                            <h3 class="font-bold text-white text-base leading-snug font-serif">${book.title}</h3>
                            <p class="text-xs text-slate-400 mt-1">${book.author}</p>
                        </div>
                    </div>
                    <p class="text-sm text-slate-300 leading-relaxed mb-5 ${book.featured ? 'font-nepali' : ''}">${book.summary}</p>
                    <button class="w-full py-2.5 px-4 rounded-xl text-sm font-semibold transition-colors ${book.featured ? 'bg-amberbrand-500 text-navy-950 hover:bg-amberbrand-400' : 'bg-slate-700 text-white hover:bg-slate-600'}">
                        ${book.featured ? 'Read Nepali Summary' : 'Preview Notes'}
                    </button>
                `;
                card.querySelector('button').addEventListener('click', () => {
                    openReaderModal({
                        badge: book.language,
                        badgeClass: 'bg-amberbrand-100 text-amberbrand-700',
                        meta: book.author,
                        title: book.title,
                        content: book.fullContent,
                        pdfUrl: null
                    });
                });
                booksGrid.appendChild(card);
            });
            lucide.createIcons();
        }

        const studentGalleryGrid = document.getElementById('student-gallery-grid');
        function renderGallery() {
            studentGalleryGrid.innerHTML = '';
            siteData.gallery.forEach(photo => {
                const tile = document.createElement('div');
                tile.className = "group relative aspect-[4/3] rounded-2xl overflow-hidden bg-slate-100 cursor-pointer border border-slate-200 shadow-sm hover:shadow-md transition-all";
                tile.innerHTML = `
                    <img src="${photo.src}" alt="${photo.caption}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    <div class="absolute inset-0 bg-gradient-to-t from-navy-950/85 via-transparent to-transparent flex items-end p-4">
                        <p class="text-white text-xs sm:text-sm font-medium">${photo.caption}</p>
                    </div>
                `;
                tile.addEventListener('click', () => openLightbox(photo));
                studentGalleryGrid.appendChild(tile);
            });
            lucide.createIcons();
        }
            readerModal.classList.remove('hidden');
            readerModal.classList.add('flex');
            document.body.style.overflow = 'hidden';
        }
        function closeReaderModal() {
            readerModal.classList.add('hidden');
            readerModal.classList.remove('flex');
            document.body.style.overflow = '';
        }
        document.getElementById('close-reader-modal').addEventListener('click', closeReaderModal);
        document.getElementById('modal-done-btn').addEventListener('click', closeReaderModal);
        document.getElementById('modal-print-btn').addEventListener('click', () => window.print());
        readerModal.addEventListener('click', (e) => { if (e.target === readerModal) closeReaderModal(); });

        // Video Modal
        const videoModal = document.getElementById('video-modal');
        const videoModalBody = document.getElementById('video-modal-body');
        function openVideoModal(video) {
            document.getElementById('video-modal-title').textContent = video.title;
            if (video.youtubeId) {
                videoModalBody.innerHTML = `<iframe class="w-full h-full" src="https://www.youtube.com/embed/${video.youtubeId}?autoplay=1" frameborder="0" allowfullscreen></iframe>`;
            } else {
                videoModalBody.innerHTML = `
                    <div class="w-16 h-16 rounded-full bg-red-600/20 text-red-500 flex items-center justify-center mb-4">
                        <i data-lucide="play" class="w-8 h-8 fill-current ml-1"></i>
                    </div>
                    <p class="text-white font-medium text-lg mb-2">Watch on Science Maths in Nepali</p>
                    <p class="text-slate-400 text-sm max-w-md mb-6">Add a video's 11-character ID to <code>youtubeId</code> in the script to embed it directly right here.</p>
                    <a href="${video.url}" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-red-600 hover:bg-red-700 text-white font-semibold text-sm transition-colors">
                        <i data-lucide="youtube" class="w-4 h-4"></i> Open Channel on YouTube
                    </a>
                `;
                lucide.createIcons();
            }
            videoModal.classList.remove('hidden');
            videoModal.classList.add('flex');
            document.body.style.overflow = 'hidden';
        }
        function closeVideoModal() {
            videoModalBody.innerHTML = '';
            videoModal.classList.add('hidden');
            videoModal.classList.remove('flex');
            document.body.style.overflow = '';
        }
        document.getElementById('close-video-modal').addEventListener('click', closeVideoModal);
        videoModal.addEventListener('click', (e) => { if (e.target === videoModal) closeVideoModal(); });

        // Lightbox Modal
        const lightboxModal = document.getElementById('lightbox-modal');
        function openLightbox(photo) {
            document.getElementById('lightbox-img').src = photo.src;
            document.getElementById('lightbox-caption').textContent = photo.caption;
            lightboxModal.classList.remove('hidden');
            lightboxModal.classList.add('flex');
            document.body.style.overflow = 'hidden';
        }
        function closeLightbox() {
            lightboxModal.classList.add('hidden');
            lightboxModal.classList.remove('flex');
            document.body.style.overflow = '';
        }
        document.getElementById('close-lightbox').addEventListener('click', closeLightbox);
        lightboxModal.addEventListener('click', (e) => { if (e.target === lightboxModal) closeLightbox(); });

        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') { closeReaderModal(); closeVideoModal(); closeLightbox(); }
        });

        // Mobile Menu & Contact Toast
        const mobileMenu = document.getElementById('mobile-menu');
        document.getElementById('mobile-menu-btn').addEventListener('click', () => mobileMenu.classList.toggle('hidden'));
        document.querySelectorAll('.mobile-link').forEach(l => l.addEventListener('click', () => mobileMenu.classList.add('hidden')));

        const toast = document.getElementById('toast');
        document.getElementById('contact-form').addEventListener('submit', (e) => {
            e.preventDefault();
            e.target.reset();
            showToast('Thank you! Your message has been received.');
        });

        /* ==================== EDITOR DRAWER LOGIC ==================== */
        const editorDrawer = document.getElementById('editor-drawer');
        const editorBody = document.getElementById('editor-body');

        function openEditor() {
            editorDrawer.classList.remove('hidden');
            editorDrawer.classList.add('flex');
            document.body.style.overflow = 'hidden';
            renderEditorTab();
        }
        function closeEditor() {
            editorDrawer.classList.add('hidden');
            editorDrawer.classList.remove('flex');
            document.body.style.overflow = '';
        }

        document.getElementById('open-editor-btn').addEventListener('click', openEditor);
        document.getElementById('open-editor-btn-mobile').addEventListener('click', openEditor);
        document.getElementById('mobile-editor-link').addEventListener('click', () => {
            document.getElementById('mobile-menu').classList.add('hidden');
            openEditor();
        });
        document.getElementById('close-editor-btn').addEventListener('click', closeEditor);
        editorDrawer.addEventListener('click', (e) => { if (e.target === editorDrawer) closeEditor(); });

        document.querySelectorAll('.editor-tab').forEach(tab => {
            tab.addEventListener('click', () => {
                document.querySelectorAll('.editor-tab').forEach(t => t.className = 'editor-tab px-3.5 py-2 rounded-t-xl text-xs font-semibold text-slate-600 hover:bg-slate-100 shrink-0');
                tab.className = 'editor-tab px-3.5 py-2 rounded-t-xl text-xs font-semibold bg-navy-900 text-white shrink-0';
                activeEditorTab = tab.dataset.editorTab;
                renderEditorTab();
            });
        });

        function inputField(label, value, onInput) {
            const wrap = document.createElement('div');
            wrap.innerHTML = `<label class="block text-xs font-semibold text-slate-600 mb-1">${label}</label>`;
            const input = document.createElement('input');
            input.type = 'text';
            input.value = value || '';
            input.className = 'w-full px-3 py-2 rounded-xl border border-slate-300 text-sm text-navy-900 focus:outline-none focus:border-indigoaccent-600';
            input.addEventListener('input', (e) => onInput(e.target.value));
            wrap.appendChild(input);
            return wrap;
        }

        function renderEditorTab() {
            editorBody.innerHTML = '';
            if (activeEditorTab === 'profile') {
                const p = siteData.profile;
                const grid = document.createElement('div');
                grid.className = 'space-y-3';
                grid.appendChild(inputField('Name', p.name, v => p.name = v));
                grid.appendChild(inputField('School', p.school, v => p.school = v));
                grid.appendChild(inputField('Phone (with country code)', p.phone, v => p.phone = v));
                grid.appendChild(inputField('Email', p.email, v => p.email = v));
                grid.appendChild(inputField('YouTube Channel URL', p.youtubeUrl, v => p.youtubeUrl = v));
                grid.appendChild(inputField('Instagram URL', p.instagramUrl, v => p.instagramUrl = v));
                grid.appendChild(inputField('Instagram Handle', p.instagramHandle, v => p.instagramHandle = v));
                grid.appendChild(inputField('Profile Photo URL', p.profilePhoto, v => p.profilePhoto = v));
                grid.appendChild(inputField('Hero Quote', p.quote, v => p.quote = v));

                const bioWrap = document.createElement('div');
                bioWrap.innerHTML = `<label class="block text-xs font-semibold text-slate-600 mb-1">Hero Bio</label>`;
                const ta = document.createElement('textarea');
                ta.rows = 3;
                ta.value = p.bio;
                ta.className = 'w-full px-3 py-2 rounded-xl border border-slate-300 text-sm text-navy-900 focus:outline-none focus:border-indigoaccent-600';
                ta.addEventListener('input', e => p.bio = e.target.value);
                bioWrap.appendChild(ta);
                grid.appendChild(bioWrap);

                const saveBtn = document.createElement('button');
                saveBtn.type = 'button';
                saveBtn.className = 'w-full py-2.5 rounded-xl bg-navy-900 text-white text-sm font-semibold hover:bg-indigoaccent-700';
                saveBtn.textContent = 'Save Profile & Links';
                saveBtn.addEventListener('click', () => saveSiteData('Profile & links saved'));
                grid.appendChild(saveBtn);
                editorBody.appendChild(grid);
                return;
            }

            const map = {
                videos: { list: siteData.videos, template: () => ({ title: 'New Video Lesson', category: 'Class 10', duration: '12:00', youtubeId: '', thumbnail: 'https://placehold.co/640x360/0f172a/f59e0b?text=New+Video', url: siteData.profile.youtubeUrl }), fields: ['title', 'category', 'duration', 'youtubeId', 'thumbnail'] },
                notes: { list: siteData.notes, template: () => ({ title: 'New Note', category: 'Class 10', subject: 'Physics', summary: 'Summary...', pdfUrl: '#', content: '<p>Note content...</p>' }), fields: ['title', 'category', 'subject', 'summary', 'pdfUrl'] },
                literature: { list: siteData.literature, template: () => ({ title: 'New Piece', category: 'Poetry / Gajal', date: '2026', isNepali: true, preview: 'Preview lines...', fullContent: '<p>Full text...</p>' }), fields: ['title', 'category', 'date', 'preview'] },
                books: { list: siteData.books, template: () => ({ title: 'New Book', author: 'Author', language: 'Nepali Summary', featured: false, cover: 'https://placehold.co/400x520/0f172a/f59e0b?text=Book', summary: 'Summary...', fullContent: '<p>Notes...</p>' }), fields: ['title', 'author', 'language', 'cover', 'summary'] },
                gallery: { list: siteData.gallery, template: () => ({ src: 'https://placehold.co/800x600/312e81/ffffff?text=Classroom+Photo', caption: 'New Student Moment' }), fields: ['caption', 'src'] }
            };

            const cfg = map[activeEditorTab];
            const listWrap = document.createElement('div');
            listWrap.className = 'space-y-4';

            cfg.list.forEach((item, idx) => {
                const box = document.createElement('div');
                box.className = 'p-4 rounded-2xl border border-slate-200 bg-slate-50 space-y-2.5';
                cfg.fields.forEach(f => box.appendChild(inputField(f, item[f], v => item[f] = v)));
                const delBtn = document.createElement('button');
                delBtn.type = 'button';
                delBtn.className = 'text-xs font-semibold text-red-600 hover:underline';
                delBtn.textContent = 'Remove Item';
                delBtn.addEventListener('click', () => {
                    cfg.list.splice(idx, 1);
                    renderEditorTab();
                    saveSiteData('Item removed');
                });
                box.appendChild(delBtn);
                listWrap.appendChild(box);
            });

            const addBtn = document.createElement('button');
            addBtn.type = 'button';
            addBtn.className = 'w-full py-2 rounded-xl border border-dashed border-slate-400 text-sm font-semibold text-navy-900 hover:bg-slate-50';
            addBtn.textContent = '+ Add Item';
            addBtn.addEventListener('click', () => {
                cfg.list.push(cfg.template());
                renderEditorTab();
            });

            const saveBtn = document.createElement('button');
            saveBtn.type = 'button';
            saveBtn.className = 'w-full py-2.5 rounded-xl bg-navy-900 text-white text-sm font-semibold hover:bg-indigoaccent-700';
            saveBtn.textContent = 'Save Changes';
            saveBtn.addEventListener('click', () => saveSiteData('Changes saved'));

            editorBody.appendChild(listWrap);
            editorBody.appendChild(addBtn);
            editorBody.appendChild(saveBtn);
        }

        document.getElementById('export-json-btn').addEventListener('click', () => {
            const blob = new Blob([JSON.stringify(siteData, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'dipesh-bhandary-site-data.json';
            a.click();
            URL.revokeObjectURL(url);
            showToast('Exported JSON backup');
        });

        document.getElementById('import-json-input').addEventListener('change', (e) => {
            const file = e.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = () => {
                try {
                    const parsed = JSON.parse(String(reader.result || '{}'));
                    siteData = { ...structuredClone(defaultSiteData), ...parsed, profile: { ...defaultSiteData.profile, ...(parsed.profile || {}) } };
                    renderEditorTab();
                    saveSiteData('Imported JSON backup');
                } catch {
                    showToast('Invalid JSON file');
                }
            };
            reader.readAsText(file);
        });

        document.getElementById('reset-defaults-btn').addEventListener('click', () => {
            localStorage.removeItem(STORAGE_KEY);
            siteData = structuredClone(defaultSiteData);
            renderEditorTab();
            saveSiteData('Reset to default content');
        });

        // Initialize
        applyProfileAndContact();
        renderVideos();
        renderNotes();
        renderLiterature();
        renderBooks();
        renderGallery();
        lucide.createIcons();
    </script>
</body>
</html>
