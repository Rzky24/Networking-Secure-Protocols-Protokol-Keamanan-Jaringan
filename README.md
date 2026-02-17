# Networking-Secure-Protocols-Protokol-Keamanan-Jaringan

Di ruang Protokol Inti Jaringan , kami mempelajari tentang protokol yang digunakan untuk menjelajahi web dan mengakses email, di antara lainnya. Protokol-protokol ini bekerja dengan baik; namun, protokol tersebut tidak dapat melindungi kerahasiaan, integritas, atau keaslian data yang ditransfer. Sederhananya, ketika kita mengatakan bahwa kerahasiaan tidak terlindungi, itu berarti seseorang yang memantau paket data dapat membaca kata sandi atau informasi kartu kredit Anda ketika dikirim melalui HTTP . Demikian pula, mereka dapat mengakses dokumen pribadi Anda ketika dikirim melalui email. Sedangkan untuk tidak melindungi integritas data, itu berarti bahwa pihak lawan dapat mengubah isi data yang ditransfer; dengan kata lain, jika Anda mengotorisasi pembayaran seratus pound, mereka dapat dengan mudah mengubahnya menjadi nilai lain, seperti delapan ratus pound. Keaslian berarti memastikan kita berkomunikasi dengan server yang benar, bukan server palsu. Transaksi online penting berisiko tanpa memastikan kerahasiaan, integritas, dan keaslian.

Transport Layer Security ( TLS ) ditambahkan ke protokol yang sudah ada untuk melindungi kerahasiaan, integritas, dan keaslian komunikasi. Akibatnya, HTTP , POP3 , SMTP , dan IMAP menjadi HTTPS, POP3S, SMTPS, dan IMAPS, di mana huruf "S" yang ditambahkan berarti Secure (Aman). Kita akan meneliti protokol-protokol ini dan manfaat yang kita peroleh dari TLS .

Demikian pula, mengakses sistem dari jarak jauh menggunakan protokol TELNET dianggap tidak aman; Secure Shell ( SSH ) dibuat untuk menyediakan cara yang aman untuk mengakses sistem jarak jauh. Selain itu, SSH adalah protokol yang dapat diperluas yang menawarkan fitur keamanan tambahan untuk protokol lain.


# TLS
Dahulu, Anda hanya membutuhkan alat penangkap paket untuk membaca semua obrolan, email, dan kata sandi pengguna di jaringan Anda. Tidak jarang penyerang mengatur kartu jaringan mereka dalam mode promiscuous, yaitu, menangkap semua paket, termasuk yang tidak ditujukan untuknya. Mereka kemudian akan memeriksa semua tangkapan paket dan mendapatkan kredensial login korban yang tidak curiga. Tidak ada yang dapat dilakukan pengguna untuk mencegah kata sandi login mereka dikirim dalam bentuk teks biasa. Saat ini, sudah jarang ditemukan layanan yang mengirimkan kredensial login dalam bentuk teks biasa.

Pada awal tahun 1990-an, Netscape Communications menyadari kebutuhan akan komunikasi yang aman di World Wide Web. Mereka akhirnya mengembangkan SSL (Secure Sockets Layer) dan merilis SSL 2.0 pada tahun 1995 sebagai versi publik pertama. Pada tahun 1999 , Internet Engineering Task Force ( IETF ) mengembangkan TLS (Transport Layer Security). Meskipun sangat mirip, TLS 1.0 merupakan peningkatan dari SSL 3.0 dan menawarkan berbagai peningkatan keamanan. Pada tahun 2018 , TLS mengalami perombakan signifikan pada protokolnya dan TLS 1.3 dirilis. Tujuannya bukanlah untuk mengingat tanggal pastinya, tetapi untuk menyadari jumlah pekerjaan dan waktu yang dicurahkan untuk mengembangkan versi TLS saat ini , yaitu TLS 1.3. Selama lebih dari dua dekade, ada banyak hal yang dapat dipelajari dan ditingkatkan di setiap versinya.

