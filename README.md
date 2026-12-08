<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Devanshi Tech Computer Classes | Raebareli</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background-color: #f4f7fb;
            color: #1e293b;
        }
        .hero-bg {
            background: linear-gradient(135deg, #0f2c59 0%, #1d4ed8 100%);
        }
    </style>
</head>
<body class="antialiased selection:bg-[#1d4ed8] selection:text-white">

    <!-- Header & Navigation -->
    <header class="bg-white sticky top-0 z-50 shadow-sm border-b border-slate-200/80">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 py-3.5 flex justify-between items-center">
            <!-- Brand Logo & Name -->
            <a href="#home" class="flex items-center gap-3">
                <div class="w-11 h-11 rounded-lg bg-[#163a6c] text-white flex items-center justify-center font-extrabold text-lg tracking-tight shadow-sm">
                    DT
                </div>
                <div>
                    <h1 class="text-lg sm:text-xl font-extrabold text-[#163a6c] leading-tight tracking-tight">DEVANSHI TECH</h1>
                    <span class="block text-xs text-slate-500 font-medium">Computer Classes | Raebareli</span>
                </div>
            </a>

            <!-- Desktop Navigation -->
            <nav class="hidden md:flex items-center gap-6 text-sm font-semibold text-slate-700">
                <a href="#home" class="hover:text-[#163a6c] transition">Home</a>
                <a href="#courses" class="hover:text-[#163a6c] transition">Courses &amp; Syllabus</a>
                <a href="#toppers" class="hover:text-[#163a6c] transition">Our Toppers</a>
                <a href="#faculty" class="hover:text-[#163a6c] transition">About Faculty</a>
                <a href="#contact" class="bg-[#1d4ed8] hover:bg-[#1e40af] text-white px-4 py-2 rounded-lg transition shadow-sm">
                    Enquire Now
                </a>
            </nav>

            <!-- Mobile Menu Toggle -->
            <button id="menu-toggle" aria-label="Toggle Menu" class="md:hidden p-2 rounded-lg text-[#163a6c] hover:bg-slate-100">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"></path>
                </svg>
            </button>
        </div>

        <!-- Mobile Dropdown Menu -->
        <div id="mobile-nav" class="hidden md:hidden bg-white border-t border-slate-200 px-4 pt-2 pb-4 space-y-2 shadow-md">
            <a href="#home" class="block py-2 px-3 rounded-lg text-slate-700 hover:bg-slate-100 font-semibold text-sm">Home</a>
            <a href="#courses" class="block py-2 px-3 rounded-lg text-slate-700 hover:bg-slate-100 font-semibold text-sm">Courses &amp; Syllabus</a>
            <a href="#toppers" class="block py-2 px-3 rounded-lg text-slate-700 hover:bg-slate-100 font-semibold text-sm">Our Toppers</a>
            <a href="#faculty" class="block py-2 px-3 rounded-lg text-slate-700 hover:bg-slate-100 font-semibold text-sm">About Faculty</a>
            <a href="#contact" class="block py-2.5 px-3 rounded-lg bg-[#1d4ed8] text-white font-bold text-sm text-center">Enquire Now</a>
        </div>
    </header>

    <!-- Hero Banner -->
    <section id="home" class="hero-bg text-white py-12 sm:py-16 px-4 sm:px-6">
        <div class="max-w-6xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
            
            <!-- Left Content -->
            <div class="lg:col-span-7 space-y-5">
                <h2 class="text-3xl sm:text-4xl lg:text-[42px] font-extrabold leading-[1.18] tracking-tight">
                    DEVANSHI TECH<br>COMPUTER CLASSES
                </h2>
                <p class="text-lg sm:text-xl text-blue-100 font-medium">
                    Raebareli's Trusted Computer Coaching for ICSE, ISC &amp; Programming
                </p>

                <div class="inline-block bg-white/15 border border-white/30 text-[#fde68a] px-4 py-1.5 rounded-lg font-semibold text-xs sm:text-sm">
                    20+ Years Teaching Experience | Specializing in Board Exams
                </div>

                <ul class="space-y-3 text-sm sm:text-base text-blue-50 pt-1">
                    <li class="flex items-start gap-2.5">
                        <span class="text-[#fbbf24] font-bold mt-0.5">&#10004;</span>
                        <span><strong>ICSE (Class 10th) &amp; ISC (Class 12th)</strong> Computer Applications &amp; Computer Science</span>
                    </li>
                    <li class="flex items-start gap-2.5">
                        <span class="text-[#fbbf24] font-bold mt-0.5">&#10004;</span>
                        <span><strong>CCC</strong> (Course on Computer Concepts)</span>
                    </li>
                    <li class="flex items-start gap-2.5">
                        <span class="text-[#fbbf24] font-bold mt-0.5">&#10004;</span>
                        <span><strong>Programming:</strong> C, C++, Java, Python, SQL, Oracle, Visual Basic, JavaScript, HTML &amp; CSS</span>
                    </li>
                </ul>

                <div class="flex flex-wrap gap-3.5 pt-2">
                    <a href="#contact" class="bg-[#eab308] hover:bg-[#facc15] text-slate-900 font-bold px-6 py-3 rounded-lg transition shadow-md text-sm sm:text-base">
                        Enroll Now (New Batches Open)
                    </a>
                    <a href="#courses" class="border-[1.5px] border-white hover:bg-white/15 text-white font-semibold px-6 py-3 rounded-lg transition text-sm sm:text-base">
                        View Syllabus
                    </a>
                </div>
            </div>

            <!-- Right Framed Teacher Portrait Card -->
            <div class="lg:col-span-5 flex justify-center">
                <div class="w-full max-w-[340px] bg-white rounded-xl overflow-hidden shadow-2xl border-[3px] border-white">
                    <div class="relative bg-slate-200 h-[310px] overflow-hidden">
                        <!-- Sir's Photo -->
                        <img
                            id="teacher-img"
                            src="1000245890.png"
                            alt="Senior Faculty & Director - Devanshi Tech Computer Classes"
                            class="w-full h-full object-cover object-top block"
                        >
                    </div>
                    <div class="bg-[#0f2c59] text-white px-4 py-3.5">
                        <strong class="block text-sm sm:text-base text-[#fde68a] mb-0.5">Senior Faculty &amp; Director</strong>
                        <p class="text-xs sm:text-sm text-slate-100 leading-snug">
                            MCA, PGDCA, M.A. (English), B.Ed., CTET<br>
                            20+ Years Experience (incl. 12 Years at St. James')
                        </p>
                    </div>
                </div>
            </div>

        </div>
    </section>

    <!-- Main Content Container -->
    <main class="max-w-6xl mx-auto px-4 sm:px-6 py-10 space-y-12">

        <!-- Section 1: Toppers & Faculty -->
        <section id="toppers">
            <h2 class="text-2xl font-extrabold text-[#0f2c59] border-l-[5px] border-[#1d4ed8] pl-3 mb-6">
                Our 100/100 Board Toppers &amp; Faculty
            </h2>

            <div id="faculty" class="grid grid-cols-1 md:grid-cols-3 gap-6">
                
                <!-- Topper Card 1: Aditya Kumar Shukla -->
                <div class="bg-white border-[1.5px] border-[#fde68a] rounded-xl p-4 sm:p-5 flex items-center gap-4 shadow-sm">
                    <div class="w-[88px] h-[105px] rounded-lg overflow-hidden border-2 border-[#1d4ed8] bg-sky-100 shrink-0">
                        <!-- Student Aditya Kumar Shukla Photo -->
                        <img
                            id="aditya-img"
                            src="1000245891.png"
                            alt="Aditya Kumar Shukla"
                            class="w-full h-full object-cover object-top block"
                        >
                    </div>
                    <div>
                        <h3 class="text-lg font-bold text-slate-900 leading-snug mb-1">Aditya Kumar Shukla</h3>
                        <span class="inline-block bg-[#dcfce7] text-[#166534] font-extrabold text-xs sm:text-sm px-2.5 py-0.5 rounded mb-1.5">
                            Score: 100 / 100
                        </span>
                        <p class="text-sm text-slate-600 leading-snug">
                            <strong>St. Peter's School</strong><br>ICSE / ISC Board
                        </p>
                    </div>
                </div>

                <!-- Topper Card 2: Manjari Srivastava -->
                <div class="bg-white border-[1.5px] border-[#fde68a] rounded-xl p-4 sm:p-5 flex items-center gap-4 shadow-sm">
                    <div class="w-[88px] h-[105px] rounded-lg bg-[#e0e7ff] text-[#1e3a8a] border-2 border-[#93c5fd] flex items-center justify-center text-2xl font-extrabold shrink-0">
                        MS
                    </div>
                    <div>
                        <h3 class="text-lg font-bold text-slate-900 leading-snug mb-1">Manjari Srivastava</h3>
                        <span class="inline-block bg-[#dcfce7] text-[#166534] font-extrabold text-xs sm:text-sm px-2.5 py-0.5 rounded mb-1.5">
                            Score: 100 / 100
                        </span>
                        <p class="text-sm text-slate-600 leading-snug">
                            <strong>St. James' School</strong><br>ICSE / ISC Board
                        </p>
                    </div>
                </div>

                <!-- Card 3: Meet Our Expert Faculty -->
                <div class="bg-white border-[1.5px] border-slate-300 rounded-xl p-5 shadow-sm">
                    <h3 class="text-lg font-bold text-[#0f2c59] mb-2.5">Meet Our Expert Faculty</h3>
                    <ul class="list-disc pl-5 space-y-1.5 text-sm text-slate-700">
                        <li><strong>Qualifications:</strong> MCA, PGDCA, M.A. (English), B.Ed., CTET Qualified</li>
                        <li><strong>Experience:</strong> 20+ Years Teaching Experience (including 12 Years at St. James')</li>
                        <li>Concept-oriented learning, board-focused coding practicals, and personal guidance for every student.</li>
                    </ul>
                </div>

            </div>
        </section>

        <!-- Section 2: Courses & Programming Languages -->
        <section id="courses">
            <h2 class="text-2xl font-extrabold text-[#0f2c59] border-l-[5px] border-[#1d4ed8] pl-3 mb-6">
                Courses &amp; Programming Languages
            </h2>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                
                <!-- Academic & Diploma Courses -->
                <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
                    <h3 class="text-lg sm:text-xl font-bold text-[#1d4ed8] pb-2.5 mb-3 border-b-2 border-[#eff6ff]">
                        Academic &amp; Diploma Courses
                    </h3>
                    <ul class="divide-y divide-dashed divide-slate-200 text-sm sm:text-base text-slate-700">
                        <li class="py-2.5">
                            <strong>ICSE (Class 10th):</strong> Complete Java programming, theory, past board papers &amp; project guidance.
                        </li>
                        <li class="py-2.5">
                            <strong>ISC (Class 12th):</strong> Complete Computer Science syllabus, data structures, recursion, boolean algebra &amp; practical prep.
                        </li>
                        <li class="pt-2.5">
                            <strong>CCC Course:</strong> Computer fundamentals, office tools, internet &amp; exam preparation.
                        </li>
                    </ul>
                </div>

                <!-- Languages & Technologies Taught -->
                <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-sm">
                    <h3 class="text-lg sm:text-xl font-bold text-[#1d4ed8] pb-2.5 mb-3 border-b-2 border-[#eff6ff]">
                        Languages &amp; Technologies Taught
                    </h3>
                    <p class="text-sm text-slate-600 mb-4">
                        Step-by-step practical coding from basics to advanced logic building:
                    </p>
                    <div class="flex flex-wrap gap-2.5">
                        <span class="bg-[#eff6ff] text-[#1e3a8a] border border-[#bfdbfe] px-3.5 py-1.5 rounded-lg font-bold text-sm">C</span>
                        <span class="bg-[#eff6ff] text-[#1e3a8a] border border-[#bfdbfe] px-3.5 py-1.5 rounded-lg font-bold text-sm">C++</span>
                        <span class="bg-[#eff6ff] text-[#1e3a8a] border border-[#bfdbfe] px-3.5 py-1.5 rounded-lg font-bold text-sm">Java</span>
                        <span class="bg-[#eff6ff] text-[#1e3a8a] border border-[#bfdbfe] px-3.5 py-1.5 rounded-lg font-bold text-sm">Python</span>
                        <span class="bg-[#eff6ff] text-[#1e3a8a] border border-[#bfdbfe] px-3.5 py-1.5 rounded-lg font-bold text-sm">SQL</span>
                        <span class="bg-[#eff6ff] text-[#1e3a8a] border border-[#bfdbfe] px-3.5 py-1.5 rounded-lg font-bold text-sm">Oracle</span>
                        <span class="bg-[#eff6ff] text-[#1e3a8a] border border-[#bfdbfe] px-3.5 py-1.5 rounded-lg font-bold text-sm">Visual Basic (VB)</span>
                        <span class="bg-[#eff6ff] text-[#1e3a8a] border border-[#bfdbfe] px-3.5 py-1.5 rounded-lg font-bold text-sm">JavaScript</span>
                        <span class="bg-[#eff6ff] text-[#1e3a8a] border border-[#bfdbfe] px-3.5 py-1.5 rounded-lg font-bold text-sm">HTML</span>
                        <span class="bg-[#eff6ff] text-[#1e3a8a] border border-[#bfdbfe] px-3.5 py-1.5 rounded-lg font-bold text-sm">CSS</span>
                    </div>
                </div>

            </div>
        </section>

        <!-- Section 3: Admission & Institute Address -->
        <section id="contact">
            <h2 class="text-2xl font-extrabold text-[#0f2c59] border-l-[5px] border-[#1d4ed8] pl-3 mb-6">
                Admission &amp; Institute Address
            </h2>

            <div class="bg-white rounded-xl p-6 sm:p-8 border border-slate-300 shadow-sm grid grid-cols-1 md:grid-cols-2 gap-8">
                
                <!-- Institute Details -->
                <div class="space-y-3 text-slate-700">
                    <h3 class="text-xl font-bold text-[#0f2c59] mb-2">Visit Our Coaching Center</h3>
                    <p class="text-sm sm:text-base"><strong>Institute Name:</strong> Devanshi Tech Computer Classes</p>
                    <p class="text-sm sm:text-base"><strong>Address:</strong> Near Gol Chauraha, Manika Talkies, Raebareli (U.P.)</p>
                    <p class="text-sm sm:text-base"><strong>Batches:</strong> Morning &amp; Evening Batches Available</p>
                    <p class="text-sm sm:text-base"><strong>Contact Number:</strong> +91-XXXXXXXXXX</p>
                    
                    <div class="pt-3">
                        <div class="bg-blue-50 border border-blue-200 rounded-lg p-3.5 text-xs sm:text-sm text-[#0f2c59]">
                            <strong>Note:</strong> Personal attention, weekly coding tests, and complete board practical file support for all ICSE &amp; ISC students.
                        </div>
                    </div>
                </div>

                <!-- Quick Admission Enquiry Form -->
                <div>
                    <h3 class="text-xl font-bold text-[#0f2c59] mb-3">Quick Admission Enquiry</h3>
                    <form id="enquiry-form" class="space-y-3">
                        <input
                            type="text"
                            id="studentName"
                            placeholder="Student Name"
                            required
                            class="w-full px-3.5 py-2.5 border border-slate-300 rounded-lg text-sm focus:outline-none focus:border-[#1d4ed8]"
                        >
                        <input
                            type="text"
                            id="schoolName"
                            placeholder="School Name (e.g., St. Peter's, St. James')"
                            required
                            class="w-full px-3.5 py-2.5 border border-slate-300 rounded-lg text-sm focus:outline-none focus:border-[#1d4ed8]"
                        >
                        <select
                            id="courseSelect"
                            required
                            class="w-full px-3.5 py-2.5 border border-slate-300 rounded-lg text-sm bg-white focus:outline-none focus:border-[#1d4ed8]"
                        >
                            <option value="">Select Class / Course</option>
                            <option value="ICSE (Class 10th)">ICSE (Class 10th)</option>
                            <option value="ISC (Class 12th)">ISC (Class 12th)</option>
                            <option value="CCC Course">CCC Course</option>
                            <option value="Programming Languages (C/C++/Java/Python)">Programming Languages (C/C++/Java/Python)</option>
                        </select>
                        <input
                            type="tel"
                            id="phoneNum"
                            placeholder="Mobile / WhatsApp Number"
                            required
                            class="w-full px-3.5 py-2.5 border border-slate-300 rounded-lg text-sm focus:outline-none focus:border-[#1d4ed8]"
                        >
                        <button
                            type="submit"
                            class="w-full bg-[#1d4ed8] hover:bg-[#0f2c59] text-white font-bold py-2.5 px-5 rounded-lg transition cursor-pointer text-sm sm:text-base"
                        >
                            Submit Enquiry
                        </button>
                        <div id="form-msg" class="hidden p-3 rounded-lg bg-emerald-50 border border-emerald-200 text-[#15803d] font-semibold text-sm">
                            Thank you! Your enquiry details have been noted. We will contact you shortly.
                        </div>
                    </form>
                </div>

            </div>
        </section>

    </main>

    <!-- Footer Bar -->
    <footer class="bg-[#0f2c59] text-white py-5 px-4 sm:px-6 text-xs sm:text-sm">
        <div class="max-w-6xl mx-auto flex flex-col md:flex-row justify-between items-center gap-2 text-center md:text-left">
            <span><strong class="text-[#fde68a]">Address:</strong> Near Gol Chauraha, Manika Talkies, Raebareli (U.P.)</span>
            <span><strong class="text-[#fde68a]">Batches:</strong> Morning &amp; Evening | Contact for Admission</span>
            <span>&copy; 2026 Devanshi Tech Computer Classes</span>
        </div>
    </footer>

    <!-- Script for Mobile Menu, Form Submission, and Safe Preview Fallback -->
    <script>
        // Toggle mobile menu
        const menuToggle = document.getElementById('menu-toggle');
        const mobileNav = document.getElementById('mobile-nav');

        menuToggle.addEventList
