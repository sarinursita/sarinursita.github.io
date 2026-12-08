---
title: "Catatan Nik: Garis Batas yang Ditentukan Anggaran, Bukan Arsitektur"
subtitle: "Gue yang menggambar diagram konteks lima kotak, menyebutnya sederhana, lalu kena tegur klien karena panah di papan tulis itu dia baca sebagai janji integrasi penuh."
type: blog
date: 2026-12-09T05:00:00+07:00
draft: true
ws_chat: 1799
ws_msg: 22198
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "software-design", "context-model", "catatan-nik"]
summary: "Diagram konteks lima kotak yang Aris gambar buat rapat klien dibaca Bu Retno sebagai janji integrasi penuh, dan gue baru sadar batas sistem di papan tulis itu bukan keputusan arsitektur tapi keputusan anggaran. Materi minggu ini menjelaskan kenapa context model berguna justru karena sederhana, sekaligus kenapa kesederhanaan itu berbahaya kalau asumsinya tidak ditulis. Pelajaran yang gue bawa: batas sistem harus dinegosiasikan sebagai kontrak, bukan digambar sebagai dekorasi presentasi."
hook: "Bu Retno menunjuk satu panah di papan tulis dan menyimpulkan valuasi kami bakal langsung masuk buku besar mereka tiap akhir bulan, sementara Aris cuma bermaksud panah itu berarti ada pertukaran data."
---

Coretan spidol biru di papan tulis kaca ruang rapat lantai 28 SCBD itu sebetulnya cuma lingkaran sederhana dengan lima kotak satelit di sekelilingnya. Masalahnya, Bu Retno menyilangkan tangan di dada, memandangi lingkaran bertuliskan *Automated Valuation Engine* itu seolah-olah sedang menatap tagihan siluman. Di samping gue, Vina tersenyum dengan tingkat percaya diri yang bikin bulu kuduk merinding. Vina baru saja selesai melempar presentasi manis ke jajaran manajemen klien, sementara Aris duduk kaku di pojok, memeluk laptop sambil menatap lantai karpet seperti berharap karpet itu menelan dirinya bulat-bulat.

"Jadi, Nik, Vina," Bu Retno membuka suara dengan nada tenang tapi tajam, tipe ketenangan manajer keuangan yang tahu persis letak selisih sepuluh rupiah di neraca. "Dari diagram cantik kalian ini, kami asumsikan valuasi otomatis aset kantor cabang kami bakal langsung *ter-posting* ke buku besar sistem kami tiap akhir bulan. Begitu, kan?"

Gue menahan napas. Aris sempat menoleh ke arah gue dengan mata panik. Kotak satelit bertuliskan *Sistem Keuangan Klien* yang digambar Aris di papan tulis itu memang punya panah dua arah yang mengarah ke kotak tengah. Bagi Aris, panah itu cuma berarti ada pertukaran informasi. Tapi buat Bu Retno, panah itu berarti timnya nggak perlu lagi lembur merekonsiliasi angka sewa dan nilai wajar properti. 

Pertemuan hari itu berakhir bukan dengan tepuk tangan, melainkan dengan ketegangan soal ruang lingkup kerja yang mendadak melebar puluhan kilometer. Di sinilah materi *system modelling* yang gue baca ulang semalam mendadak terasa nyata dan pedih di kulit.

---

## Model itu Ilusi Kesepakatan, Bukan Cetak Biru Absolut

Di materi kuliah minggu ini, ada satu kalimat yang kedengarannya abstrak: model bukan sistemnya, model adalah cara kita menyepakati apa yang sedang kita bicarakan. Waktu mendengar itu di ruang kuliah, gue cuma manggut-manggut sambil mencatat. Tapi melihat Vina dan Bu Retno saling tatap di ruang rapat lantai 28, gue baru sadar betapa mahalnya harga sebuah kesalahpahaman visual.

Vina menyodorkan diagram konteks tingkat tinggi itu ke klien dengan niat meredakan kekhawatiran mereka. Bagi Vina, model itu adalah alat pemasaran, cara cepat untuk bilang, "Tenang, sistem kami canggih dan bisa nyambung ke mana-mana." Namun, bagi Bu Retno, diagram yang sama adalah kontrak fungsional. Materinya memperingatkan hal ini secara gamblang: model selalu abstraksi. 

Abstraksi itu sendiri artinya kita sengaja membuang detail tertentu agar gambaran besarnya bisa terlihat jelas. Kita menyaring kerumitan supaya orang nggak pusing melihat baris kode atau detail protokol jaringan. Tapi jebakannya ada di situ: begitu kita sengaja membuang sesuatu dari gambar, setiap orang yang melihat kekosongan itu bakal mengisinya dengan harapan dan asumsi masing-masing.