Seperti SSL, pendahulunya, TLS adalah protokol kriptografi yang beroperasi pada lapisan transport model OSI. Protokol ini memungkinkan komunikasi yang aman antara klien dan server melalui jaringan yang tidak aman. Yang dimaksud dengan aman di sini adalah kerahasiaan dan integritas; TLS memastikan bahwa tidak ada seorang pun yang dapat membaca atau memodifikasi data yang dipertukarkan. Luangkan waktu sejenak untuk membayangkan bagaimana rasanya berbelanja online, melakukan perbankan online, atau bahkan mengirim pesan dan email online tanpa dapat menjamin kerahasiaan dan integritas paket jaringan. Tanpa TLS , kita tidak akan dapat menggunakan internet untuk banyak aplikasi yang kini menjadi bagian dari rutinitas harian kita.

Saat ini, puluhan protokol telah menerima peningkatan keamanan hanya dengan menambahkan TLS . Contohnya termasuk HTTP , DNS , MQTT, dan SIP, yang telah menjadi HTTPS, DoT ( DNS over TLS ), MQTTS, dan SIPS, di mana tambahan "S" berarti Aman karena penggunaan SSL/ TLS . Dalam tugas-tugas berikut, kita akan membahas HTTPS, SMTPS, POP3S, dan IMAPS.

Latar Belakang Teknis
Kami tidak akan membahas proses jabat tangan TLS ; namun, jika Anda penasaran, Anda dapat memeriksa ruang Protokol Keamanan Jaringan . Kami akan memberikan gambaran umum tentang bagaimana TLS diatur dan digunakan.

Langkah pertama bagi setiap server (atau klien) yang perlu mengidentifikasi dirinya adalah mendapatkan sertifikat TLS yang ditandatangani . Umumnya, administrator server membuat Permintaan Penandatanganan Sertifikat (CSR) dan mengirimkannya ke Otoritas Sertifikat ( CA ); CA memverifikasi CSR dan menerbitkan sertifikat digital. Setelah sertifikat (yang ditandatangani) diterima, sertifikat tersebut dapat digunakan untuk mengidentifikasi server (atau klien) kepada pihak lain, yang dapat mengkonfirmasi keabsahan tanda tangan tersebut. Agar host dapat mengkonfirmasi keabsahan sertifikat yang ditandatangani, sertifikat dari otoritas penandatangan perlu diinstal pada host tersebut. Di dunia non-digital, ini mirip dengan mengenali stempel dari berbagai otoritas. Tangkapan layar di bawah ini menunjukkan otoritas tepercaya yang diinstal di peramban web.

<img width="842" height="584" alt="image" src="https://github.com/user-attachments/assets/2d88ef72-8703-43fc-92b0-16a749dbca4c" />

Secara umum, mendapatkan sertifikat yang ditandatangani memerlukan biaya tahunan. Namun, Let's Encrypt memungkinkan Anda untuk mendapatkan sertifikat yang ditandatangani secara gratis.

Terakhir, perlu disebutkan bahwa beberapa pengguna memilih untuk membuat sertifikat yang ditandatangani sendiri. Sertifikat yang ditandatangani sendiri tidak dapat membuktikan keaslian server karena tidak ada pihak ketiga yang mengkonfirmasinya.

Jawablah pertanyaan-pertanyaan di bawah ini.
What is the protocol name that TLS upgraded and built upon?

SSL

Which type of certificates should not be used to confirm the authenticity of a server?

self-signed certificate

# HTTP

Seperti yang telah kita pelajari di ruang Protokol Inti Jaringan , HTTP bergantung pada TCP dan menggunakan port 80 secara default. Kita juga melihat bagaimana semua lalu lintas HTTP dikirim dalam bentuk teks biasa sehingga siapa pun dapat mencegat dan memantaunya. Tangkapan layar di bawah ini berasal dari ruangan sebelumnya, dan memberikan gambaran yang jelas tentang bagaimana musuh dapat dengan mudah membaca semua lalu lintas yang dipertukarkan antara klien dan server.

<img width="1404" height="1117" alt="image" src="https://github.com/user-attachments/assets/86f0216f-373c-4ebf-b864-8896e2f99059" />

Mari kita luangkan waktu sejenak untuk meninjau langkah-langkah paling umum sebelum browser web dapat meminta halaman melalui HTTP . Setelah menyelesaikan nama domain ke alamat IP, klien akan melakukan dua langkah berikut:

