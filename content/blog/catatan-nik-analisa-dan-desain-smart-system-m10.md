---
title: "Catatan Nik: Menelusuri Jejak dari Rapat Bu Retno Sampai ke Skrip Pipeline"
subtitle: "Gue yang harus menjawab klien soal dasar keputusan teknis di sistem kami, padahal laporan analisisnya ada di folder sejak awal dan cuma nggak pernah disambungkan ke dokumen desain."
type: blog
date: 2026-12-07T05:00:00+07:00
draft: true
ws_chat: 1798
ws_msg: 22196
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "analisa-dan-desain-smart-system", "traceability", "catatan-nik"]
summary: "Bu Retno mempertanyakan kenapa definisi sewa bersih di dashboard kami masih memakai logika lama, dan tidak ada satu pun dari kami yang bisa menunjukkan dokumen yang mendasari keputusan itu. Ternyata laporan analisis enam bulan lalu mencatat tiga definisi berbeda dari tiga divisi klien, tapi temuan itu tidak pernah punya rumah di dokumen desain. Gue belajar bahwa traceability bukan formalitas: tanpa matriks yang menghubungkan temuan ke keputusan, satu perubahan definisi bikin tim menebak modul mana yang harus diubah."
hook: "Bu Retno minta satu hal di ujung rapat: tunjukkan dokumen mana yang mendasari keputusan tim teknis mengunci definisi sewa bersih, dan modul mana saja yang kena kalau kolom itu diubah hari ini."
---

Layar iPad gue nyala terus di samping laptop sejak jam sembilan pagi. Di layar monitor utama, panggilan Microsoft Teams tim implementasi bareng klien baru aja selesai, tapi hawa panasnya masih berasa sampai ke meja kerja gue di Bogor. Suara Bu Retno, manajer keuangan dari pihak klien yang biasanya tenang dan hemat kata, barusan naik dua nada pas nunjuk angka realisasi pendapatan sewa di *dashboard* hasil rancangan tim kami.

"Mbak Vina, Mas Aris," kata Bu Retno di sepuluh menit terakhir rapat. "Ini kenapa angka *net effective rent* di modul evaluasi kinerja properti masih memotong biaya servis sebelum pajak pertambahan nilai? Regulasi internal holding kami kan sudah ganti per kuartal kemarin. Rumus dasar sewa bersih kami sekarang sudah bersih dari seluruh amortisasi *fit-out incentives*. Kalau angka ini yang ditarik ke proyeksi valuasi, laporan direksi kami bisa salah total."

Aris, analis junior kita yang ikut masuk di panggilan dari ruang rapat lantai 28 SCBD, langsung terdiam. Dari kamera ruang rapat kantor, gue bisa lihat Aris buru-buru buka belasan *tab* dokumen di laptopnya: mulai dari berkas analisis kebutuhan awal waktu kita kick-off enam bulan lalu, notula wawancara bareng Mas Danu, sampai skrip Python yang dipakai buat *data ingestion*. Vina mencoba pasang badan dengan senyum andalannya di kamera, bilang kalau sistem kita fleksibel dan tim teknis bisa segera melakukan penyesuaian parameter. Tapi Bu Retno nggak bisa dialihkan dengan senyum manis konsultan. Dia cuma minta satu hal: tunjukkan dokumen mana yang mendasari keputusan tim teknis kita mengunci definisi sewa bersih dengan logika lama itu, dan kalau kolom itu diubah hari ini, modul mana saja yang bakal kena imbasnya.

Nggak ada satu pun dari kami yang bisa jawab dalam hitungan detik. Ruang rapat mendadak hening, cuma terdengar suara dengung pendingin ruangan SCBD dari mikrofon yang lupa di-mute. 

Kasus tadi pagi itu tamparan telak buat materi minggu ini, Sar. Kita sering banget tenggelam dalam obrolan keren soal pemilihan algoritma atau bikin visualisasi antarmuka yang memanjakan mata direksi. Tapi begitu sistemnya jalan dan dunia nyata bergerak, kita baru kelabakan karena kehilangan benang merah paling mendasar: *traceability*. Kita nggak punya jembatan yang menghubungkan apa yang dulu kita temukan di fase analisis dengan apa yang akhirnya diputuskan di meja desain.

---

## Saat Bu Retno Geser Definisi Pajak dan Seluruh Dashboard Runtuh

