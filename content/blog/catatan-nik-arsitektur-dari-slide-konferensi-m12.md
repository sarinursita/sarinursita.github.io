---
title: "Catatan Nik: Slide Deck Konferensi Tech dan Fantasi Arsitektur Tanpa Biaya di Lantai 28"
subtitle: "Gue duduk di rapat lantai 28 waktu Vina memutar slide penuh janji microservices, dan baru sadar nggak ada satu baris pun tentang kualitas yang rela dia korbankan."
type: "blog"
date: "2026-12-23T05:00:00+07:00"
draft: "true"
ws_chat: 1836
ws_msg: 22341
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "software-design", "keputusan-arsitektural", "catatan-nik"]
summary: "Materi Software Design pertemuan 12 soal prinsip, kualitas desain, keputusan arsitektural, architectural views, dan patterns. Vina memutar slide dari konferensi cloud: microservices, repository pattern, performance, security, availability, maintainability sekaligus. Aris disuruh menulis dokumen desain dari slide itu, padahal dokumen keputusan proyek terdahulu nggak pernah ada karena semuanya tumbuh di kepala satu orang yang sudah resign. Sesi 12 gue pakai buat memisahkan pemodelan dari desain, dan menguji tiap keputusan pakai satu pertanyaan: apa yang dikorbankan."
hook: "Di layar proyektor lantai 28 ada empat kata yang bikin dahi gue berkerut: maximum performance, top-tier security, high availability, effortless maintainability. Semuanya sekaligus, tanpa satu baris pun soal harga."
---

"Ini rancangan baru yang bakal kita jual ke klien kuartal depan, Nik. Sudah pakai *microservices* dan *repository pattern*, seratus persen *modern*," kata Vina sambil mengetukkan jemarinya di atas meja kaca ruang rapat lantai 28 SCBD.

Gue memandangi slide presentasi nomor dua belas yang diproyeksikan ke dinding. Di layar proyektor berukuran dua meter itu, terpampang diagram berkotak-kotak tebal dengan garis panah berantakan yang saling silang. Di bawah diagram itu, ada empat poin tebal yang bikin dahi gue berkali-kali berkerut: *maximum performance*, *top-tier security*, *high availability*, dan *effortless maintainability*.

Gue menarik napas panjang, merapikan catatan kuliah desain perangkat lunak gue minggu ini di samping cangkir kopi. "Vin, ini slide lo comot dari materi *keynote* konferensi *cloud* yang bulan lalu lo datangi, ya?"

Vina cuma tersenyum manis tanpa dosa, gaya khas *head of sales* kami kalau habis menemukan istilah keren buat jualan. "Ya tinggal kita sesuaikan dikit lah. Aris yang rapikan dokumen pendukungnya."

Aris, yang duduk di sebelah Vina dengan muka pucat dan lingkaran hitam di bawah mata, cuma bisa mengangguk pelan. Pas rapat selesai dan Vina keluar ruangan dengan langkah percaya diri, Aris langsung menggeser laptopnya ke arah gue.

"Mbak Nik, tolongin gue," bisik Aris pasrah. "Gue disuruh bikin dokumen desain teknis dari slide ini. Tapi pas gue tanya alasannya kenapa pakai *microservices* dan *repository*, Vina cuma bilang 'soalnya arsitektur lama kita kelihatan kuno'. Terus pas gue cari dokumen keputusan arsitektur proyek terdahulu, ternyata nggak ada satu lembar pun. Kata anak-anak, semua alasan desain yang lama cuma disimpan di kepalanya Mas Senior yang udah *resign* beberapa bulan lalu."

Gue cuma bisa mengelus dada. Pekan lalu di sesi 11, kita belajar memodelkan sistem yang sudah ada (menggambarkan apa yang nyata lewat *interaction*, *structural*, dan *behavioral model*). Tapi masuk ke sesi 12 ini, dosen gue melempar bom realita: *desain perangkat lunak* itu bukan cuma menggambar kotak dan panah yang kelihatan keren. Pemodelan mendeskripsikan apa yang ada, tapi desain adalah proses memutuskan sistem yang belum ada. Dan yang paling krusial, Sar, setiap keputusan desain itu selalu membawa harga yang harus dibayar.