Lakukan jabat tangan tiga arah TCP dengan server target.
Berkomunikasi menggunakan protokol HTTP ; misalnya, mengirimkan permintaan HTTP , sepertiGET / HTTP/1.1
Dua langkah yang dijelaskan di atas ditampilkan pada jendela di bawah ini. Tiga paket untuk jabat tangan TCP (ditandai dengan 1) mendahului paket HTTPGET pertama di dalamnya. Komunikasi HTTP ditandai dengan 2. Tiga paket terakhir yang ditampilkan adalah untuk penghentian koneksi TCP dan ditandai dengan 3.

<img width="1233" height="780" alt="image" src="https://github.com/user-attachments/assets/b001d221-0cdd-41df-9bcd-9ff60d004f05" />

HTTP melalui TLS

HTTPS adalah singkatan dari Hypertext Transfer Protocol Secure. Pada dasarnya, ini adalah HTTP yang dialirkan melalui TLS. Oleh karena itu, meminta halaman melalui HTTPS akan memerlukan tiga langkah berikut (setelah menyelesaikan nama domain):

Lakukan jabat tangan tiga arah TCP dengan server target.
Buat sesi TLS
Berkomunikasi menggunakan protokol HTTP; misalnya, mengirimkan permintaan HTTP, sepertiGET / HTTP/1.1
Tangkapan layar di bawah menunjukkan bahwa sesi TCP dibuat dalam tiga paket pertama, yang ditandai dengan 1. Kemudian, beberapa paket dipertukarkan untuk menegosiasikan protokol TLS, yang ditandai dengan 2. 1dan 2adalah  tempat  negosiasi dan pembentukan TLS berlangsung  .

Terakhir, data aplikasi HTTP dipertukarkan, ditandai dengan 3. Melihat tangkapan layar Wireshark, kita melihat bahwa tertulis "Data Aplikasi" karena tidak ada cara untuk mengetahui apakah itu memang HTTP atau protokol lain yang dikirim melalui port 443.

<img width="1060" height="800" alt="image" src="https://github.com/user-attachments/assets/4918db72-210e-4edb-9b83-6adf2627d04e" />

Seperti yang diharapkan, jika seseorang mencoba mengikuti aliran paket dan menggabungkan semua isinya, mereka hanya akan mendapatkan data yang tidak jelas, seperti yang ditunjukkan pada tangkapan layar di bawah ini. Lalu lintas yang dipertukarkan dienkripsi; yang berwarna merah dikirim oleh klien, dan yang berwarna biru dikirim oleh server. Tidak ada cara untuk mengetahui isinya tanpa memperoleh kunci enkripsi.

<img width="1401" height="1116" alt="image" src="https://github.com/user-attachments/assets/b7103d72-5118-4131-8f9f-8f5ba4144782" />

Mendapatkan Kunci Enkripsi

Menambahkan TLS ke HTTP menyebabkan semua paket dienkripsi. Kita tidak lagi dapat melihat isi paket yang dipertukarkan kecuali kita mendapatkan akses ke kunci privat. Meskipun tidak mungkin kita memiliki akses ke kunci yang digunakan untuk enkripsi dalam sesi TLS , kami mengulangi tangkapan layar di atas setelah memberikan kunci dekripsi ke Wireshark. Jabat tangan TCP dan TLS tidak berubah; perbedaan utama dimulai dengan protokol HTTP yang ditandai dengan angka 3. Misalnya, kita dapat melihat ketika klien mengeluarkan GET

<img width="1060" height="800" alt="image" src="https://github.com/user-attachments/assets/f3522c35-3bef-41da-afe1-0c460e524523" />
Jika Anda ingin melihat data yang dipertukarkan, sekaranglah kesempatan Anda! Ini masih berupa lalu lintas HTTP biasa yang tersembunyi dari pengawasan pihak berwenang.
<img width="1401" height="1116" alt="image" src="https://github.com/user-attachments/assets/3a787d79-85f8-4593-971f-c9816b2f6480" />