Masalah utama yang bikin Aris keringat dingin tadi pagi sebenarnya sederhana banget kalau dilihat dari kacamata bisnis: definisi kolom "sewa bersih" bergeser. Tapi di kacamata sistem, pergeseran satu definisi kolom itu bisa jadi bencana berantai kalau perancangannya nggak punya silsilah yang jelas. Waktu tim mulai membangun sistem ini beberapa bulan lalu, Aris mencatat di laporan analisis bahwa ada tiga divisi di kantor klien yang punya cara hitung berbeda soal biaya sewa. Tim sewa Mas Danu butuh angka kasar yang cepat buat negosiasi di lobi, sementara tim Bu Retno butuh angka presisi audit yang memperhitungkan amortisasi dan pajak.

Temuan analisis itu nyata, tertulis rapi di dokumen setebal empat puluh halaman yang dulu diserahkan ke klien. Tapi waktu Aris dan tim *engineering* mulai merancang arsitektur data, laporan analisis itu cuma berakhir jadi pajangan di *folder* shared drive. Tim teknis langsung lompat bikin arsitektur tiga lapis, pasang pipeline pemrosesan data otomatis, dan memilih model estimasi tanpa pernah menuliskan satu kalimat pun yang menjelaskan: modul validasi data mana yang dibangun khusus buat menampung kompromi definisi sewa tersebut.

Di sinilah konsep keterlacakan atau *traceability* seharusnya bekerja. Sederhananya, keterlacakan itu adalah kemampuan kita buat melacak satu keputusan teknis ke belakang sampai ketemu masalah bisnis yang melahirkannya, sekaligus menelusuri ke depan buat membuktikan bahwa keputusan itu beneran diuji dan diterapkan di sistem.

Keterlacakan ini wajib punya dua arah yang seimbang dan nggak boleh putus:

Pertama, penelusuran ke belakang atau *backward traceability*. Setiap kali tim teknis memasang sebuah fungsi khusus di dalam sistem, mereka harus bisa menjawab pertanyaan: keputusan desain ini sebenarnya sedang menjawab temuan analisis yang mana? Misalnya, waktu tim memutuskan buat bikin modul validasi ketat di gerbang masuk data mentah, alasannya harus jelas tertulis: karena pada fase analisis ditemukan bahwa tim Mas Danu sering memasukkan angka transaksi tanpa memisahkan komponen pajak. Jadi, kalau suatu hari modul itu bikin proses input data agak lambat, orang baru nggak akan sembarangan menghapus fungsi tersebut cuma demi mengejar kecepatan sistem. Mereka tahu ada sejarah risiko bisnis yang sedang dijaga di situ.

Kedua, penelusuran ke depan atau *forward traceability*. Ini arah sebaliknya. Waktu kita nemu sebuah fakta krusial di lapangan, kita harus bisa menunjuk dengan jari: temuan analisis ini dijawab di bagian mana pada cetak biru sistemnya? Waktu Bu Retno bilang bahwa definisi pajak holding mereka sangat dinamis dan rawan berubah tiap tahun fiskal, temuan itu seharusnya langsung punya "rumah" di dokumen desain. Rumahnya bisa berupa tabel konfigurasi parameter pajak yang fleksibel dan bisa diedit mandiri oleh staf keuangan, bukan rumus baku yang dipaku mati di baris kode *backend*. 

Karena tim gue nggak punya dokumen yang menghubungkan kedua arah itu, waktu Bu Retno mengubah definisi pajaknya tadi pagi, Aris nggak tahu bagian desain mana saja yang bakal roboh. Dia nggak tahu apakah perubahan rumus sewa bersih itu cuma memengaruhi visualisasi grafik di dashboard, atau ikutan merusak fitur prediksi valuasi otomatis yang dulu dirancang Bram sebelum dia *resign*. Semua orang meraba-raba di dalam gelap hanya karena selembar jembatan dokumentasi nggak pernah dibuat.

---

## Dua Arah Menelusuri Jejak: Supaya Desain Nggak Jadi Soal Selera

Biar kita nggak terus-terusan terjebak dalam kepanikan rapat seperti tadi, materi minggu ini ngajarin satu artefak kerja yang kelihatan sangat sederhana tapi fungsinya mirip rekam medis pasien di rumah sakit: *traceability matrix* atau matriks keterlacakan.

Bentuk fisiknya sebenarnya cuma tabel biasa. Nggak perlu perangkat lunak mahal atau *tools* manajemen proyek yang rumit. Intinya ada baris-baris yang mencatat kebutuhan atau temuan dari lapangan, dan kolom-kolom yang menunjukkan bagaimana temuan itu dijawab oleh arsitektur sistem. Yang bikin tabel ini bernyawa bukan formatnya, tapi disiplin tim dalam mengisi empat komponen penting di dalamnya:

