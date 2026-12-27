---
title: "Catatan Nik: Status 200 OK Bukan Berarti Sistem Lo Sudah Kawin"
subtitle: "Vina mengumumkan integrasinya beres karena satu endpoint membalas 200 OK. Padahal di layar gue skornya jatuh dari nol koma sembilan ke nol koma enam, dan satu kolom status yang artinya beda di dua sistem hampir menolak calon penyewa yang jaminannya sudah dibayar."
type: "blog"
date: "2026-12-28T05:00:00+07:00"
draft: "true"
ws_chat: 1850
ws_msg: 22390
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "analisa-dan-desain-smart-system", "integrasi-sistem-cerdas", "catatan-nik"]
summary: "Materi SSAD pertemuan 13 soal integrasi sistem cerdas: sistem cerdas itu rangkaian komponen, interoperabilitas tiga tingkat, dan API sebagai kontrak. Vina bilang integrasi selesai karena endpoint membalas 200 OK, padahal gue lihat skor penyewa turun dari 0,90 di notebook ke 0,60 di portal gara-gara fitur saat melatih beda dengan fitur saat dipakai, kolom status_kontrak di helpdesk berarti sudah dibayar sementara di portal berarti kontrak masih berjalan, tagihan jaminan sewa terpotong dua kali karena panggilan pembayaran nggak idempoten, kunci API nyangkut di repositori yang terbuka untuk semua staf, dan portal menggantung tanpa batas waktu tunggu waktu layanan modelnya mati. Gue juga bedah kenapa rencana cadangan yang benar itu peninjauan manual, bukan penolakan otomatis."
hook: "Monitornya bikin kotak hijau 200 OK, Vina langsung memukul meja dan mengetik pesan ke klien. Dua jam kemudian seorang calon penyewa yang sudah membayar jaminan ditolak algoritma, gara-gara satu kolom yang artinya berbeda di dua sistem."
---

Layar monitor Aris di meja pojok lantai 28 mendadak menampilkan kotak hijau bertuliskan *200 OK*, dan detik itu juga Vina memukulkan telapak tangannya ke meja rapat dengan mata berbinar. 

"Tuh kan, gue bilang juga apa! Nembak *endpoint* kelar, nilainya balik, integrasi beres," seru Vina sambil langsung mengetik pesan kilat di grup WhatsApp klien. Dia bahkan belum sempat melihat angka apa yang sebenarnya dikembalikan oleh layar hitam itu. Pokoknya protokol HTTP menjawab tanpa kode empat ratus atau lima ratus, berarti urusan divisi *business development* dianggap selesai seratus persen. 

Gue yang lagi duduk di samping Aris cuma bisa mengelus kening. Di dunia Vina, menyambungkan dua sistem cerdas itu sesederhana mencolokkan kabel setrika ke stopkontak dinding: selama lampu indikator menyala, artinya baju siap licin. Masalahnya, dunia *enterprise property consulting* tempat kami jualan solusi valuasi dan manajemen penyewa nggak pernah sesederhana kabel setrika.

---

## Ilusi Kotak Hitam dan Selisih Angka Tiga Puluh Persen

Begitu Vina keluar ruangan buat menelepon Pak Budi dan pamer kalau portal perwakilan penyewa (*tenant representative*) mereka sudah "resmi terhubung dengan kecerdasan buatan", gue menarik kursi lebih dekat ke meja Aris. Gue minta dia membuka portal di *browser* dan mencoba memasukkan satu profil calon penyewa korporat yang datanya sudah kami hafal di luar kepala.

Hasilnya keluar dalam seratus lima puluh milidetik. Angka skor kelayakan di portal: **0,60**.

Aris langsung terdiam. Dia buru-buru membuka *tab* lain di perambannya, tempat Jupyter Notebook tempat dia melatih model *tenant scoring* masih terbuka rapi. Dia menjalankan skrip inferensi manual dengan baris data yang persis sama. Hasil di *notebook*: **0,90**.

"Mbak Nik, kok bisa beda nol koma tiga?" bisik Aris panik, suaranya tercekat sambil melirik pintu kaca takut Vina mendadak balik lagi. "Modelnya sama persis. Berkas *pickle* yang gue bungkus ke dalam *container* API itu berkas yang kemarin lusa kita sepakati."