---

## Janji Manis Tanpa Lembar Tagihan: Saat Kualitas Dianggap Gratis

Gue ajak Aris duduk di meja kerja sudut dekat jendela lantai 28, menjauh dari lalu lalang tim *sales*. Gue buka dokumen draft rancangan sepanjang lima belas halaman yang baru saja dia buat.

"Ris, coba lo liat paragraf ini," tunjuk gue ke halaman tiga. "Lo nulis di sini kalau sistem baru ini bakal punya *performance* tinggi, *security* tingkat tinggi, *availability* sembilan puluh sembilan persen, sekaligus *maintainability* yang sangat mudah. Menurut lo, ada yang aneh nggak?"

Aris menggaruk kepalanya yang nggak gatal. "Kan itu semua *non-functional requirements* yang bagus, Mbak?"

"Bagus di kertas, tapi mustahil kalau lo klaim semuanya maksimal tanpa trade-off," potong gue. 

Di materi kuliah gue, Sommerville menegaskan kalau desain perangkat lunak itu jembatan antara kebutuhan bisnis (*requirements*) dan eksekusi teknis (*implementation*). Tugas utama desainer perangkat lunak ada tiga: melalukan dekomposisi (memecah sistem jadi komponen), menentukan antarmuka (bagaimana komponen saling bicara), dan mengelola kualitas (*quality*). 

Nah, kualitas desain itu bukan soal kata "bagus" atau "jelek", tapi soal atribut nyata yang saling tarik-menarik. Kalau lo kejar *performance* super cepat, lo mungkin harus pakai strategi *caching* agresif atau struktur data yang kompleks, yang dampaknya justru bikin *maintainability* turun karena kodenya jadi lebih rumit. Kalau lo mau *security* super ketat dengan enkripsi berlapis dan otorisasi terpusat di setiap panggilan fungsi, lo harus siap mengorbankan sedikit *performance* dan respons time.

Ketika Vina menjual ide bahwa sistem baru kami bisa menguasai semua kualitas itu secara maksimal tanpa kompromi, dia seolah jualan mobil balap F1 yang bisa dipakai angkut barang pindahan rumah sekaligus irit bensin seperti motor bebek. 

Aris mulai paham. "Berarti pas Vina minta kita pakai *microservices* biar *availability*-nya tinggi, ada harga infrastruktur dan kompleksitas jaringan yang harus dibayar ya, Mbak?"

"Tepat," kata gue. "Tiap pilihan itu ada tagihannya. Kalau dokumen desain lo nggak mencantumkan atribut apa yang lo kurbankan demi mengejar atribut lain, lo bukan lagi bikin rancangan arsitektur, tapi lagi nulis surat permohonan ke keajaiban."

---

## Prinsip yang Cuma Jadi Pajangan Laporan dan Kepala yang Membawa Lari Rahasia

Gue meneruskan membaca bab berikutnya dari dokumen rancangan Aris. Di sana tertulis dengan indah: *"Sistem ini dirancang menggunakan prinsip coupling rendah dan cohesion tinggi untuk menjamin modularitas."*

Gue menghentikan bacaan gue dan menatap Aris. "Ris, lo nulis *coupling* rendah di sini. Coba tunjukkan ke gue satu contoh konkret di kodenya atau di diagram kodenya, kalau struktur penyimpanan data transaksi sewa kita ubah, modul mana aja yang kena imbas?"

Aris diam membisu. Dia membanting tubuhnya ke sandaran kursi. "Jujur ya Mbak, kalau tabel *tenant_lease* di basis data diubah nama kolomnya, modul penagihan, modul laporan valuasi, sama modul helpdesk bakal *break* semua. Kodenya masih saling panggil langsung ke basis data yang sama tanpa lewat *interface*."

