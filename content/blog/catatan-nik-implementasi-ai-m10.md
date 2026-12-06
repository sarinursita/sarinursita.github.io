---
title: "Catatan Nik: Tagihan Sewa GPU, Janji Manis Vendor, dan Kalimat Sarkas yang Dikira Pujian"
subtitle: "Gue duduk di rapat demo vendor yang bisa bikin dua kalimat mirip kelihatan sekembar, tapi tetap nggak bisa bedain pujian sama keluhan."
type: blog
date: 2026-12-08T05:00:00+07:00
draft: true
ws_chat: 1785
ws_msg: 22166
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "implementasi-artificial-intelligence", "word-embedding", "catatan-nik"]
summary: "Gue baru aja nonton demo vendor yang bilang modelnya paham makna kata, terus ngekasih skor positif ke keluhan parkiran basement yang banjir dua hari. Yang salah bukan cuma modelnya, tapi cara gue dan Aris ngukur hasilnya."
hook: "Model yang bisa nebak dua kalimat mirip artinya belum tentu bisa bedain pujian dari keluhan."
---

Layar proyektor di ruang rapat lantai 28 masih menyala terang waktu konsultan vendor kecerdasan buatan itu tersenyum lebar. Di slide presentasinya, terpampang grafik tiga dimensi penuh titik-titik warna-warni yang saling mengelompok rapi. Mas Dion, representatif vendor yang dari tadi gemar menyelipkan istilah teknis tingkat tinggi, memamerkan dua kalimat ulasan penyewa gedung: *"Pendingin ruangan di lobi sangat sejuk"* dan *"AC resepsionis dingin banget"*. Di layar, kedua kalimat itu otomatis terpetakan saling menempel dengan skor kesamaan sembilan puluh delapan persen.

Vina langsung menoleh ke arah perwakilan klien korporat kami sambil menyilangkan kaki, memasang senyum *business development* andalannya. Vina berbisik cukup keras supaya seisi meja dengar, bilang kalau sistem berbasis *deep learning* yang mereka tawarkan ini jauh melompati model *machine learning* jadul yang minggu lalu dirakit tim internal. Katanya, kecerdasan buatan yang sekarang disewa perusahaannya bakal benar-benar paham keluhan penyewa gedung secara mendalam, bukan cuma menghafal kata kunci seperti anak SD belajar mengeja.

Aris, yang duduk di sebelah gue sambil memegang cangkir kopi dingin, udah mulai gelisah di kursinya. Dia tahu persis, model TF-IDF yang dia bangun tempo hari memang diprotes karena kaku, tapi angka sewa komputasi GPU berbasis cloud yang diajukan vendor ini setara biaya langganan perangkat lunak kantor selama satu semester.

Mas Dion kemudian membuka sesi pembuktian langsung. Dia meminta satu contoh ulasan asli dari sistem keluhan gedung klien untuk dimasukkan ke kotak uji model mereka. 

Gue melirik tumpukan dokumen ulasan fisik yang baru diambil Aris dari meja resepsionis lantai dasar. Gue ambil satu keluhan penyewa lantai lima belas yang ditulis di lembar survei: *"Pelayanan sekuriti dan resepsionis sih mantap, fasilitas lift juga kinclong, tapi parkiran basement banjir dua hari berturut-turut dan pengelola gedung nggak pernah peduli sama komplain kami."*

Mas Dion mengetik ulasan panjang itu ke antarmuka demo dengan percaya diri, lalu menekan tombol enter. Tiga detik kemudian, lampu indikator di layar berkedip hijau terang. Hasil analisis sentimen keluar dengan huruf tebal: **Positif (94%)**.

Ruang rapat mendadak hening. Vina terdiam, menatap layar dengan mata membelalak tipis. Klien kami mengernyitkan dahi sambil membenahi letak kacamatanya. Mas Dion berdeham canggung, buru-buru menyalahkan koneksi internet gedung yang katanya sempat melambat saat inferensi berjalan. Tapi gue dan Aris tahu masalahnya bukan di kabel LAN atau latensi jaringan. Masalahnya ada di dalam kepala model yang mereka agung-agungkan itu.

