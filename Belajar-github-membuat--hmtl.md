MAC Address (Media Access Control Address) adalah kode identitas fisik yang unik yang ditanamkan secara permanen pada setiap kartu jaringan (network interface card) sebuah perangkat keras. Kode ini berfungsi seperti "nomor KTP" atau "sidik jari" digital agar setiap perangkat (seperti HP, laptop, MikroTik, dan Access Point) dapat dikenali secara spesifik saat berkomunikasi di dalam jaringan lokal.

Format dan Contoh MAC Address

MAC Address terdiri dari 12 digit karakter heksadesimal (menggunakan angka 0–9 dan huruf A–F). Biasanya kode ini ditulis berpasangan dan dipisahkan oleh tanda titik dua (:) atau tanda hubung (-).
• Contoh format: 00:1A:2B:3C:4D:5E atau 00-1A-2B-3C-4D-5E.
• 6 digit pertama (00:1A:2B): Merupakan kode identitas pabrik pembuat perangkat (OUI), misalnya kode khusus milik Apple, Samsung, Intel, atau MikroTik.
• 6 digit terakhir (3C:4D:5E): Merupakan nomor seri unik yang diberikan oleh pabrik untuk membedakan satu unit perangkat dengan unit lainnya.

Fungsi MAC Address dalam Jaringan

Dalam operasional jaringan sehari-hari (terutama saat mengelola MikroTik atau Access Point), MAC Address memiliki beberapa peran penting:
• Identifikasi perangkat lokal. Memastikan paket data dari router terkirim ke perangkat tujuan yang tepat di dalam satu jaringan WiFi atau LAN yang sama.
• Penyaringan akses (MAC Filtering). Digunakan admin jaringan untuk memblokir perangkat asing yang tidak diinginkan atau sebaliknya, hanya mengizinkan perangkat dengan MAC Address terdaftar untuk terhubung ke WiFi.
• Pembagian IP statis (Static DHCP). Memungkinkan router MikroTik memberikan alamat IP yang selalu sama kepada perangkat tertentu setiap kali perangkat tersebut tersambung ke jaringan.
• Koneksi jarak jauh (MAC Telnet / MAC Winbox). Pada perangkat MikroTik, teknisi tetap bisa masuk dan mengonfigurasi router menggunakan MAC Address meskipun perangkat tersebut belum memiliki alamat IP.