Ini dia perangkap klasik yang sering terjadi di tempat kerja kita. Prinsip desain perangkat lunak seperti *abstraction*, *separation of concerns*, *modularitas*, *information hiding*, *cohesion* tinggi, dan *coupling* rendah sering cuma dijadikan mantra hafalan buat memenuhi isi dokumen formalitas. 

Padahal indikator *coupling* rendah itu sangat dingin dan terukur: seberapa banyak berkas yang ikut patah ketika satu perubahan kecil dilakukan di satu tempat? Kalau mengubah format tanggal di modul pembayaran membuat modul penentuan skor penyewa milik Vina ikut crash, artinya *coupling* sistem kita itu setinggi langit, tidak peduli seberapa sering kata "modularitas" ditulis di laporan proyek.

"Yang bikin pusing lagi, Mbak," lanjut Aris dengan nada frustrasi, "di dokumen lama nggak ada catatan *Architectural Design Decisions*. Kenapa dulu pakai arsitektur monolitis berbasis *repository* pusat, kenapa *database*-nya disatuin, nggak ada yang tahu. Keputusannya cuma ada di kepala arsitek terdahulu. Begitu beliau resign beberapa bulan lalu, hilang sudah alasannya. Sekarang kita mau migrasi ke *microservices* cuma berdasarkan asumsi dan slide konferensi."

Gue mengangguk setuju. Keputusan arsitektural (*architectural design decisions*) itu adalah keputusan yang berbiaya mahal jika diubah di kemudian hari. Keputusan ini mencakup pemilihan gaya arsitektur, strategi distribusi layanan, dekomposisi modul, hingga pilihan antarmuka. 

Kalau desainer sistem tidak mencatat *mengapa* sebuah gaya dipilih dan *alternatif apa* yang pernah ditolak beserta alasannya, maka tim yang datang belakangan akan terjebak dalam dua lubang: mengulang kesalahan yang sama, atau mengubah arsitektur secara drastis hanya karena tergiur tren teknologi terbaru tanpa paham batasan masalah yang sebenarnya.

---

## Diagram Kelas untuk Tim Infrastruktur: Saat View dan Pattern Bercampur Aduik

Sekitar jam dua siang, Aris mengajak gue ke ruangan tim infrastruktur di ujung lantai 28. Di sana, mas-mas tim *devops* sedang memandangi lembaran cetak yang dibawakan Aris dengan wajah bingung.

"Ris, ini lo ngasih gue diagram kelas (*class diagram*) lengkap dengan variabel *private* dan *method* kodenya," kata salah satu anak infra sambil menunjuk kertas A3 di mejanya. "Gue cuma butuh tahu ini aplikasi mau ditaruh di server mana, butuh berapa kontainer, port berapa yang dibuka, dan alur komunikasinya lewat protokol apa. Gue nggak butuh tahu kelas *TenantManager* punya *attribute* apa aja."

Gue cuma bisa menepuk jidat. Aris mencampuradukkan *Architectural Views*.

Dalam materi rancangan arsitektur, sebuah sistem yang kompleks tidak akan pernah bisa dijelaskan hanya dengan satu sudut pandang (*view*). Konsep *4+1 Architectural View Model* membagi sudut pandang ini dengan sangat rapi sesuai kebutuhan pemangku kepentingan:

1. **Logical View**: Menunjukkan dekomposisi sistem dalam bentuk kelas, objek, atau komponen (dibaca oleh pengembang dan desainer kode).
2. **Process View**: Menunjukkan proses yang berjalan saat runtime, konkurensi, dan komunikasi antar-proses (dibaca oleh arsitek dan tim performa).
3. **Development View**: Menunjukkan struktur berkas kode, paket, dan dependensi *repository* (dibaca oleh pemrogram dan manajer rilis).
4. **Physical View**: Menunjukkan pemetaan komponen perangkat lunak ke mesin fisik, server *cloud*, atau jaringan (dibaca oleh tim infrastruktur dan operator).
5. **Scenario (+1 View)**: Menggunakan kasus penggunaan (*use case*) nyata untuk membuktikan bahwa keempat *view* di atas bekerja secara harmonis.