---

## Ilusi Vektor Rapat dan Jebakan Kata yang Saling Bertetangga

Waktu sesi rapat diskors untuk rehat makan siang, Aris langsung menarik kursi kerjanya mendekat ke meja gue di sudut lantai 28. Jari-jarinya gemetar waktu membuka terminal Python di laptopnya. Aris panik bukan main karena Vina sempat membisikinya di lorong pantry: kalau vendor ini gagal membuktikan kemampuannya hari ini, tanggung jawab pembenahan model sentimen gedung kembali jatuh ke pundak Aris sebelum akhir pekan.

Kelemahan eksperimen TF-IDF Aris di catatan belajar kita sebelumnya memang nyata. Representasi matriks frekuensi kata klasik memperlakukan setiap kata sebagai entitas yang berdiri sendiri di ruang hampa. Di mata TF-IDF, kata "dingin" dan kata "sejuk" itu orthogonal, alias sama sekali tidak punya hubungan keluarga. Kalau penyewa menulis komplain pakai kata "gerah", lalu data latih Aris cuma punya kata "panas", model klasik Aris bakal buta total karena jarak kedua kata itu dianggap tak terhingga. 

Vendor tadi mencoba menyelesaikan masalah ini dengan *word embedding*. Alih-alih merepresentasikan kata sebagai angka frekuensi yang jarang dan terisolasi, teknik penanaman kata ini memetakan setiap kata menjadi vektor padat berdimensi rendah, biasanya antara seratus sampai tiga ratus dimensi. 

Konsep dasarnya brilian: kata-kata yang sering muncul dalam konteks kalimat yang serupa akan ditarik saling mendekat di ruang geometris. Arsitektur seperti Word2Vec atau GloVe belajar dari miliaran korpus teks untuk memahami bahwa "sejuk" bertetangga dekat dengan "dingin", sementara "lift" berteman akrab dengan "eskalator".

Masalahnya, vendor tersebut cuma memakai *embedding layer* sederhana yang dirata-rata untuk seluruh kalimat. Pendekatan kantong kata tertanam ini memang menangkap kesamaan makna kata per kata, tapi tetap membuang urutan kalimat ke tong sampah. 

Waktu ulasan penyewa tadi masuk, vektor kata "mantap", "pelayanan", "fasilitas", dan "kinclong" berkumpul jadi satu kelompok besar bermuatan positif. Bobot positif itu menjumlah secara masif dan menenggelamkan kata "banjir". Model itu melihat sekumpulan kata indah yang berdekatan di ruang vektor, tanpa tahu siapa yang melakukan apa kepada siapa. Model itu mabuk oleh kepadatan vektor positif, tanpa sadar esensi ulasannya adalah kemarahan pada air yang menggenang di lantai bawah tanah.

---

## Singkatan Acak, Typo Parkiran, dan Penyelamat Bernama FastText

Begitu sesi istirahat selesai, Aris mencoba menguji dataset mentah dari gedung klien yang isinya empat ratus ulasan riil penyewa apartemen dan perkantoran ke API milik vendor. Hasilnya semakin berantakan. Di atas kertas, akurasi global yang dipamerkan vendor mencapai sembilan puluh persen saat memakai kalimat baku berbahasa Indonesia. Tapi begitu berhadapan dengan ketikan jari manusia yang sedang emosi di jam pulang kantor, performanya terjun bebas.

Ulasan penyewa di gedung klien nggak ditulis kayak artikel surat kabar. Teks komplain kantor itu penuh dengan kata-kata seperti *"AC-nya g bs nyala bgt"*, *"lift zonk parah"*, atau *"bocor ga kelar2 dr minggu lalu"*.