Intinya adalah TLS menawarkan keamanan untuk HTTP tanpa memerlukan perubahan apa pun pada protokol lapisan bawah atau atas. Dengan kata lain, TCP dan IP tidak dimodifikasi, sementara HTTP dikirim melalui TLS seperti halnya dikirim melalui TCP .

Jawablah pertanyaan-pertanyaan di bawah ini.
Berapa banyak paket yang dibutuhkan oleh negosiasi dan pembentukan TLS dalam tangkapan layar HTTPS Wireshark di atas?

8

Jawaban yang Benar

Berapakah nomor paket yang berisi informasi tersebut GET /loginsaat mengakses situs web melalui HTTPS?

10


# SMTPS,POP3S,DAN IMAP
Menambahkan TLS ke SMTP , POP3 , dan IMAP tidak berbeda dengan menambahkan TLS ke HTTP . Sama seperti HTTP yang ditambahkan huruf S untuk Secure dan menjadi HTTPS, SMTP , POP3 , dan IMAP masing-masing menjadi SMTPS, POP3S, dan IMAPS. Menggunakan protokol-protokol ini melalui TLS tidak berbeda dengan menggunakan HTTP melalui TLS ; oleh karena itu, hampir semua poin dari pembahasan HTTPS berlaku untuk protokol-protokol ini.

Versi yang tidak aman menggunakan nomor port TCP default yang ditunjukkan pada tabel di bawah ini:

Protokol	Nomor Port Default
HTTP	80
SMTP	25
POP3	110
IMAP	143
Versi yang aman, yaitu melalui TLS , secara default menggunakan nomor port TCP berikut :

Protokol	Nomor Port Default
HTTPS	443
SMTPS	465 dan 587
POP3S	995
IMAPS	993
TLS dapat ditambahkan ke banyak protokol lain; alasan dan keuntungannya akan serupa.

Jawablah pertanyaan-pertanyaan di bawah ini.
Jika Anda menangkap lalu lintas jaringan, di antara protokol berikut ini, manakah yang dapat Anda gunakan untuk mengekstrak kredensial login: SMTPS, POP3S, atau IMAP?

IMAP

Jawaban yang Benar

# SSH
Kami telah menggunakan protokol TELNET di ruang Konsep Jaringan . Meskipun sangat nyaman untuk masuk dan mengelola sistem jarak jauh, protokol ini berisiko ketika semua lalu lintas dikirim dalam bentuk teks biasa. Sangat mudah bagi siapa pun yang memantau lalu lintas jaringan untuk mendapatkan kredensial login Anda setelah Anda menggunakannya telnet. Masalah ini membutuhkan solusi. Tatu Ylönen mengembangkan protokol Secure Shell (SSH) dan merilis SSH-1 pada tahun 1995 sebagai perangkat lunak gratis. (Menariknya, itu adalah tahun yang sama ketika Netscape Communications merilis protokol SSL 2.0.) Versi yang lebih aman, SSH-2, didefinisikan pada tahun 1996. Pada tahun 1999 , pengembang OpenBSD merilis OpenSSH, implementasi SSH sumber terbuka. Saat ini, ketika Anda menggunakan klien SSH, kemungkinan besar klien tersebut didasarkan pada pustaka dan kode sumber OpenSSH.

OpenSSH menawarkan beberapa manfaat. Berikut beberapa poin pentingnya:

Autentikasi aman : Selain autentikasi berbasis kata sandi, SSH mendukung autentikasi kunci publik dan autentikasi dua faktor.
Kerahasiaan : OpenSSH menyediakan enkripsi ujung-ke-ujung, melindungi dari penyadapan. Selain itu, OpenSSH memberi tahu Anda tentang kunci server baru untuk melindungi dari serangan man-in-the-middle.
Integritas : Selain melindungi kerahasiaan data yang dipertukarkan, kriptografi juga melindungi integritas lalu lintas data.
Tunneling : SSH dapat membuat "terowongan" yang aman untuk mengarahkan protokol lain melalui SSH. Pengaturan ini menghasilkan koneksi seperti VPN.
Penerusan X11 : Jika Anda terhubung ke sistem mirip Unix dengan antarmuka pengguna grafis, SSH memungkinkan Anda menggunakan aplikasi grafis melalui jaringan.
Anda dapat menjalankan perintah ssh username@hostnameuntuk terhubung ke server SSH . Jika nama pengguna sama dengan nama pengguna yang Anda gunakan saat login, Anda hanya perlu memasukkan ssh hostnameperintah tersebut. Kemudian, Anda akan diminta memasukkan kata sandi; namun, jika otentikasi kunci publik digunakan, Anda akan langsung login.

