html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CV - Mas'ud</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: #f4f7f6;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 800px;
            margin: auto;
            background: #fff;
            padding: 30px 40px;
            border-radius: 8px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }
        header {
            text-align: center;
            border-bottom: 2px solid #0056b3;
            padding-bottom: 20px;
            margin-bottom: 25px;
        }
        header h1 {
            margin: 0;
            color: #0056b3;
            font-size: 2.2em;
        }
        header p {
            margin: 5px 0;
            color: #555;
        }
        .contact-info {
            font-size: 0.9em;
            margin-top: 10px;
        }
        .contact-info a {
            color: #0056b3;
            text-decoration: none;
            margin: 0 8px;
        }
        section {
            margin-bottom: 25px;
        }
        h2 {
            color: #0056b3;
            border-bottom: 1px solid #ddd;
            padding-bottom: 5px;
            font-size: 1.3em;
            text-transform: uppercase;
        }
        .item {
            margin-bottom: 15px;
        }
        .item h3 {
            margin: 0;
            font-size: 1.1em;
            color: #222;
        }
        .item .date {
            font-size: 0.85em;
            color: #777;
            font-style: italic;
        }
        ul.skills {
            list-style: none;
            padding: 0;
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }
        ul.skills li {
            background: #e7f1ff;
            color: #0056b3;
            padding: 6px 14px;
            border-radius: 20px;
            font-size: 0.9em;
            font-weight: bold;
        }
        @media (max-width: 600px) {
            .container {
                padding: 20px;
            }
        }
    </style>
</head>
<body>

<div class="container">
    <!-- BAGIAN HEADER / DATA DIRI -->
    <header>
        <h1>MAS'UD</h1>
        <p><strong>[Teknisi Jaringan / Pelajar IT / Web Developer]</strong></p>
        <div class="contact-info">
            <span>📍 [Kota/Alamat, misal: Medan, Sumatera Utara]</span> |
            <span>📱 [0812-XXXX-XXXX]</span> |
            <span>✉️ <a href="mailto:masud@email.com">[masud@email.com]</a></span> |
            <span>💻 <a href="https://github.com" target="_blank">GitHub</a></span>
        </div>
    </header>

    <!-- BAGIAN TENTANG SAYA -->
    <section>
        <h2>Tentang Saya</h2>
        <p>
            Saya adalah pribadi yang tekun, cepat belajar, dan memiliki minat besar di bidang teknologi informasi, khususnya jaringan komputer (MikroTik, konfigurasi Access Point) serta pengembangan web dasar menggunakan HTML dan CSS. Siap berkontribusi secara profesional maupun dalam tim.
        </p>
    </section>

    <!-- BAGIAN PENDIDIKAN -->
    <section>
        <h2>Pendidikan</h2>
        <div class="item">
            <h3>[Nama Sekolah / Kampus, misal: SMK Negeri 1 ... Jurusan TKJ]</h3>
            <span class="date">[Tahun Masuk] – [Tahun Lulus / Sekarang]</span>
            <p>[Keterangan tambahan jika ada, misal: Fokus pada administrasi jaringan dan server.]</p>
        </div>
    </section>

    <!-- BAGIAN PENGALAMAN / PROYEK -->
    <section>
        <h2>Pengalaman & Proyek</h2>
        <div class="item">
            <h3>[Posisi / Nama Proyek, misal: Praktik Kerja Lapangan (PKL) Teknisi Jaringan]</h3>
            <span class="date">[Bulan Tahun] – [Bulan Tahun]</span>
            <ul>
                <li>Melakukan instalasi dan konfigurasi dasar router MikroTik serta Access Point.</li>
                <li>Manajemen bandwidth dan penyaringan perangkat menggunakan MAC Address.</li>
                <li>Membuat halaman profil dan CV berbasis HTML yang di-hosting di GitHub Pages.</li>
            </ul>
        </div>
    </section>

    <!-- BAGIAN KEAHLIAN -->
    <section>
        <h2>Keahlian (Skills)</h2>
        <ul class="skills">
            <li>MikroTik Basic</li>
            <li>Konfigurasi Access Point</li>
            <li>Manajemen MAC Address</li>
            <li>HTML5 & CSS3</li>
            <li>Git & GitHub</li>
            <li>Troubleshooting Jaringan</li>
        </ul>
    </section>
</div>

</body>
</html>