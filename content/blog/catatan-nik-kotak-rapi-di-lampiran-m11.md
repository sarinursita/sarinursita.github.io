---
title: "Catatan Nik: Kotak-Kotak Rapi di Lampiran dan Penawaran Hantu di Lantai 28"
subtitle: "Gue duduk di sebelah Aris waktu dua agen menawarkan satu unit yang sama ke dua klien berbeda, dan baru sadar diagram kelas rapi di lampiran itu nggak pernah kenal kata status."
type: "blog"
date: "2026-12-16T05:00:00+07:00"
draft: true
ws_chat: 1812
ws_msg: 22250
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "software-design", "pemodelan-sistem", "catatan-nik"]
summary: "Unit 14B ditawarkan ke dua klien sekaligus karena aplikasi pencatatan unit cuma punya satu kolom keterangan bebas, bukan status yang punya aturan pindah. Gue lalu bedah tiga model yang seharusnya ada di dokumen itu: model interaksi yang memperlihatkan titik gagal antarkomponen, model struktur yang menjelaskan apa saja isi sistem beserta multiplisitasnya, dan model perilaku yang mengunci perpindahan dari dipesan ke terbayar. Permintaan Vina menambal masalahnya dengan pop-up notifikasi, padahal yang bolong definisi status dan aturan transisinya. Ujungnya MDE: model jadi artefak utama, bukan lampiran laporan yang dibuang ke lemari arsip."
hook: "Dua kursor berkedip di baris unit yang sama, dan dua orang di lantai 28 sama-sama yakin unit itu masih kosong."
---

Dua kursor oranye berkedip di baris yang sama pada layar monitor ruang rapat lantai 28. Di baris itu tertulis *Unit 14B, Menara Palma, 420 sqm*. Kursor pertama milik tim korporat yang sedang memproses surat minat sewa dari perusahaan logistik, sementara kursor kedua digerakkan oleh agen ritel yang beberapa menit sebelumnya baru saja mengirim draf penawaran ke manajemen kedai kopi waralaba. Keduanya yakin unit itu kosong, sah, dan siap ditransaksikan.

Vina langsung berdiri dari kursinya begitu menyadari layar proyektor menampilkan dua nama klien berbeda untuk lantai yang sama. Suaranya melengking khas *head of sales* yang panik tapi berusaha tetap terdengar berwibawa. Permintaan pertamanya bukan memeriksa basis data, melainkan menoleh ke arah Aris dan menuntut solusi instan: bikin fitur notifikasi *pop-up* merah berkedip atau kirim bot peringatan ke grup percakapan kantor setiap kali ada dua orang yang membuka halaman unit yang sama.

Aris cuma bisa menggaruk pelipisnya sambil menatap tabel aplikasi pencatatan unit internal kami. Gue yang duduk di sebelahnya menarik berkas spesifikasi teknis peninggalan konsultan pengembang sistem ini beberapa tahun silam. Di bagian lampiran dokumen bertumpuk itu, ada diagram kelas yang dicetak rapi di atas kertas mengilap. Garis-garisnya lurus, kotaknya presisi, dan relasi antartabelnya terlihat seperti karya seni arsitektur perangkat lunak yang sempurna. 

Namun di aplikasi aslinya, kesempurnaan di atas kertas itu mendadak jadi lelucon mahal.

---

## Ilusi Kerapian di Atas Kertas yang Buta Waktu

Dokumen berdebu yang gue buka bersama Aris itu adalah contoh klasik dari *structural model*. Dalam perancangan perangkat lunak, model struktural bertugas menjawab satu pertanyaan mendasar: sistem ini dibangun dari komponen apa saja dan bagaimana komponen-komponen itu saling terhubung. Di diagram kelas yang rapi itu, semuanya tampak ideal. Ada kelas *Klien*, kelas *Permintaan*, kelas *Unit*, dan kelas *Penawaran*. Garis-garis asosiasi ditarik dengan tegas, lengkap dengan angka multiplisitas yang menetapkan bahwa satu klien bisa memiliki banyak permintaan, dan satu permintaan bisa memicu beberapa penawaran.

Secara teori, struktur itu terlihat solid dan tidak bercelah. Diagram tersebut bahkan pernah dibanggakan saat serah terima proyek karena dianggap mampu memetakan seluruh portofolio properti kantor kami ke dalam basis data relasional. Tapi model struktural punya satu sifat bawaan: dia adalah potret statis. Dia memperlihatkan kerangka bangunan, tetapi tidak pernah menjelaskan apa yang terjadi di dalam ruangan ketika orang-orang mulai berlalu-lalang dan waktu terus bergerak.

Ketika gue meminta Aris memeriksa kolom data di aplikasi yang sesungguhnya dipakai agen di lapangan, kerapian itu langsung rontok. Tabel *Unit* memang punya relasi ke tabel *Penawaran*, tetapi sistem kami tidak pernah punya definisi formal mengenai status. Kolom yang seharusnya menentukan nasib sebuah properti ternyata cuma satu kotak teks bebas bertuliskan *Keterangan*.