1. **Identitas Unik Temuan dan Solusi**: Setiap masalah bisnis dan keputusan desain harus punya nomor pengenal sendiri. Misalnya, temuan soal perbedaan definisi luas kotor dan luas bersih kita kasih kode `A-03`, sedangkan modul standarisasi data di pintu masuk kita beri kode `D-03`. Punya identitas begini bikin komunikasi di ruang rapat jadi objektif. Kita nggak perlu lagi bilang "itu lho rumusnya Aris yang kemarin salah", tapi cukup merujuk pada kode `D-03`. Nggak ada ego personal yang tersenggol, fokusnya murni ke logika sistem.

2. **Rasional Desain atau Alasan Pemilihan**: Ini bagian yang paling sering hilang di proyek konsultan mana pun. Dokumen teknis kita biasanya cuma mencatat hasil akhir: arsitektur memakai model X, basis data memakai tipe Y. Padahal yang paling penting buat masa depan sistem adalah alasannya. Kenapa kita memilih pendekatan X dan menolak alternatif Z? Kalau kita mencatat bahwa kita menolak pendekatan rumus statis karena Bu Retno punya kebiasaan mengubah kebijakan akuntansi holding tiap akhir tahun, tim yang menggantikan kita dua tahun lagi nggak akan mengulangi kesalahan yang sama dengan mencoba menstempel rumus statis di basis data.

3. **Versi dan Jejak Waktu Temuan**: Fakta bisnis itu nggak pernah berdiri di ruang hampa yang abadi. Temuan analisis di sesi wawancara bulan Januari bisa aja gugur waktu data audit forensik keluar di bulan Maret. Di matriks itu, setiap baris wajib mencantumkan versi dokumen acuan. Kalau statusnya tercatat berakar dari wawancara versi 1.0, begitu Bu Retno mengeluarkan surat edaran akuntansi versi 2.0, kita langsung tahu baris desain mana yang masa berlakunya sudah kadaluwarsa.

4. **Bukti Pengujian atau Artefak Verifikasi**: Matriks ini bukan daftar janji manis kampanye. Kalau kita mengklaim keputusan desain `D-03` sudah menuntaskan masalah ketidaksesuaian input tim Mas Danu, buktinya disimpan di mana? Apakah ada berkas uji coba skenario data salah, catatan audit log, atau dokumen persetujuan pengguna? Tanpa kolom bukti ini, matriks keterlacakan cuma bakal jadi dekorasi administrasi belaka.

Kalau matriks ini diisi dengan benar sejak awal proyek, drama rapat tadi pagi bakal punya alur yang beda seratus delapan puluh derajat. Waktu Bu Retno protes soal definisi sewa bersih, Aris nggak perlu buka puluhan dokumen sambil panik. Dia tinggal buka satu lembar matriks, cari kode temuan terkait kebijakan sewa bersih, lalu tunjukkan ke Bu Retno: "Bu Retno, di baris `A-05`, keputusan desain `D-08` kita buat berdasarkan notula rapat keuangan tanggal sepuluh Mei dengan acuan SOP holding versi lama. Kalau definisi holding sekarang bergeser, dampaknya ada di tiga modul ini: modul validasi input, kalkulator amortisasi, dan visualisasi tren sewa. Kami bisa sesuaikan modul-modul ini secara terarah karena batasan dependensinya sudah terpetakan."

Klien nggak akan marah kalau kita menyodorkan fakta yang terstruktur seperti itu. Mereka justru bakal segan karena kita memperlakukan logika bisnis mereka dengan sangat teliti dan bertanggung jawab.

---

## Tiga Jebakan Teater Dokumentasi dan Temuan Tanpa Rumah

Sayangnya, bikin matriks yang beneran fungsional itu tantangan terbesarnya bukan di kemampuan teknis, melainkan di godaan budaya kerja kita sendiri. Dari pengalaman gue bolak-balik mendampingi implementasi sistem di kantor SCBD bareng tim penjualan dan analis, setidaknya ada tiga jebakan maut yang bikin proses perancangan sistem jadi melenceng dari masalah aslinya:

