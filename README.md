<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FAQ Registrasi IKT-TL - Badan Karantina Indonesia</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-color: #2c6e3c;
            --primary-dark: #1e4e2c;
            --primary-light: #3d8c52;
            --secondary-color: #f8f9fa;
            --accent-color: #ffc107;
            --text-color: #333;
            --light-gray: #e9ecef;
            --border-color: #dee2e6;
            --box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            color: var(--text-color);
            line-height: 1.6;
            background-color: #f5f5f5;
            background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%232c6e3c' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header Styles */
        header {
            background: linear-gradient(to right, var(--primary-dark), var(--primary-color));
            color: white;
            box-shadow: var(--box-shadow);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        
        .logo-icon {
            font-size: 2.5rem;
            color: var(--accent-color);
        }
        
        .logo-text {
            display: flex;
            flex-direction: column;
        }
        
        .logo-main {
            font-size: 1.5rem;
            font-weight: bold;
        }
        
        .logo-sub {
            font-size: 0.9rem;
            opacity: 0.9;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 25px;
        }
        
        nav ul li a {
            text-decoration: none;
            color: white;
            font-weight: 500;
            transition: color 0.3s;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        
        nav ul li a:hover {
            color: var(--accent-color);
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), url('https://karantinayogya.id/wp-content/uploads/2024/01/cropped-20230605_161301-scaled-1-1035x425.jpg') no-repeat center center;
            background-size: cover;
            color: white;
            padding: 80px 0;
            text-align: center;
            margin-bottom: 40px;
        }
        
        .hero h1 {
            font-size: 2.5rem;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
        }
        
        .hero p {
            font-size: 1.2rem;
            max-width: 800px;
            margin: 0 auto;
        }
        
        /* Breadcrumb */
        .breadcrumb {
            background-color: var(--secondary-color);
            padding: 15px 0;
            margin-bottom: 30px;
            border-bottom: 1px solid var(--border-color);
        }
        
        .breadcrumb-content {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .breadcrumb a {
            color: var(--primary-color);
            text-decoration: none;
        }
        
        .breadcrumb i {
            font-size: 0.8rem;
        }
        
        /* FAQ Content */
        .faq-container {
            display: flex;
            gap: 30px;
            margin-bottom: 50px;
        }
        
        .faq-sidebar {
            flex: 0 0 250px;
            background: white;
            border-radius: 10px;
            padding: 20px;
            box-shadow: var(--box-shadow);
            align-self: flex-start;
            position: sticky;
            top: 90px;
        }
        
        .faq-sidebar h3 {
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 2px solid var(--light-gray);
            color: var(--primary-color);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .faq-sidebar ul {
            list-style: none;
        }
        
        .faq-sidebar ul li {
            margin-bottom: 10px;
        }
        
        .faq-sidebar ul li a {
            color: var(--text-color);
            text-decoration: none;
            transition: color 0.3s;
            display: block;
            padding: 8px 10px;
            border-radius: 5px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .faq-sidebar ul li a:hover {
            color: var(--primary-color);
            background-color: var(--secondary-color);
        }
        
        .faq-sidebar ul li a i {
            color: var(--primary-light);
        }
        
        .faq-content {
            flex: 1;
            background: white;
            border-radius: 10px;
            padding: 30px;
            box-shadow: var(--box-shadow);
        }
        
        .faq-section {
            margin-bottom: 40px;
        }
        
        .faq-section h2 {
            color: var(--primary-color);
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid var(--light-gray);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .faq-item {
            margin-bottom: 25px;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 25px;
        }
        
        .faq-question {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 10px;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: var(--primary-dark);
        }
        
        .faq-question::after {
            content: '+';
            font-size: 1.5rem;
            color: var(--primary-color);
        }
        
        .faq-question.active::after {
            content: '-';
        }
        
        .faq-answer {
            display: none;
            padding: 15px;
            background-color: var(--secondary-color);
            border-radius: 8px;
            margin-top: 10px;
            border-left: 4px solid var(--primary-color);
        }
        
        .faq-answer.active {
            display: block;
        }
        
        .faq-answer ul, .faq-answer ol {
            margin-left: 20px;
            margin-bottom: 15px;
        }
        
        .faq-answer li {
            margin-bottom: 8px;
        }
        
        .download-section {
            background-color: var(--secondary-color);
            padding: 20px;
            border-radius: 8px;
            margin: 30px 0;
            border-left: 4px solid var(--accent-color);
        }
        
        .download-section h3 {
            color: var(--primary-dark);
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .download-links {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
        }
        
        .download-link {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 10px 15px;
            background-color: white;
            border-radius: 5px;
            text-decoration: none;
            color: var(--primary-color);
            border: 1px solid var(--border-color);
            transition: all 0.3s;
        }
        
        .download-link:hover {
            background-color: var(--primary-color);
            color: white;
        }
        
        /* Contact Section */
        .contact-section {
            background: linear-gradient(to right, var(--primary-dark), var(--primary-color));
            color: white;
            padding: 50px 0;
            text-align: center;
            margin-top: 50px;
        }
        
        .contact-section h2 {
            margin-bottom: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }
        
        .contact-cards {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            margin-top: 30px;
        }
        
        .contact-card {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 10px;
            padding: 25px;
            box-shadow: var(--box-shadow);
            flex: 1;
            min-width: 250px;
            max-width: 350px;
            backdrop-filter: blur(5px);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }
        
        .contact-card h3 {
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }
        
        .contact-card p {
            margin-bottom: 10px;
        }
        
        /* Footer */
        footer {
            background: var(--primary-dark);
            color: white;
            padding: 40px 0 20px;
        }
        
        .footer-content {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            margin-bottom: 30px;
        }
        
        .footer-section {
            flex: 1;
            min-width: 250px;
            margin-bottom: 30px;
        }
        
        .footer-section h3 {
            margin-bottom: 20px;
            font-size: 1.2rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .footer-section ul {
            list-style: none;
        }
        
        .footer-section ul li {
            margin-bottom: 10px;
        }
        
        .footer-section ul li a {
            color: white;
            text-decoration: none;
            opacity: 0.8;
            transition: opacity 0.3s;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .footer-section ul li a:hover {
            opacity: 1;
            color: var(--accent-color);
        }
        
        .footer-bottom {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.2);
        }
        
        /* Responsive Design */
        @media (max-width: 900px) {
            .faq-container {
                flex-direction: column;
            }
            
            .faq-sidebar {
                position: static;
                margin-bottom: 20px;
            }
            
            .header-content {
                flex-direction: column;
                text-align: center;
                gap: 15px;
            }
            
            nav ul {
                margin-top: 15px;
                justify-content: center;
                flex-wrap: wrap;
                gap: 10px;
            }
            
            nav ul li {
                margin: 0;
            }
        }
        
        @media (max-width: 600px) {
            .hero h1 {
                font-size: 2rem;
            }
            
            .hero p {
                font-size: 1rem;
            }
            
            .contact-cards {
                flex-direction: column;
            }
            
            .download-links {
                flex-direction: column;
            }
        }
        
        .edit-guide {
            background-color: #fff8e1;
            border-left: 4px solid #ffc107;
            padding: 20px;
            border-radius: 8px;
            margin: 30px 0;
        }
        
        .edit-guide h3 {
            color: var(--primary-dark);
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .edit-guide ul {
            margin-left: 20px;
        }
        
        .edit-guide li {
            margin-bottom: 10px;
        }
        
        .edit-guide code {
            background-color: #f5f5f5;
            padding: 2px 5px;
            border-radius: 3px;
            font-family: monospace;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <div class="logo-icon">
                        <img src="https://upload.wikimedia.org/wikipedia/id/thumb/5/53/Logo_Barantin.svg/2050px-Logo_Barantin.svg.png" jsaction="" class="sFlh5c FyHeAf iPVvYb" style="max-width: 750px; height: 75px; margin: 0px; width: 177
                            px;" alt="Berkas:Logo Barantin.svg - Wikipedia bahasa Indonesia ..." jsname="kn3ccd">
                    </div>
                    <div class="logo-text">
                        <div class="logo-main">BADAN KARANTINA INDONESIA</div>
                    </div>
                </div>
                <nav>
                    <ul>
                        <li><a href="https://karantinaindonesia.go.id/"><i class="fas fa-home"></i> Beranda</a></li>
                        <li><a href="https://pkti.org/ikt/?tab=login"><i class="fas fa-list-alt"></i> Layanan</a></li>
                        <li><a href="https://jdih.karantinaindonesia.go.id/"><i class="fas fa-file-alt"></i> Regulasi</a></li>
                        <li><a href="#bagian-bawah"><i class="fas fa-envelope"></i> Kontak</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h1>FAQ Registrasi IKT-TL</h1>
            <p>Temukan jawaban untuk pertanyaan umum seputar registrasi Instalasi Karantina dan Tempat Lain (IKT-TL)</p>
        </div>
    </section>

    <!-- Breadcrumb -->
    <div class="breadcrumb">
        <div class="container">
            <div class="breadcrumb-content">
                <a href="#">Beranda</a>
                <i class="fas fa-chevron-right"></i>
                <a href="#">Layanan</a>
                <i class="fas fa-chevron-right"></i>
                <span>FAQ IKT-TL</span>
            </div>
        </div>
    </div>
        <div class="faq-container">
            <!-- Sidebar -->
            <div class="faq-sidebar">
                <h3><i class="fas fa-list"></i> Daftar Isi</h3>
                <ul>
                    <li><a href="#section1"><i class="fas fa-book"></i> Informasi Umum</a></li>
                    <li><a href="#section2"><i class="fas fa-file-alt"></i> Persyaratan Dokumen</a></li>
                    <li><a href="#section3"><i class="fas fa-laptop"></i> Prosedur Pendaftaran Online</a></li>
                    <li><a href="#section4"><i class="fas fa-tasks"></i> Proses & Status Permohonan</a></li>
                    <li><a href="#section5"><i class="fas fa-money-bill"></i> Biaya & Ketentuan</a></li>
                    <li><a href="#section6"><i class="fas fa-sync-alt"></i> Perpanjangan & Pembaruan</a></li>
                    <li><a href="#section7"><i class="fas fa-headset"></i> Bantuan & Kontak</a></li>
                    <li><a href="#section8"><i class="fas fa-eye"></i> Pengawasan & Sanksi</a></li>
                    <li><a href="#section9"><i class="fas fa-ellipsis-h"></i> Lain-Lain</a></li>
                </ul>
            </div>

            <!-- Main Content -->
            <div class="faq-content">
                <!-- Section 1 -->
                <div class="faq-section" id="section1">
                    <h2><i class="fas fa-book"></i> 1. Informasi Umum</h2>
                    
                    <div class="faq-item">
                        <div class="faq-question">1.1 Apa itu IKT dan TL?</div>
                        <div class="faq-answer">
                            <p>IKT (Instalasi Karantina) dan TL (Tempat Lain) adalah lokasi yang telah memenuhi persyaratan teknis dan administratif untuk melaksanakan kegiatan karantina hewan, tumbuhan, dan ikan, guna mencegah masuk dan tersebarnya hama dan penyakit.</p>
                        </div>
                    </div>
                    
                    <div class="faq-item">
                        <div class="faq-question">1.2 Apa manfaat registrasi IKT/TL?</div>
                        <div class="faq-answer">
                            <ul>
                                <li>Mempercepat dan mempermudah proses pemeriksaan karantina.</li>
                                <li>Meningkatkan daya saing dan kepercayaan dalam perdagangan.</li>
                                <li>Memenuhi kewajiban hukum dan regulasi yang berlaku.</li>
                                <li>Mendapatkan kepastian hukum dan status yang jelas.</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Section 2 -->
                <div class="faq-section" id="section2">
                    <h2><i class="fas fa-file-alt"></i> 2. Persyaratan Dokumen</h2>
                    
                    <div class="faq-item">
                        <div class="faq-question">2.1 Dokumen apa saja yang wajib disiapkan?</div>
                        <div class="faq-answer">
                            <ul>
                                <li>Formulir Permohonan yang telah diisi lengkap dan ditandatangani.</li>
                                <li>Fotokopi Akta Pendirian Perusahaan dan Perubahannya (jika ada) yang telah disahkan.</li>
                                <li>Fotokopi NIB (Nomor Induk Berusaha).</li>
                                <li>Fotokopi NPWP Badan Usaha.</li>
                                <li>Izin Mendirikan Bangunan (IMB) untuk lokasi IKT/TL.</li>
                                <li>Dokumen Lingkungan Hidup (AMDAL atau SPPL).</li>
                                <li>Dokumen Sistem Manajemen Mutu.</li>
                                <li>Denah Lokasi dan Foto Fasilitas (gudang, alat, dll.).</li>
                                <li>Surat Pernyataan kesanggupan memenuhi persyaratan teknis.</li>
                            </ul>
                        </div>
                    </div>
                    
                    <div class="faq-item">
                        <div class="faq-question">2.2 Di mana saya bisa mendapatkan contoh dokumen yang benar?</div>
                        <div class="faq-answer">
                            <p>Contoh dokumen dan template surat pernyataan dapat diunduh pada bagian <strong>Panduan & Template Dokumen</strong> di website kami.</p>
                        </div>
                    </div>
                </div>

                <!-- Section 3 -->
                <div class="faq-section" id="section3">
                    <h2><i class="fas fa-laptop"></i> 3. Prosedur Pendaftaran Online</h2>
                    
                    <div class="faq-item">
                        <div class="faq-question">3.1 Bagaimana langkah-langkah mendaftar secara online?</div>
                        <div class="faq-answer">
                            <ol>
                                <li>Kunjungi website [🔗 iktonline.karantina.pertanian.go.id]</li>
                                <li>Buat akun dengan email dan nomor HP aktif</li>
                                <li>Lengkapi profil perusahaan dan penanggung jawab</li>
                                <li>Unggah semua dokumen persyaratan dalam format PDF/JPG/PNG</li>
                                <li>Submit formulir dan tunggu verifikasi administrasi</li>
                                <li>Jika administrasi lengkap, akan dijadwalkan survei lapangan</li>
                                <li>Jika memenuhi syarat, Surat Keputusan (SK) IKT-TL akan diterbitkan</li>
                            </ol>
                        </div>
                    </div>
                    
                    <div class="faq-item">
                        <div class="faq-question">3.2 Apakah ada panduan visual untuk pendaftaran online?</div>
                        <div class="faq-answer">
                            <p>Ya, kami menyediakan panduan lengkap dalam bentuk:</p>
                            <ul>
                                <li><strong>PDF Guide</strong>: [🔗 Unduh Panduan Textual]</li>
                                <li><strong>Video Tutorial</strong>: [🔗 Tonton Video Tutorial di YouTube]</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Section 4 -->
                <div class="faq-section" id="section4">
                    <h2><i class="fas fa-tasks"></i> 4. Proses & Status Permohonan</h2>
                    
                    <div class="faq-item">
                        <div class="faq-question">4.1 Berapa lama proses dari pengajuan sampai terbit SK?</div>
                        <div class="faq-answer">
                            <ul>
                                <li><strong>Verifikasi Administrasi</strong>: 3-5 hari kerja</li>
                                <li><strong>Verifikasi Lapangan</strong>: 7-14 hari kerja setelah administrasi lengkap</li>
                                <li><strong>Penerbitan SK</strong>: 5-7 hari kerja setelah verifikasi lapangan selesai</li>
                                <li><strong>Total</strong>: Sekitar 20-30 hari kerja (tergantung kelengkapan dan kompleksitas dokumen)</li>
                            </ul>
                        </div>
                    </div>
                    
                    <div class="faq-item">
                        <div class="faq-question">4.2 Bagaimana cara mengecek status permohonan saya?</div>
                        <div class="faq-answer">
                            <p>Login ke akun Anda pada website IKT Online. Status akan diperbarui secara real-time, mulai dari:</p>
                            <ul>
                                <li>Menunggu Verifikasi</li>
                                <li>Dokumen Ditolak (Lihat Alasan)</li>
                                <li>Lolos Verifikasi Administrasi</li>
                                <li>Menunggu Jadwal Survei</li>
                                <li>Proses Survei Lapangan</li>
                                <li>Rekomendasi Diterima/Ditolak</li>
                                <li>SK Terbit (Nomor SK akan tercantum)</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Section 5 -->
                <div class="faq-section" id="section5">
                    <h2><i class="fas fa-money-bill"></i> 5. Biaya & Ketentuan</h2>
                    
                    <div class="faq-item">
                        <div class="faq-question">5.1 Apakah dikenakan biaya registrasi?</div>
                        <div class="faq-answer">
                            <p>Saat ini, <strong>TIDAK ADA biaya</strong> untuk pengajuan permohonan registrasi IKT-TL yang baru.</p>
                        </div>
                    </div>
                    
                    <div class="faq-item">
                        <div class="faq-question">5.2 Apa saja yang menjadi kewajiban setelah IKT/TL terdaftar?</div>
                        <div class="faq-answer">
                            <ul>
                                <li>Mempertahankan pemenuhan semua persyaratan</li>
                                <li>Bersedia dilakukan pengawasan dan audit berkala oleh petugas karantina</li>
                                <li>Melaporkan setiap perubahan yang signifikan terhadap fasilitas atau manajemen</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Section 6 -->
                <div class="faq-section" id="section6">
                    <h2><i class="fas fa-sync-alt"></i> 6. Perpanjangan & Pembaruan</h2>
                    
                    <div class="faq-item">
                        <div class="faq-question">6.1 Kapan dan bagaimana cara perpanjangan?</div>
                        <div class="faq-answer">
                            <p>Ajukan perpanjangan <strong>minimal 3 (tiga) bulan</strong> sebelum masa berlaku habis. Prosedurnya sama dengan pendaftaran baru melalui sistem online. Unggah dokumen yang diperbarui.</p>
                        </div>
                    </div>
                    
                    <div class="faq-item">
                        <div class="faq-question">6.2 Apakah perlu survei lapangan lagi untuk perpanjangan?</div>
                        <div class="faq-answer">
                            <p>Ya, survei lapangan tetap diperlukan untuk memastikan fasilitas masih memenuhi syarat.</p>
                        </div>
                    </div>
                </div>

                <!-- Section 7 -->
                <div class="faq-section" id="section7">
                    <h2><i class="fas fa-headset"></i> 7. Bantuan & Kontak</h2>
                    
                    <div class="faq-item">
                        <div class="faq-question">7.1 Siapa yang bisa saya hubungi untuk konsultasi?</div>
                        <div class="faq-answer">
                            <p>Tim layanan kami siap membantu Anda:</p>
                            <ul>
                                <li><strong>Telepon</strong>: (021) 1234-5678</li>
                                <li><strong>WhatsApp</strong>: +62 812-3456-7890</li>
                                <li><strong>Email</strong>: ikt-tl@karantina.go.id</li>
                                <li><strong>Jam Operasional</strong>: Senin - Jumat, 08.00 - 16.00 WIB</li>
                            </ul>
                        </div>
                    </div>
                    
                    <div class="faq-item">
                        <div class="faq-question">7.2 Apakah ada grup atau forum untuk bertanya?</div>
                        <div class="faq-answer">
                            <p>Ikuti sosial media dan grup Telegram resmi kami untuk informasi terbaru dan tanya jawab:</p>
                            <ul>
                                <li><strong>Telegram</strong>: [🔗 Grup Bantuan IKT-TL]</li>
                                <li><strong>Instagram</strong>: [🔗 @NamaAkunUPT]</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Section 8 -->
                <div class="faq-section" id="section8">
                    <h2><i class="fas fa-eye"></i> 8. Pengawasan & Sanksi</h2>
                    
                    <div class="faq-item">
                        <div class="faq-question">8.1 Apa yang dilakukan dalam pengawasan?</div>
                        <div class="faq-answer">
                            <p>Petugas akan melakukan kunjungan rutin dan insidentil untuk memeriksa:</p>
                            <ul>
                                <li>Kesesuaian kondisi fasilitas dengan yang didaftarkan</li>
                                <li>Penerapan sistem manajemen mutu</li>
                                <li>Kepatuhan terhadap peraturan karantina</li>
                            </ul>
                        </div>
                    </div>
                    
                    <div class="faq-item">
                        <div class="faq-question">8.2 Apa konsekuensi jika melanggar?</div>
                        <div class="faq-answer">
                            <p>Dapat dikenakan sanksi administratif berupa:</p>
                            <ul>
                                <li>Teguran tertulis</li>
                                <li>Pembekuan sementara izin operasional</li>
                                <li>Pencabutan izin (dalam pelanggaran yang berat)</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Section 9 -->
                <div class="faq-section" id="section9">
                    <h2><i class="fas fa-ellipsis-h"></i> 9. Lain-Lain</h2>
                    
                    <div class="faq-item">
                        <div class="faq-question">9.1 Bagaimana jika perusahaan saya menggunakan gudang sewa?</div>
                        <div class="faq-answer">
                            <ul>
                                <li>Gudang sewa <strong>dapat</strong> didaftarkan sebagai IKT/TL</li>
                                <li>Sertakan <strong>pernyataan persetujuan dari pemilik gedung</strong> dan <strong>copy identitas pemilik</strong> sebagai bagian dari dokumen pendukung</li>
                            </ul>
                        </div>
                    </div>
                    
                    <div class="faq-item">
                        <div class="faq-question">9.2 Apakah NIB, NPWP, dan IMB harus atas nama dan alamat yang sama?</div>
                        <div class="faq-answer">
                            <ul>
                                <li><strong>Sangat disarankan</strong> untuk konsistensi data dan memudahkan verifikasi</li>
                                <li>Jika terdapat perbedaan, siapkan <strong>surat penjelasan</strong> yang disahkan yang menerangkan hubungan hukum antara dokumen-dokumen tersebut</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Download Section -->
                <div class="download-section">
                    <h3><i class="fas fa-download"></i> Dokumen dan Template</h3>
                    <div class="download-links">
                        <a href="#" class="download-link">
                            <i class="fas fa-file-pdf"></i> Formulir Permohonan
                        </a>
                        <a href="#" class="download-link">
                            <i class="fas fa-file-word"></i> Template Surat Pernyataan
                        </a>
                        <a href="#" class="download-link">
                            <i class="fas fa-file-alt"></i> Panduan Pengisian Formulir
                        </a>
                        <a href="#" class="download-link">
                            <i class="fas fa-list-check"></i> Checklist Dokumen
                        </a>
                    </div>
                </div>

                <div class="disclaimer">
                    <p><strong>🔔 Disclaimer:</strong> Informasi dalam FAQ ini dapat berubah sewaktu-waktu sesuai dengan peraturan perundang-undangan terbaru. Selalu merujuk pada website resmi Badan Karantina Pertanian untuk informasi paling aktual.</p>
                </div>
            </div>
        </div>
    </div>

    <!-- Contact Section -->
    <section class="contact-section">
        <div class="container">
            <h2><i class="fas fa-headset"></i> Butuh Bantuan Lebih Lanjut?</h2>
            <p>Tim layanan kami siap membantu Anda dari Senin - Jumat, pukul 08.00 - 16.00 WIB.</p>
            <div id="bagian-bawah">
                <!-- Konten yang akan dituju -->
            </div>
                <div class="contact-cards">
                    <div class="contact-card">
                        <h3><i class="fas fa-phone"></i> Telepon</h3>
                        <p>(021) 1234-5678</p>
                        <p>(021) 8765-4321</p>
                    </div>
                
                    <div class="contact-card">
                        <h3><i class="fab fa-whatsapp"></i> WhatsApp</h3>
                        <p>+62 812-3456-7890</p>
                    </div>
                
                    <div class="contact-card">
                        <h3><i class="fas fa-envelope"></i> Email</h3>
                        <p>ikt-tl@karantina.go.id</p>
                        <p>bantuan@karantina.go.id</p>
                    </div>
                </div>
            

        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3><i class="fas fa-link"></i> Tautan Penting</h3>
                    <ul>
                        <li><a href="#"><i class="fas fa-home"></i> Beranda</a></li>
                        <li><a href="#"><i class="fas fa-list-alt"></i> Layanan</a></li>
                        <li><a href="#"><i class="fas fa-file-alt"></i> Regulasi</a></li>
                        <li><a href="#"><i class="fas fa-download"></i> Download</a></li>
                    </ul>
                </div>
                
                <div class="footer-section">
                    <h3><i class="fas fa-map-marker-alt"></i> Kantor Pusat</h3>
                    <ul>
                        <li><i class="fas fa-building"></i> Gedung E Badan Karantina Indonesia</li>
                        <li><i class="fas fa-road"></i> Jln. Harsono RM No. 3</li>
                        <li><i class="fas fa-map"></i> Jakarta Selatan 12550</li>
                        <li><i class="fas fa-globe"></i> Indonesia</li>
                    </ul>
                </div>
            </div>
            
            <div class="footer-bottom">
                <p>&copy; 2023 Badan Karantina Indonesia - Republik Indonesia. Semua Hak Dilindungi.</p>
            </div>
        </div>
    </footer>

    <script>
        // JavaScript untuk fungsi accordion FAQ
        document.querySelectorAll('.faq-question').forEach(question => {
            question.addEventListener('click', () => {
                const answer = question.nextElementSibling;
                const isActive = answer.classList.contains('active');
                
                // Tutup semua jawaban
                document.querySelectorAll('.faq-answer').forEach(ans => {
                    ans.classList.remove('active');
                });
                
                document.querySelectorAll('.faq-question').forEach(q => {
                    q.classList.remove('active');
                });
                
                // Buka jawaban yang diklik jika sebelumnya tertutup
                if (!isActive) {
                    answer.classList.add('active');
                    question.classList.add('active');
                }
            });
        });
        
        // Smooth scroll untuk navigasi sidebar
        document.querySelectorAll('.faq-sidebar a').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                window.scrollTo({
                    top: targetElement.offsetTop - 100,
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