Gue menunjuk dua baris data mentah yang dikirim portal dan data yang dipakai Aris saat melatih model. Di situ letak penyakit klasik yang di bangku kuliah SSAD yang gue ambil kemarin dibedah dosennya: orang sering mengira sistem cerdas itu cuma si model analitik. Padahal, model itu cuma satu roda gigi kecil di tengah rangkaian mesin panjang. Di sekelilingnya ada komponen sumber data (*ingest*), prapemrosesan fitur, aturan bisnis, basis data penyimpan jejak, antarmuka pengguna, sampai sistem pemantauan. 

Yang barusan terjadi di depan mata Aris punya nama resmi di literatur yang gue baca: *training-serving skew*. Artinya sederhana tapi mematikan, yaitu perbedaan perlakuan terhadap fitur data antara saat model dilatih (*training*) dengan saat model dipakai melayani permintaan nyata (*serving*). 

Waktu Aris melatih model di komputernya, dia membersihkan data historis dengan sangat rapi. Fitur harga sewa gedung dia hitung menggunakan tarif bersih (*net effective rate*), yakni harga sewa murni setelah dipotong diskon masa bebas sewa (*grace period*) dan tanpa komponen pajak pertambahan nilai. Tapi tim pengembang web yang bikin portal *tenant representative* nggak pernah tahu itu. Di form pendaftaran, portal mengirimkan angka tarif kotor yang sudah mencakup pajak dan biaya servis bulanan. Ditambah lagi, portal mengirimkan nama entitas legal penyewa apa adanya, yang kalau di sistem lama sering tercatat ganda karena cabang yang berbeda. 

Begitu angka sewa kotor yang jauh lebih tinggi itu ditelan mentah-mentah oleh pipa prapemrosesan *endpoint* tanpa normalisasi yang sesuai, rumus matematika di dalam model langsung menganggap rasio beban operasional calon penyewa ini membengkak melewati ambang batas aman. Modelnya nggak salah hitung. Dia menjalankan perkalian matriks secara sempurna sesuai instruksi. Yang cacat adalah sambungan alur datanya. Begitu komponen prapemrosesan di depan model menyajikan fitur yang berbeda definisi dari saat pelatihan, akurasi sembilan puluh persen di atas kertas langsung rontok jadi enam puluh persen di dunia nyata.

---

## Tiga Lapis Kesepakatan dan Tragedi Status Kontrak

Kekacauan di lantai 28 siang itu ternyata baru babak pertama. Belum genap lima belas menit Aris mengutak-atik fungsi penyesuaian tarif, pintu ruangan terbuka lagi. Kali ini bukan Vina, melainkan manajer operasional yang mengurus sistem *helpdesk* tiket hunian gedung. Wajahnya masam membawa map berisi lembar komplain klien.

Ada calon penyewa yang baru saja membayar uang jaminan sewa lantai kantor, tapi di portal statusnya mendadak ditolak oleh algoritma otomatis. Waktu kami telusuri riwayatnya ke basis data, biang keroknya terbongkar: kolom `status_kontrak`.

Di sistem *helpdesk*, nilai `status_kontrak = AKTIF` itu artinya urusan administrasi tagihan sudah dibayar lunas oleh penyewa. Tapi bagi tim pengembang portal *tenant representative*, mereka mendefinisikan `status_kontrak = AKTIF` sebagai penyewa lama yang masa sewanya sedang berjalan di gedung fisik. Ketika portal mengirim data ke layanan skor untuk perpanjangan unit, layanan mendeteksi status "kontrak masih berjalan" tapi tidak menemukan catatan meteran utilitas aktif, lalu aturan bisnis di belakang model memutuskan bahwa calon penyewa ini bermasalah secara legal dan langsung memberi penolakan.

Ini contoh paling telanjang dari runtuhnya interoperabilitas tingkat kedua. Di kelas arsitektur sistem, gue belajar kalau dua mesin mau saling bertukar data secara bermartabat, mereka harus sepakat di tiga tingkatan:

1. **Interoperabilitas Sintaksis.** Ini lapis bentuk luar dan protokol. Format datanya apa? JSON, XML, atau CSV? Protokol kirimnya lewat apa? HTTPS atau gRPC? Di level ini tim Vina merasa sudah sukses besar karena portal mengirim JSON dan *endpoint* membalas dengan JSON tanpa galat jaringan. Level ini paling gampang diselesaikan; anak magang juga bisa bikin dua skrip saling lempar teks.
2. **Interoperabilitas Semantik.** Ini lapis makna. Apakah kata "aktif", "tarif sewa", atau "penyewa" di sistem A punya definisi kamus yang identik dengan sistem B? Di kasus kantor kami barusan, interoperabilitas semantik ini nol besar. Formatnya sama-sama teks JSON, tapi artinya bertolak belakang seratus delapan puluh derajat. 
3. **Interoperabilitas Organisasi.** Ini lapis manusia dan wewenang. Siapa divisi yang berhak mengubah status kontrak? Kapan data keuangan boleh ditarik oleh sistem pemasaran? Kalau ada sengketa definisi, siapa pemilik sah datanya? 