Tangkapan layar di bawah ini menunjukkan contoh menjalankan Wireshark pada sistem Kali Linux jarak jauh. Argumen tersebut -Xdiperlukan untuk mendukung menjalankan antarmuka grafis, misalnya, ssh 192.168.124.148 -X. (Sistem lokal perlu memiliki sistem grafis yang sesuai yang terpasang.)

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/97eee85c-07e3-418e-b32a-5d37671712a4" />

# SFTP dan FTPS

Lihat Situs
SFTP adalah singkatan dari SSH File Transfer Protocol dan memungkinkan transfer file yang aman. Ini adalah bagian dari rangkaian protokol SSH dan menggunakan nomor port yang sama, yaitu 22. Jika diaktifkan dalam konfigurasi server OpenSSH, Anda dapat terhubung menggunakan perintah seperti `sfp` sftp username@hostname. Setelah masuk, Anda dapat mengeluarkan perintah seperti ` sfp download` get filenamedan put filename`sfp upload` untuk mengunduh dan mengunggah file. Secara umum, perintah SFTP mirip dengan perintah Unix dan dapat berbeda dari perintah FTP .

SFTP tidak boleh disamakan dengan FTPS. Anda benar jika mengira FTPS adalah singkatan dari File Transfer Protocol Secure. Bagaimana FTPS diamankan? Ya, Anda benar memperkirakan bahwa FTPS diamankan menggunakan TLS , sama seperti HTTPS. Sementara FTP menggunakan port 21, FTPS biasanya menggunakan port 990. FTPS memerlukan pengaturan sertifikat, dan bisa jadi sulit untuk diizinkan melalui firewall yang ketat karena menggunakan koneksi terpisah untuk kontrol dan transfer data.

Menyiapkan server SFTP semudah mengaktifkan opsi di dalam server OpenSSH. Seperti HTTPS, SMTPS, POP3S, IMAPS, dan protokol lain yang mengandalkan TLS untuk keamanan, FTPS memerlukan sertifikat TLS yang tepat agar dapat berjalan dengan aman.

# VPN
Pertimbangkan sebuah perusahaan dengan kantor-kantor di berbagai lokasi geografis. Dapatkah perusahaan ini menghubungkan semua kantor dan lokasi cabangnya ke kantor pusat sehingga setiap perangkat dapat mengakses sumber daya bersama seolah-olah berada di kantor pusat secara fisik? Jawabannya adalah ya; terlebih lagi, solusi yang paling ekonomis adalah dengan membangun jaringan pribadi virtual ( VPN ) menggunakan infrastruktur internet. Fokus di sini adalah pada huruf V untuk Virtual dalam VPN .

Saat internet dirancang, rangkaian protokol TCP /IP berfokus pada pengiriman paket. Misalnya, jika router mengalami gangguan, protokol routing dapat beradaptasi dan memilih rute yang berbeda untuk mengirim paket. Jika sebuah paket tidak diakui, TCP memiliki mekanisme bawaan untuk mendeteksi situasi ini dan mengirim ulang. Namun, tidak ada mekanisme yang memastikan bahwa semua data yang keluar atau masuk ke komputer terlindungi dari pengungkapan dan perubahan. Solusi populer adalah pengaturan koneksi VPN . Fokus di sini adalah pada huruf P untuk Private dalam VPN .

Hampir semua perusahaan membutuhkan pertukaran informasi "pribadi" di jaringan virtual mereka. Jadi, VPN menyediakan solusi yang sangat nyaman dan relatif murah. Persyaratan utamanya adalah konektivitas internet serta server dan klien VPN .