Aris membuang detail mekanisme transfer data dari diagramnya demi kepraktisan presentasi. Bu Retno mengisi kekosongan itu dengan ekspektasi integrasi penuh *Enterprise Resource Planning* secara *real-time*. Di mata Bu Retno, kotak sistem keuangan yang ada di papan tulis berarti perusahaannya tidak perlu lagi menggaji vendor tambahan untuk bikin jembatan data. 

Satu model yang dipakai untuk audiens berbeda tanpa penjelasan batasan asumsi hampir selalu berakhir bencana. Materinya membagi kegunaan model menjadi empat fungsi: untuk memicu diskusi, untuk mendokumentasikan sistem berjalan, untuk panduan rancang bangun, dan untuk jembatan komunikasi ke orang non-teknis. Celakanya, tim kami mencoba memakai satu gambar buatan Aris untuk merangkap keempat fungsi itu sekaligus di hadapan orang sekelas Bu Retno.

---

## Kotak di Papan Tulis dan Pertarungan Menentukan Batas

Kekacauan presentasi tadi berakar dari cara Aris memahami apa yang gue pelajari sebagai *context model*. Secara konseptual, *context model* dipakai buat menetapkan *system boundary* alias batas sistem, yakni garis imajiner yang memisahkan apa yang masuk ke dalam tanggung jawab pembangunan kita dan apa yang tinggal di luar sebagai entitas eksternal. 

Setelah Bu Retno melempar pertanyaan maut itu, Aris mencoba membela diri dengan suara pelan. "Maksud dari panah itu, Bu Retno, sistem kami cuma mengekspor berkas CSV berisi ringkasan nilai valuasi. Nanti staf Bu Retno yang mengunggah berkas itu secara manual ke modul keuangan."

Wajah Bu Retno langsung berubah dingin. "Aris, kalau tim kami masih harus *download* dan *upload* berkas secara manual, itu namanya bukan sistem terintegrasi. Di proposal awal, Vina bilangnya *seamless end-to-end valuation pipeline*. Kalau cuma lempar-lemparan berkas CSV, itu sama saja dengan alur kerja kami sepuluh tahun lalu, cuma formatnya ganti dari kertas ke file digital."

Di titik itu, gue melihat langsung bagaimana *context model* bekerja sekaligus gagal. *Context diagram* Aris memang berhasil memetakan siapa saja tetangga di sekitar sistem kami. Di papan tulis terlihat jelas entitas eksternal: [Tim Penilai Internal], [Basis Data Properti], [Layanan Peta Digital], dan [Sistem Keuangan Klien]. Tapi diagram itu tidak punya daya untuk menjelaskan *kedalaman* batas tersebut. 

Batas sistem bukan sekadar garis pembatas di atas kertas putih. Batas sistem adalah pernyataan tentang kepemilikan data, tanggung jawab kegagalan, dan yurisdiksi operasional. Ketika kita menaruh [Sistem Keuangan Klien] di luar kotak utama, kita sebetulnya sedang berkata bahwa kita tidak mengontrol logika bisnis di sana. Namun, tanpa kejelasan kontrak antarmuka data, klien berasumsi batas itu sangat tipis dan gampang ditembus tanpa biaya ekstra. Mas Danu, yang ikut menyimak dari sisi tim operasional sewa, bahkan sempat nyeletuk bahwa dia mengira sistem ini juga bakal otomatis menghitung potongan pajak daerah untuk tiap unit sewa di lobi mereka, cuma karena ada garis yang menghubungkan modul valuasi ke basis data properti eksternal.

Semua orang melihat kotak yang sama, tapi membayangkan tembok pembatas di tempat yang sepenuhnya berbeda.

---

## Realitas Pahit: Garis Batas Ditentukan Anggaran, Bukan Logika

Begitu Bu Retno dan timnya keluar ruangan untuk *coffee break*, perdebatan yang sebenarnya baru meletus di internal kami. Vina langsung menoleh ke Aris dengan nada frustrasi. "Ris, kenapa nggak lo iyain aja dulu? Masalah integrasi ke SAP mereka kan bisa kita lempar ke tim pengembang pas fase *pilot project* jalan!"

"Nggak bisa gitu, Mbak Vina," Aris membalas, kali ini suaranya naik satu oktav karena tertekan. "Kalau kita janjiin integrasi API langsung ke sistem keuangan Bu Retno, kita harus bikin modul otentikasi baru, penanganan rekonsiliasi transaksi gagal, dan audit log finansial. Lingkup kerja kita bengkak tiga kali lipat. Arsitektur yang gue rancang dari awal batasnya cuma sampai mesin kalkulasi nilai wajar properti, bukan sistem akuntansi perbankan!"