Penyelamat dari jebakan semantik ini sebenarnya barang sederhana yang malas dibikin orang: kamus data (*data dictionary*). Kamus data itu janji tertulis. Satu tabel dokumen yang mendefinisikan nama setiap atribut, tipe datanya, satuan ukurannya (apakah meter persegi atau *square feet*, apakah rupiah bersih atau kotor), apakah boleh bernilai null, dan unit mana yang jadi pemilik tunggal kebenaran data tersebut. Kalau saja Aris dan tim vendor portal duduk bareng menulis kamus data lima halaman sebelum mengetik kode, drama salah tafsir status kontrak ini nggak perlu bikin tensi darah satu lantai melonjak.

---

## API Itu Bukan Sekadar URL, Tapi Kontrak Mati

Makin dalam gue dan Aris memeriksa repositori kode yang dipakai buat "integrasi kilat" itu, makin dingin punggung gue. 

Ternyata, portal *tenant representative* memanggil layanan skor Aris lewat skrip panggilan langsung (*synchronous call*) sederhana menggunakan pustaka *requests* di Python. Nggak ada pengaturan batas waktu tunggu (*timeout*). Jadi kalau peladen analitik di belakangnya sedang sibuk memproses model besar atau mendadak mati kehabisan memori, portal klien bakal terus berputar menunggu tanpa batas waktu (*hanging*) sampai peramban pengguna menampilkan layar putih tanda putus asa.

Kecerobohan berikutnya bikin gue menepuk jidat cukup keras: Aris menaruh kunci API (*API key*) layanan skor langsung di dalam baris kode sumber, dan repositori GitLab kantor tersebut punya izin akses terbuka untuk seluruh staf internal sampai vendor lepas. Siapa pun yang punya akses repositori bisa menyalin kunci itu dan memanggil model dari terminal laptop pribadi mereka tanpa pengawasan. Nggak ada pembatasan laju (*rate limiting*), nggak ada versi API di URL (mereka cuma menulis `/skor` tanpa embel-embel `/v1/skor`), dan tidak ada pemisahan hak akses antara membaca data dan mengubah status.

Puncaknya terjadi pada alur pembayaran tiket *helpdesk*. Sambungan jaringan sempat terputus sepersekian detik waktu klien menekan tombol konfirmasi bayar. Karena di layar portal muncul pesan koneksi terganggu, klien menekan tombol itu sekali lagi. 

Tebak apa yang terjadi? Tagihan jaminan sewa terpotong dua kali di sistem pembayaran.

Kenapa bisa begitu? Karena *endpoint* penerima pembayaran tidak dirancang secara idempoten (*idempotent*). Konsep sifat idempoten ini salah satu materi kuliah gue yang paling mahal: operasi yang idempoten menjamin bahwa kalau sebuah permintaan yang persis sama dikirimkan sepuluh kali berturut-turut karena koneksi putus-nyambung, sistem hanya akan mengeksekusi aksinya satu kali saja. Cara paling standarnya adalah mewajibkan adanya kunci idempotensi (*idempotency key*), misalnya nomor transaksi unik yang dibuat di awal proses oleh sisi klien. Kalau peladen menerima permintaan dengan nomor transaksi yang sudah pernah sukses diproses, peladen cukup mengembalikan tanda terima yang lama tanpa mendebet saldo rekening untuk kedua kalinya.

Dan dosa terbesar dari sistem cerdas yang dirancang terburu-buru ini adalah ketiadaan rencana cadangan (*fallback plan*). 

Ketika peladen model analitik Aris mengalami gangguan beban puncak, *endpoint* integrasi mereka disetel untuk mengembalikan nilai *default* nol koma nol. Akibatnya, sistem otomatis langsung menerbitkan surat penolakan sewa ke klien! Padahal secara tata kelola bisnis, sistem cerdas pantang mengambil keputusan ekstrem saat dirinya sendiri sedang sakit. Harusnya ada mekanisme *graceful degradation*: kalau model gagal merespons dalam tiga detik, transaksi jangan digagalkan, tapi alihkan status permohonan ke antrean "Perlu Peninjauan Manual" (*manual human review*) oleh tim analis manusia. Biar manusia yang memeriksa berkasnya sementara sistem diperbaiki. Komponen AI boleh pingsan, tapi proses bisnis kantor nggak boleh ikut mati suri.