Isi kolom itu liar bukan main. Ada agen yang mengetik *sudah dibooking Pak Anton*, ada yang menulis *keep dulu sampai Jumat*, ada yang mencatat *DP menyusul*, dan sebagian besar membiarkannya kosong meskipun draf penawaran resmi sudah meluncur ke kotak masuk klien. Karena sistem membaca kolom itu hanya sebagai untaian teks biasa tanpa aturan baku, aplikasi menganggap Unit 14B berstatus sama persis dengan unit kosong yang belum pernah dilirik siapa pun. Model struktural kami punya entitasnya, tetapi tidak punya logika untuk memahami keberadaan waktu dan kepemilikan.

---

## Ketika Sistem Tidak Mengenal Siklus Hidup

Di titik inilah gue menyadari bahwa kepanikan Vina tidak akan pernah selesai hanya dengan menempelkan fitur notifikasi. Masalah kami bukan kurangnya pemberitahuan, melainkan ketiadaan *behavioral model*. 

Kalau model struktural bicara soal wujud benda di dalam sistem, model perilaku bertugas memetakan dinamika internal: bagaimana sistem bereaksi saat menerima kejadian tertentu, dan bagaimana kondisinya berubah seiring berjalannya waktu. Inti dari model perilaku terletak pada pemahaman tentang tiga hal yang tidak boleh tertukar: kejadian (*event*), status (*state*), dan perpindahan atau transisi (*transition*).

Kejadian adalah pemicu yang datang dari luar atau dalam, seperti saat agen menekan tombol kirim penawaran, klien mentransfer tanda jadi, atau batas waktu sewa terlampaui. Status adalah kondisi utuh dari sebuah entitas pada suatu saat tertentu, misalnya *draf*, *diajukan*, *dipesan*, *terbayar*, atau *kedaluwarsa*. Sementara transisi adalah jembatan berkondisi yang mengatur perpindahan dari satu status ke status berikutnya.

Di sistem kami, konsep status dicampuradukkan dengan catatan bebas. Akibatnya, sistem tidak memiliki diagram mesin status (*state machine*) yang menjaga aturan main transaksi properti. Dalam sebuah *state machine* yang benar, unit yang sudah berpindah dari status *tersedia* menuju *dipesan* secara otomatis akan mengunci diri. Sistem bakal menolak penerbitan penawaran baru untuk unit tersebut kecuali ada kejadian pembatalan resmi yang mengembalikan statusnya ke titik awal. 

Karena aturan transisi ini tidak pernah dikodekan, penawaran-penawaran di kantor kami menjelma jadi hantu. Agen mengirim penawaran harga sewa kantor ke sebuah perusahaan minyak, klien tidak pernah membalas selama berbulan-bulan, dan dokumen itu menggantung selamanya di dalam sistem tanpa pernah mencapai status akhir. Ketika divisi finansial meminta laporan rasio konversi penawaran terhadap transaksi nyata, Aris menyerah. Dia tidak bisa menghitung persentase keberhasilan karena tidak ada satu pun orang di lantai 28 yang tahu mana penawaran yang sebenarnya masih hidup dan mana yang sudah mati ditelan bumi.

---

## Salah Menambal Lubang Alur Interaksi

Permintaan Vina untuk memasang *pop-up* peringatan adalah gejala klasik ketika tim bisnis mencoba menyelesaikan masalah perilaku sistem dengan menambal lapis *interaction model*. Model interaksi memang dirancang untuk memperlihatkan bagaimana pengguna berinteraksi dengan sistem, serta bagaimana komponen di balik layar saling bertukar pesan untuk mengeksekusi suatu proses. Diagram alir aktivitas (*activity diagram*) atau diagram urutan (*sequence diagram*) biasanya dipakai untuk melihat titik-titik temu ini secara berurutan dari atas ke bawah.

Model interaksi sangat berguna untuk menemukan titik gagal (*point of failure*) dalam sebuah alur kerja. Melalui *sequence diagram*, lo bisa lihat dengan jelas bahwa interaksi pengguna di layar sering kali tidak sinkron dengan interaksi antarkomponen di server. Ketika seorang agen mengeklik tombol buat penawaran, alur interaksi yang sehat seharusnya mengirim permintaan validasi status ke pengelola basis data unit terlebih dahulu, menunggu konfirmasi penguncian sementara, baru kemudian menerbitkan lembar penawaran ke layar pengguna.

