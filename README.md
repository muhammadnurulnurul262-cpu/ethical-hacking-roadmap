# ethical-hacking-roadmap
A visual and educational roadmap that outlines the essential steps to become an ethical hacker. Built using pure HTML and CSS with an accessible, cyberpunk-inspired interface.


<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Langkah-Langkah Menjadi Hacker Etis</title>
    <style>
        :root {
            --bg-color: #0d0d0d;
            --container-bg: rgba(0, 0, 0, 0.8);
            --text-color: #00ff00;
            --desc-color: #e0e0e0; /* Ditingkatkan untuk kontras */
            --border-color: #00ff00;
            --glow: 0 0 10px rgba(0, 255, 0, 0.3); /* Dikurangi intensitas glow */
        }
        body {
            font-family: 'Courier New', monospace;
            margin: 20px;
            background: linear-gradient(135deg, var(--bg-color) 0%, #1a1a1a 100%);
            color: var(--text-color);
        }
        .container {
            max-width: 900px;
            margin: auto;
            text-align: center;
            border: 2px solid var(--border-color);
            border-radius: 15px;
            padding: 20px;
            background-color: var(--container-bg);
            box-shadow: var(--glow);
        }
        .steps {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        .step {
            background: linear-gradient(135deg, #2e2e2e 0%, #4a4a4a 100%);
            border: 2px solid var(--border-color);
            border-radius: 10px;
            padding: 20px;
            margin: 15px 0;
            width: 100%;
            max-width: 300px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.5);
            color: var(--text-color);
        }
        .step.even {
            background: linear-gradient(135deg, #1e1e1e 0%, #3a3a3a 100%);
        }
        .icon {
            font-size: 2rem; /* Responsif dengan rem */
            margin-bottom: 10px;
        }
        .arrow {
            font-size: 24px;
            color: var(--text-color);
            margin: 10px 0;
            text-shadow: var(--glow);
        }
        .title {
            font-size: 28px;
            color: var(--text-color);
            margin-bottom: 20px;
            text-shadow: var(--glow);
        }
        .description {
            font-size: 16px; /* Ditingkatkan untuk readability */
            text-align: left;
            margin-top: 10px;
            line-height: 1.5;
            color: var(--desc-color);
        }
        /* Responsivitas untuk mobile */
        @media (max-width: 768px) {
            .steps {
                flex-direction: column;
            }
            .step {
                width: 100%;
                max-width: none;
            }
            .icon {
                font-size: 1.5rem;
            }
            .title {
                font-size: 24px;
            }
        }
    </style>
</head>
<body>
    <section class="container" role="main" aria-labelledby="main-title">
        <header>
            <h1 id="main-title" class="title">Langkah-Langkah Menjadi Hacker Etis</h1>
        </header>
        
        <div class="steps" role="list">
            <div class="step" role="listitem">
                <div class="icon" aria-hidden="true">💻</div>
                <h2>1. Pelajari Dasar Komputer & Jaringan</h2>
                <div class="description">
                    Mulai dengan memahami sistem operasi seperti Linux (Ubuntu), konsep jaringan (TCP/IP, subnetting), dan keamanan dasar (firewall, enkripsi). Isi materi: Buku "Computer Networking: A Top-Down Approach" atau kursus gratis di Khan Academy. Tujuan: Bangun fondasi untuk memahami bagaimana sistem bekerja dan rentan.
                </div>
            </div>
            <div class="arrow" aria-hidden="true">↓</div>
            
            <div class="step even" role="listitem">
                <div class="icon" aria-hidden="true">🐍</div>
                <h2>2. Belajar Bahasa Pemrograman (Python, Bash)</h2>
                <div class="description">
                    Fokus pada Python untuk scripting otomatisasi (misalnya, membuat scanner port), Bash untuk shell scripting, dan dasar JavaScript untuk web hacking. Isi materi: Tutorial di freeCodeCamp atau buku "Automate the Boring Stuff with Python". Tujuan: Buat tools sederhana untuk analisis keamanan tanpa melanggar hukum.
                </div>
            </div>
            <div class="arrow" aria-hidden="true">↓</div>
            
            <div class="step" role="listitem">
                <div class="icon" aria-hidden="true">🎓</div>
                <h2>3. Ikuti Kursus & Dapatkan Sertifikasi (CEH, OSCP)</h2>
                <div class="description">
                    Sertifikasi seperti Certified Ethical Hacker (CEH) dari EC-Council atau Offensive Security Certified Professional (OSCP). Isi materi: Kursus online di Udemy, Cybrary, atau platform resmi. Tujuan: Dapatkan pengetahuan praktis tentang vulnerability assessment, penetration testing, dan etika hacking. <em>Catatan: Pastikan selalu mengikuti kode etik dan hukum lokal saat berlatih atau bekerja.</em>
                </div>
            </div>
            <div class="arrow" aria-hidden="true">↓</div>
            
            <div class="step even" role="listitem">
                <div class="icon" aria-hidden="true">🔒</div>
                <h2>4. Praktik di Lab Legal (CTF, Bug Bounty)</h2>
                <div class="description">
                    Gunakan platform seperti Hack The Box, TryHackMe untuk Capture The Flag (CTF), atau Bug Bounty di HackerOne. Isi materi: Tantangan simulasi hacking etis, seperti menemukan exploit tanpa merusak sistem nyata. Tujuan: Latih keterampilan dalam lingkungan aman dan dapatkan pengalaman nyata.
                </div>
            </div>
            <div class="arrow" aria-hidden="true">↓</div>
            
            <div class="step" role="listitem">
                <div class="icon" aria-hidden="true">💼</div>
                <h2>5. Cari Pekerjaan atau Freelance sebagai Ethical Hacker</h2>
                <div class="description">
                    Terapkan di perusahaan keamanan siber (misalnya, sebagai penetration tester) atau freelance di Upwork. Isi materi: Resume dengan sertifikasi, portofolio dari CTF, dan networking di komunitas seperti OWASP. Tujuan: Berkontribusi pada keamanan dunia maya secara legal dan etis.
                </div>
            </div>
        </div>
    </section>
</body>
</html>