---

## Catatan Pinggir untuk Tesis Lo

Waktu Aris sibuk mencabut kunci API dari repositori dan menggantinya dengan variabel lingkungan (*environment variables*), kepala gue langsung melayang ke bab metodologi tesis lo, Sari. 

Proyek lo soal *Agentic AI* untuk pendamping belajar mandiri mahasiswa itu pada dasarnya adalah sistem integrasi tingkat tinggi. Agen cerdas yang lo bangun bukan satu model bahasa raksasa yang serba tahu, melainkan rangkaian orkestrasi di mana model bahasa lo bakal memanggil berbagai alat bantu lewat API: modul pencari literatur, penyimpan ringkasan catatan, kalkulator statistik, sampai basis data profil belajar mahasiswa. 

Semua guardrail yang barusan bikin kantor gue kebakaran jenggot berlaku mutlak buat tesis lo:

Pertama, perhatikan kontrak API antar-alat di agen lo. Data apa yang lo izinkan dikirim dari modul profil mahasiswa ke model bahasa pihak ketiga? Kalau lo mengirim seluruh riwayat interaksi mahasiswa tanpa sensor fitur, lo bukan cuma melanggar efisiensi komputasi, tapi lo melanggar kontrak privasi data pengguna yang sudah lo tulis sendiri di draf bab satu. Batasi skema JSON permintaan dan jawabannya secara ketat.

Kedua, urusan dataset `GPBSales`, dataset penjualan buku digital lo yang ukurannya tembus satu juta baris lebih dari marketplace buku digital itu. Data sebesar itu ditarik dari berbagai tabel dan kanal yang berbeda. Kalau lo nggak mendefinisikan kamus data semantik di awal bab metodologi, hasil analisis lo bisa bias parah. Misalnya, apakah kolom `status_transaksi = SUKSES` di data transaksi tahun pertama artinya buku sudah diunduh pembeli, atau cuma pembayaran berhasil diverifikasi tapi transaksi dibatalkan belakangan? Beda tafsir satu kata ini di tabel data penjualan bakal menggeser semua kurva prediksi keberhasilan adopsi buku lo. Sepuluh baris tabel kamus data di bab metode bakal jauh lebih berharga di mata penguji daripada sepuluh halaman retorika soal seberapa bersih data lo.

---

## Uji Nalar Buat Sari

Supaya lo nggak cuma senyum-senyum ngebayangin muka panik Aris dan Vina di lantai 28, coba lo renungkan tiga skenario ini sambil lo baca ulang bab rancangan sistem lo:

1. Bayangkan agen pintar di tesis lo punya alur di mana mahasiswa mengunggah draf tugas, model menganalisis strukturnya, lalu sistem menyimpan rekomendasi perbaikan ke basis data. Sebutkan minimal tiga komponen yang saling bicara di alur tersebut, lalu pilih satu atribut data yang dikirimkan di antara mereka. Tuliskan satu kalimat definisi semantik untuk atribut tersebut. Kalau definisi itu dibaca oleh orang yang bikin antarmuka pengguna tanpa berbicara sama lo, apakah dia bakal punya interpretasi yang seratus persen sama?
2. Kalau peladen model bahasa yang dipakai agen lo tiba-tiba mengalami *rate limit* atau mati total selama dua jam di tengah masa ujian kampus, rancangan penanganan kegagalan seperti apa yang lo siapkan? Apakah sistem lo bakal langsung memunculkan pesan galat merah di layar mahasiswa, atau lo punya rencana cadangan berbasis aturan sederhana (*rule-based*) agar mahasiswa tetap bisa membaca ringkasan materi sebelumnya?
3. Kenapa kunci idempotensi sangat krusial kalau agen lo punya modul untuk mencatat batas waktu pengumpulan tugas mahasiswa ke dalam sistem kalender akademik kampus lewat panggilan API jaringan yang rawan putus? Apa risiko terburuk yang bisa dialami mahasiswa kalau panggilan itu gagal di tengah jalan lalu sistem mengulanginya secara membabi buta tanpa pengenal transaksi unik?

Gue mau turun ke lobi dulu buat mencari udara segar sambil menemani Aris beli es kopi susu buat menenangkan saraf motoriknya yang tegang seharian. Vina masih di ruang rapat, sibuk menyusun draf surel klarifikasi ke Pak Budi dengan dalih "sedang ada sinkronisasi pembaruan infrastruktur keamanan berkala". 

Salam dari cangkir kopi yang sudah dingin di ujung meja,

Nik