Diagram jaringan di bawah ini menunjukkan contoh perusahaan dengan dua cabang jarak jauh yang terhubung ke cabang utama. Klien VPN di cabang jarak jauh diharapkan terhubung ke server VPN di cabang utama. Dalam hal ini, klien VPN akan mengenkripsi lalu lintas dan meneruskannya ke cabang utama melalui terowongan VPN yang telah dibuat (ditunjukkan dengan warna biru). Lalu lintas VPN dibatasi pada garis biru; garis hijau akan membawa lalu lintas VPN yang telah didekripsi 

<img width="2580" height="1760" alt="image" src="https://github.com/user-attachments/assets/1ab76214-c339-4a40-a16a-1d05e2aaacc1" />

Setelah terowongan VPN dibuat, semua lalu lintas internet kita biasanya akan dialihkan melalui koneksi VPN , yaitu melalui terowongan VPN . Akibatnya, ketika kita mencoba mengakses layanan internet atau aplikasi web, mereka tidak akan melihat alamat IP publik kita, melainkan alamat IP server VPN . Inilah mengapa beberapa pengguna internet terhubung melalui VPN untuk menghindari pembatasan geografis. Selain itu, ISP lokal hanya akan melihat lalu lintas terenkripsi, yang membatasi kemampuannya untuk menyensor akses internet.

Dengan kata lain, jika pengguna terhubung ke server VPN di Jepang, mereka akan dianggap oleh server yang mereka akses seolah-olah berada di Jepang. Server-server ini akan menyesuaikan pengalaman mereka sesuai dengan hal tersebut, seperti mengarahkan mereka ke versi layanan berbahasa Jepang. Tangkapan layar di bawah ini menunjukkan halaman Pencarian Google setelah terhubung ke server VPN di Jepang.


<img width="1920" height="661" alt="image" src="https://github.com/user-attachments/assets/76f293f9-c2fd-490f-92f2-489c0063e146" />

Terakhir, meskipun dalam banyak skenario, seseorang akan membuat koneksi VPN untuk mengarahkan semua lalu lintas melalui terowongan VPN , beberapa koneksi VPN tidak melakukan hal ini. Server VPN mungkin dikonfigurasi untuk memberi Anda akses ke jaringan pribadi tetapi tidak untuk mengarahkan lalu lintas Anda. Selain itu, beberapa server VPN membocorkan alamat IP asli Anda, meskipun mereka diharapkan untuk mengarahkan semua lalu lintas Anda melalui VPN . Tergantung pada alasan Anda menggunakan koneksi VPN , Anda mungkin perlu menjalankan beberapa pengujian lagi, seperti pengujian kebocoran DNS .

Terakhir, beberapa negara menganggap penggunaan VPN ilegal dan bahkan dapat dihukum. Harap periksa hukum dan peraturan setempat sebelum menggunakan VPN, terutama saat bepergian.

Jawablah pertanyaan-pertanyaan di bawah ini.
Apa yang akan Anda gunakan untuk menghubungkan berbagai lokasi perusahaan sehingga pengguna di kantor cabang terpencil dapat mengakses sumber daya yang berada di kantor pusat?

VPN

Jawaban yang Benar

Catatan Penutup
Di ruangan ini, kami membahas tiga pendekatan utama untuk mengamankan lalu lintas jaringan.

Pendekatan pertama adalah menggunakan TLS , yang menyediakan cara mudah untuk mengamankan banyak protokol, seperti HTTP , SMTP , dan POP3 . Protokol yang diamankan dengan TLS biasanya mendapatkan tambahan huruf S, singkatan dari Secure (Aman) , pada namanya, seperti HTTPS, SMTPS, dan POP3S.

Pendekatan kedua untuk mengamankan lalu lintas jaringan adalah dengan menggunakan SSH . Meskipun SSH terutama digunakan untuk akses jarak jauh, SSH juga dapat mentransfer file dengan aman dan membuat terowongan yang aman. Membuat terowongan SSH adalah pilihan yang tepat jika Anda ingin meneruskan lalu lintas protokol teks biasa, seperti VNC.

Pendekatan terakhir yang telah kita bahas untuk mengamankan lalu lintas jaringan adalah menggunakan koneksi VPN . Koneksi VPN biasanya merupakan pilihan yang tepat untuk menghubungkan dua cabang perusahaan.