Di sinilah model embedding standar milik vendor kebentur tembok tebal bernama *Out-of-Vocabulary* alias OOV. Model Word2Vec atau GloVe konvensional melihat kata sebagai satu unit utuh yang saklek. Kalau kata *"bcor"* atau *"nyalaaa"* tidak ada di dalam kamus kosakata saat model awal dilatih di korpus raksasa, kata tersebut otomatis dibuang atau diubah menjadi token tak dikenal. Informasi penting tentang kerusakan fasilitas lenyap begitu saja hanya gara-gara si penyewa mengetik sambil terburu-buru menuruni tangga darurat.

Gue menyenggol bahu Aris, memintanya membuka dokumentasi pustaka pengolahan teks berbasis sub-kata yang sempat gue baca sepintas di modul komputasi cerdas tempo hari: FastText. 

FastText tidak memandang kata sebagai batu bata utuh yang tak bisa dipecah. Model ini membedah setiap kata menjadi potongan-potongan karakter *n-gram*. Kata seperti "kelar2" atau kesalahan tik seperti "prakir" tetap dipecah menjadi irisan karakter kecil yang membentuk akarnya. 

Vektor akhir sebuah kata dibangun dari penjumlahan vektor irisan-irisan karakter tersebut. Makanya, saat penyewa menulis *"bocor2"* atau *"kebocoran"*, FastText masih bisa menangkap representasi morfem dasarnya dan menempatkan kata aneh itu sangat dekat dengan konsep kebocoran air. 

Aris buru-buru memasang pustaka tersebut di ruang kerja lokalnya, menggantikan representasi kata milik vendor dengan pembobotan berbasis sub-kata. Hanya dalam waktu dua puluh menit, ulasan dengan singkatan *"bgt"* dan *"zonk"* mulai terbaca maknanya. Tapi itu baru menyelesaikan setengah dari persoalan, karena masih ada satu monster lagi di dalam struktur kalimat Indonesia: negasi.

---

## Urutan yang Hilang dan Usaha Mengajari Mesin Berpikir Dua Arah

Kata yang bermakna sama sudah bisa saling kenal. Typo dan singkatan gaul SCBD sudah tertangani oleh pecahan sub-kata. Tapi waktu ulasan *"pengelola gedung nggak pernah peduli"* dilempar ke sistem, modelnya tetap saja memuntahkan sentimen netral cenderung positif. Kata "peduli" punya bobot positif yang terlalu harum di ruang vektor, sementara partikel "nggak" dan "pernah" cuma dianggap kata tugas pelengkap penderita.

Di titik ini, gue sadar kami nggak bisa cuma mengandalkan representasi statis. Bahasa manusia itu terikat oleh waktu dan linimasa urutan baca. Kita butuh arsitektur yang punya ingatan terhadap apa yang baru saja lewat.

Untuk menangkap urutan tersebut, dunia pemrosesan teks berpindah ke jaringan syaraf tiruan rekuren atau *Recurrent Neural Network*. Model ini memproses kata satu per satu secara berurutan, sambil membawa status tersembunyi yang berfungsi sebagai memori sementara dari kata-kata sebelumnya. 

Namun, model rekuren dasar punya penyakit lupa ingatan kalau jarak antara kata negasi dan kata sifatnya terlalu jauh. Kalimat seperti *"Gedung ini sebetulnya sangat megah, mewah, strategis, tapi sama sekali tidak aman"* sering kali kehilangan konteks kata "tidak" karena memorinya sudah keburu memudar tergerus langkah pemrosesan.

Penyakit lupa ingatan itu diatasi oleh arsitektur *Long Short-Term Memory* alias LSTM. Di dalam unit LSTM, ada gerbang-gerbang logika matematis: gerbang lupa untuk membuang informasi masa lalu yang tidak relevan, gerbang masukan untuk menyimpan informasi baru, dan gerbang keluaran untuk menentukan status memori berikutnya. 