Gue cuma bisa memijat pelipis mendengarkan mereka berdua. Perdebatan Aris dan Vina adalah representasi paling jujur dari keterbatasan *context model* yang gue catat minggu ini. Materinya menyebutkan bahwa kelemahan mendasar dari model konteks adalah sifatnya yang statis dan bisu:

1. Dia tidak memperlihatkan aliran data secara mendalam. Garis antara sistem dan entitas eksternal cuma bilang "ada hubungan", tapi tidak menerangkan apakah hubungan itu sekadar transfer teks biasa atau transaksi dua arah yang butuh validasi berlapis.
2. Dia menyembunyikan urutan waktu. Diagram itu tidak bisa menjawab mana yang jalan duluan: apakah valuasi menunggu verifikasi pembayaran biaya sewa, atau angka valuasi yang memicu pembuatan tagihan.
3. Dia mengaburkan tingkat risiko dan integritas data. Bagi diagram konteks, koneksi ke basis data internal kantor yang bersih dianggap setara bobotnya dengan koneksi ke sistem keuangan klien yang birokratis dan penuh restriksi keamanan.

Tapi di atas semua kelemahan teknis itu, ada satu kalimat di materi itu yang menurut gue paling jujur: penentuan batas sistem pada akhirnya adalah keputusan sosial dan politis, bukan semata-mata fakta teknis. 

Aris berpikir bahwa batas sistem ditentukan secara objektif oleh efisiensi arsitektur perangkat lunak. Dia merasa batasnya sudah benar karena secara logika komputasi, mesin valuasi memang harus berdiri independen. Tapi di dunia nyata SCBD, batas sistem ditentukan oleh negosiasi anggaran dan perebutan kontrol organisasi. 

Kalau kami memasukkan integrasi sistem keuangan ke dalam kotak sistem kami, biaya proyek akan melonjak tajam, margin keuntungan kantor konsultan kami menipis, dan risiko keterlambatan melambung tinggi. Sebaliknya, kalau kami membuang integrasi itu ke luar batas, tim Bu Retno yang harus menanggung beban kerja manual atau mengalokasikan anggaran divisi mereka sendiri untuk membangun jembatan integrasi tersebut.

Garis batas sistem ditarik bukan di mana algoritma berhenti bekerja secara optimal, melainkan di mana anggaran para pihak yang terlibat berhenti membayar. Kami akhirnya sepakat untuk tidak mengubah arsitektur, tapi mengubah narasi di hadapan Bu Retno: integrasi langsung ke sistem keuangan ditarik keluar dari kotak proyek fase pertama dan dimasukkan ke dalam kotak bertuliskan *Rencana Pengembangan Fase Lanjutan*. Solusi klasik korporat untuk memindahkan batas sistem tanpa melukai ego klien.

---

Selesai rapat yang melelahkan itu, gue sempat duduk berdua sama Aris di pantry, menemaninya minum kopi saset sambil meninjau ulang catatan materi yang sama.

## Menurut lo gmn? 🤔

Ada beberapa hal yang terus mengganjal di kepala gue dan rasanya seru banget buat kita bedah bareng:

* Kalau batas sistem (*system boundary*) pada kenyataannya selalu ditentukan oleh kompromi anggaran dan dinamika politik kekuasaan antar divisi seperti kasus Bu Retno tadi, sejauh mana sebuah *context diagram* murni teknis bisa dianggap valid dalam fase awal rekayasa perangkat lunak? 
* Materinya menekankan bahwa *context model* sengaja menyembunyikan detail seperti aliran data dan urutan interaksi demi kesederhanaan visual. Dalam konteks negosiasi ruang lingkup dengan klien non-teknis, apakah kesederhanaan visual ini justru menjadi jebakan berbahaya (*anti-pattern*) yang memicu ekspektasi palsu? Bagaimana cara seorang analis sistem menggambar batas yang cukup sederhana untuk dipahami manajemen, tapi cukup tegas agar tidak dieksploitasi seperti yang dilakukan Vina dan Bu Retno?
* Ketika sebuah sistem modern dituntut untuk saling terhubung melalui ekosistem API pihak ketiga dan layanan awan, apakah konsep batas sistem yang kaku (*rigid boundary*) masih relevan dipertahankan, atau kita harus mulai melihat sistem perangkat lunak sebagai jejaring tanpa batas yang tegas?

Gue membereskan binder catatan, memasukkan laptop ke dalam ransel, lalu bergegas menuju lobi lift sebelum antrean jam pulang kantor mengular panjang sampai ke pintu kaca gedung.

Dari deru angin senja di selasar lobi lantai dasar yang bersiap menyambut kemacetan Sudirman,
Nik