Namun, menempelkan *pop-up* notifikasi tanpa memperbaiki aturan status di belakang layar sama saja dengan memasang alarm kebakaran di gedung yang fondasinya sedang amblas. Pengguna hanya akan dibanjiri kotak dialog peringatan yang mengganggu pekerjaan harian mereka, sementara celah transaksinya tetap menganga lebar. Notifikasi itu cuma kosmetik interaksi yang tidak punya daya untuk menahan dua agen menerbitkan dokumen ganda, selama sistem di lapisan bawahnya tidak tahu cara membedakan unit yang baru sekadar ditanyakan lewat obrolan santai dengan unit yang uang mukanya sudah mendarat di rekening perusahaan.

Aris sempat menunjukkan diagram *use case* lama yang dibikin tim pengembang terdahulu untuk membela diri. Di diagram itu, ada aktor *Agen* yang terhubung ke lingkaran bertuliskan *Mengelola Penawaran* dan *Mengubah Data Unit*. Gue cuma bisa tersenyum masam melihatnya. Diagram *use case* semacam itu memang berguna di awal proyek untuk menyepakati batas ruang lingkup pekerjaan, tapi dia sama sekali tidak memberi tahu urutan eksekusi apalagi logika percabangan ketika terjadi tabrakan data di lapangan.

---

## Model Bukan Sekadar Gambar Penghias Laporan

Melihat tumpukan berkas dan layar Aris yang berantakan sore itu mengingatkan gue pada materi kuliah yang lagi gue pelajari tentang *Model-Driven Engineering* atau MDE. Dalam pendekatan MDE, model tidak lagi diposisikan sebagai dokumentasi sampingan yang digambar buru-buru demi memenuhi syarat penyerahan proyek, melainkan dijadikan artefak utama pengembangan. Dari model yang presisi secara struktural dan perilaku, tool MDE bisa menghasilkan kerangka kode dan logika validasi secara otomatis.

Tapi melihat realitas kantor konsultan properti tempat gue bekerja, gue makin paham kenapa pendekatan model-sentris ini sering kali layu sebelum berkembang. Hambatan terbesarnya hampir tidak pernah berakar pada teori pemodelan yang rumit, melainkan pada budaya kerja dan disiplin manusia di dalamnya. 

Untuk membuat MDE atau pemodelan formal berjalan, sebuah organisasi harus rela menginvestasikan waktu yang mahal untuk mendefinisikan bisnis proses mereka secara rigid sebelum baris kode pertama ditulis. Mereka harus sepakat bahwa status *dipesan* itu memiliki konsekuensi hukum dan finansial yang mutlak, bukan sekadar opsi fleksibel yang bisa diakali lewat kolom obrolan manual demi mengejar target komisi akhir bulan.

Sistem kami gagal bukan karena diagram kelasnya kekurangan kotak entitas, melainkan karena tim proyek saat itu memperlakukan diagram pemodelan hanya sebagai formalitas administrasi laporan. Begitu sistem selesai dikodekan dan dipakai jualan, diagramnya dibuang ke lemari arsip, sementara aplikasinya dibiarkan tumbuh liar mengikuti kompromi-kompromi jangka pendek di ruang rapat. Diagram yang tidak pernah dijadikan rujukan untuk mengambil keputusan teknis pada akhirnya cuma menjadi artefak mati yang mengabadikan ilusi bahwa sistem kantor sedang baik-baik saja.

---

## Tiga Hal yang Masih Nyangkut di Kepala Gue

Melihat kisruh di lantai 28 yang akhirnya diselesaikan secara darurat lewat surel permohonan maaf ke salah satu klien korporat, gue mencatat beberapa kegelisahan teknis yang rasanya relevan banget sama materi kuliah yang lagi gue pelajari:

1. Ketika sebuah sistem sudah terlanjur berjalan dengan data historis yang kotor akibat ketiadaan mesin status formal, bagaimana strategi terbaik untuk merancang dan menyisipkan *behavioral model* baru tanpa harus membekukan seluruh operasional bisnis yang sedang aktif?
2. Di batas mana kita menentukan bahwa sebuah perubahan status membutuhkan pemodelan *state machine* yang kaku dengan aturan validasi ketat, dan di titik mana kita cukup menyerahkannya pada fleksibilitas input pengguna agar alur kerja di lapangan tidak tercekik birokrasi sistem?
3. Seandainya tim bisnis tetap bersikeras meminta penambahan fitur notifikasi interaktif untuk meredam kepanikan operasional, bagaimana kita mendesain *interaction model* yang elegan agar fitur tersebut tidak sekadar menjadi tambal sulam di permukaan, melainkan benar-benar mencerminkan transisi data yang valid di lapisan arsitektur paling bawah?

Layar proyektor di ruang rapat akhirnya dimatikan setelah Vina sepakat membagi jadwal pertemuan untuk kedua klien itu secara terpisah. Aris mulai membuka lembar kerja baru untuk membersihkan ribuan baris teks bebas di kolom keterangan unit, sementara gue membereskan buku catatan sambil menunggu lift turun menuju lobi yang mulai lengang.

Salam hangat dari sudut meja kerja yang masih berantakan,

Nik