Aris menyodorkan *Logical View* kepada tim yang membutuhkan *Physical View*. Akibatnya, terjadi salah paham yang bikin koordinasi proyek mandek berhari-hari.

Hal yang sama terjadi pada pemilihan *Architectural Pattern*. Di slide Vina, tercantum penggunaan *Repository Pattern* sekaligus *Microservices Pattern*. Padahal, *Repository Pattern* berorientasi pada penyimpanan data pusat yang diakses bersama oleh banyak komponen, sementara *Microservices* menuntut tiap layanan memiliki batasan data yang mandiri (*database-per-service*). Menggabungkan keduanya tanpa alur jembatan yang jelas hanya akan menciptakan monster arsitektur: sistem yang didistribusikan lewat jaringan, tapi tetap tergantung pada satu basis data tunggal yang rentan jadi *single point of failure*.

"Jadi, Ris," kata gue sambil mengajak Aris kembali ke meja kerja kami, "sebelum lo turuti kemauan Vina buat bikin slide susulan ke direksi, rapikan dulu dokumen desain ini. Kita pakai kerangka yang bener. Jangan sebut pola arsitektur cuma karena kelihatannya modern."

---

## Catatan buat Bahan Diskusi Tesis Lo

Sar, melihat drama slide konferensi Vina dan kebingungan Aris di lantai 28 hari ini, gue makin sadar kalau materi desain perangkat lunak sesi 12 ini adalah jawaban dari bolongnya Bab 3 di draft proposal tesis kita minggu lalu. 

Selama ini kita sering terjebak langsung menulis alat dan *framework* yang mau kita pakai di metodologi, tanpa pernah mendokumentasikan keputusan arsitekturalnya secara formal. Penguji tesis kita pasti bakal mengejar bagian itu kalau kita nggak bersiap dari sekarang.

Buat memperdalam pemahaman kita dan melatih kemampuan analisis lo (sekalian membantu gue memberikan opsi solusi yang masuk akal buat Aris dan Vina besok pagi), gue punya beberapa *food for thought* yang perlu kita bedah bareng:

1. Di kantor gue, Vina menuntut sistem baru memiliki *availability* 99,9% sekaligus *maintainability* yang tinggi dengan memecah monolitis menjadi *microservices*, tetapi tim gue cuma terdiri dari tiga orang pengembang. Kalau dilihat dari sudut pandang *Architectural Design Decisions* dan harga yang harus dibayar (*trade-off*), apakah keputusan memecah sistem ini sudah tepat? Kualitas mana yang sebenarnya paling terancam dikurbankan dalam situasi ini?
2. Aris menyodorkan *class diagram* (bagian dari *logical view*) kepada tim infrastruktur yang membutuhkan informasi *deployment* (*physical view*). Bagaimana dampak kegagalan pemisahan *architectural views* ini terhadap estimasi risiko keamanan (*security*) dan kendala performa (*performance*) saat aplikasi diserahkan ke lingkungan produksi?
3. Sebuah prinsip desain menyatakan bahwa *coupling* harus rendah dan *cohesion* harus tinggi. Namun dalam praktiknya, tim Vina sering kali mencampur logika bisnis penentuan harga sewa properti ke dalam modul tampilan antarmuka (*UI*) demi mengejar tenggat waktu rilis fitur baru. Analisis bagaimana pelanggaran terhadap prinsip *separation of concerns* ini akan berdampak pada biaya evolusi perangkat lunak (*software evolution cost*) di masa depan!

Gue mau balik ke berkas rancangan Aris dulu sebentar sebelum menutup laptop dan bersiap pulang ke Bogor.

---

Gue merapikan sisa catatan di atas meja, memasukkan kabel pengisi daya ke dalam tas, lalu menutup layar laptop perlahan saat lampu utama area kerja lantai 28 mulai dimatikan petugas kebersihan.

Titip doa semoga kereta jam sembilan nggak telat.

Nik