Jebakan pertama adalah *solution jumping* atau hobi melompat langsung ke solusi. Ini penyakit klasik anak-anak muda yang baru jago teknologi tertentu atau orang sales yang terlalu bernafsu jualan fitur. Desain sistem dimulai dari alatnya dulu, bukan masalahnya. Tim langsung heboh merancang: "Sistem valuasi kita harus pakai deep learning terbaru, arsitekturnya harus microservices, dan laporannya harus tampil di dashboard tiga dimensi secara *real-time*!" Waktu ditanya keputusan itu dibuat buat menjawab masalah analisis yang mana, mereka bingung. Nggak ada satu pun temuan di lapangan yang menuntut kompleksitas setinggi itu. Akibatnya, kita membangun jembatan gantung super megah cuma buat menyeberangi parit selebar setengah meter. Sistemnya canggih, tapi nggak ada masalah bisnis klien yang benar-benar terselesaikan di sana.

Jebakan kedua adalah *traceability theater* atau teater keterlacakan. Ini kebiasaan buruk yang sering banget terjadi pas proyek sudah mau habis masa kontraknya dan tim butuh dokumen pelengkap buat pencairan termin pembayaran. Matriks keterlacakan baru dibuat di malam sebelum serah terima sistem, cuma supaya kelihatan rapi di mata auditor. Cirinya gampang banget ditebak: semua baris di matriks punya status "selesai", nggak ada satu pun keputusan desain yang tercatat sebagai "ditolak", "ditunda", atau "berisiko tinggi". Semua kelihatan mulus tanpa cela. Padahal dalam kenyataan lapangan, nggak ada proyek perancangan sistem yang seindah itu. Dokumen teater ini sama sekali nggak punya nilai pakai. Begitu sistem dijalankan dan ada kasus anomali kayak perubahan pajak Bu Retno tadi pagi, dokumen itu langsung basi dan nggak bisa dipakai navigasi sama sekali.

Jebakan ketiga adalah apa yang di materi minggu ini disebut sebagai temuan tanpa rumah. Di fase analisis, analis sering kali nemuin fakta-fakta lapangan yang sangat sensitif atau rumit. Misalnya waktu Aris menemukan catatan bahwa keputusan investasi akuisisi gedung selama ini sering diambil secara informal lewat grup WhatsApp antar direksi tanpa ada perhitungan risiko formal. Temuan itu penting banget, dicatat tebal di laporan awal. Tapi pas masuk ke dokumen desain teknis, fakta itu hilang ditelan bumi. Nggak ada satu pun modul alur kerja atau jejak audit persetujuan yang dirancang buat merapikan kebiasaan buruk itu. Kenapa? Karena nggak ada satu pun orang di tim pengembang yang merasa bertanggung jawab punya "rumah" buat isu tersebut. Isu itu dianggap terlalu politis atau terlalu rumit buat dijadikan baris kode, akhirnya dibiarkan menguap begitu saja.

Sistem cerdas yang gagal di industri hampir nggak pernah gagal karena komputernya kurang pintar menghitung angka. Sistem itu gagal karena benang penghubung dari jeritan pengguna di lantai dasar ke meja perancang di lantai atas putus di tengah jalan. Dan kita, sebagai orang yang belajar manajemen sistem informasi, sebenarnya dibayar mahal bukan cuma buat bikin sistem itu menyala, tapi buat memastikan benang merah itu tetap tersambung sampai akhir.

---

Gue mau narik napas dulu sejenak sambil menatap tumpukan berkas revisi sebelum Aris dan Vina ngajak telepon internal lagi jam dua siang nanti. Dari keributan rapat tadi pagi dan materi minggu ini, ada beberapa hal yang terus muter di kepala gue dan kayaknya bagus banget buat kita bedah bareng:

* Kalau lo dihadapkan pada situasi di mana klien tiba-tiba mengubah aturan bisnis mendasar pas sistem sudah berjalan seperti kasus Bu Retno tadi, langkah pertama apa yang bakal lo ambil buat mengisolasi dampaknya kalau dari awal dokumen keterlacakannya memang berantakan?
* Di dunia kerja nyata yang serba buru-buru dan serba ingin cepat serah terima, gimana caranya meyakinkan manajemen atau tim teknis supaya nggak menganggap pembuatan matriks keterlacakan ini cuma buang-buang waktu atau formalitas administrasi belaka?
* Menurut analisis lo, batasan sejauh mana sebuah temuan analisis non-teknis (seperti kebiasaan petinggi mengambil keputusan lewat grup percakapan informal) wajib dicarikan rumah desain teknologinya, dan kapan temuan itu harus diserahkan murni sebagai masalah tata kelola organisasi tanpa perlu dipaksakan masuk ke sistem?

Gue mau seduh teh panas dulu sebelum ruangan rapat virtual kita nyala lagi buat sesi evaluasi bareng tim SCBD siang ini.

Tetap waras di tengah tumpukan revisi sistem,  
Nik