Bahkan ketika model diperluas menjadi dua arah, membaca kalimat dari kiri ke kanan sekaligus dari kanan ke kiri, posisi kata "nggak pernah" langsung mengunci kata "peduli" di depannya. Kata "peduli" yang tadinya bernilai positif langsung dibalik polaritasnya menjadi kritik tajam karena ada jejak kata ingkar yang mendampinginya dalam rantai pemrosesan.

Sore hari menjelang jam lima, Aris berhasil merakit pipa pemrosesan sederhana: representasi teks berbasis sub-kata yang dialirkan ke lapisan model urutan dua arah, lalu disetel halus menggunakan data ulasan berlabel milik kantor kami yang jumlahnya tidak seberapa itu. 

Skor ulasan keluhan parkiran basement yang tadi siang bikin malu seketika berbalik: model Aris melabelinya sebagai **Negatif (89%)**. Ulasan sarkas dan komplain bercabang yang mengandung bantahan berhasil ditangkap dengan tepat.

Vina yang melihat perubahan angka itu langsung tersenyum puas, menepuk pundak Aris kencang-kencang sambil berkata bahwa besok pagi hasil kerja ini bakal dia presentasikan langsung ke direksi klien sebagai produk kecerdasan buatan siap pakai racikan tim internal. 

Gue menatap Aris yang wajahnya langsung pucat pasi. Menang sebagian di demo teknis internal bukan berarti tim gue siap meluncur ke medan produksi. Data berlabel yang dikumpulin Aris baru empat ratus baris. Melatih model berbasis urutan dengan arsitektur dalam di atas data sekecil itu punya risiko *overfitting* yang mengerikan: modelnya cuma pintar menghafal pola komplain empat ratus orang kemarin, tapi bisa mendadak linglung waktu menerima komplain gaya baru minggu depan. 

Belum lagi masalah ketidakseimbangan kelas. Sembilan puluh persen keluhan penyewa isinya makian dan komplain fasilitas, sementara ulasan pujian murni cuma segelintir. Mengukur performa cuma dari satu angka akurasi agregat seperti yang dipamerkan vendor tadi siang adalah ilusi paling berbahaya di industri ini.

Laptop gue tutup saat jarum jam menyentuh angka enam lewat sepuluh. Dari jendela kaca besar di lantai 28, kemacetan Jalan Sudirman mulai memadat jadi garis-garis lampu merah yang tak bergerak. Sebelum gue melangkah keluar menuju lobi untuk mengejar jadwal kepulangan, ada beberapa kegelisahan teknis yang dari tadi sore berputar di kepala gue dan rasanya krusial buat bahan diskusi kita berikutnya:

1. Kalau lo dihadapkan pada data ulasan teks yang jumlahnya sangat terbatas (kurang dari seribu dokumen) tapi sarat dengan istilah slang dan singkatan daerah, keputusan arsitektur apa yang bakal lo ambil: memaksakan *fine-tuning* model bahasa besar pra-latih yang boros komputasi, atau memakai kombinasi representasi sub-kata dengan model urutan yang lebih ringan? Apa dasar kompromi teknis dan biayanya?
2. Bagaimana lo merancang skema evaluasi performa model sentimen saat distribusi kelas ulasan sangat timpang (keluhan fasilitas jauh lebih dominan dibanding pujian), agar tim bisnis tidak terbuai oleh satu angka akurasi semu yang menipu?
3. Di luar arsitektur jaringan syaraf tiruan, mekanisme penanganan teks seperti apa yang paling realistis lo pasang di tahap awal pembersihan data untuk menjinakkan kata negasi majemuk (seperti "nggak pernah tidak bocor"), tanpa harus membakar anggaran sewa GPU berdaya tinggi?

Lampu lorong kantor sudah mulai dimatikan separuh, menyisakan deretan meja kosong dan dengung pendingin ruangan sentral yang pelan-pelan meredup.

Salam dari lantai dua puluh delapan yang mulai temaram,

Nik
