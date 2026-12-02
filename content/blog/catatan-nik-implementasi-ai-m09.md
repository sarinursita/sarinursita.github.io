---
title: "Catatan Nik: Bintang Tiga yang Bikin Model AI Pingsan"
subtitle: "Gue kira bikin mesin pembaca keluhan klien itu soal algoritma, ternyata setengah kerjaannya berantem sama singkatan WhatsApp dan bintang tiga."
type: blog
date: 2026-12-02T12:55:27.114911+07:00
draft: false
ws_chat: 1759
ws_msg: 22068
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "implementasi-artificial-intelligence", "analisis-sentimen", "catatan-nik"]
summary: "Gue lagi bantu Aris bikin analisis sentimen dari tumpukan ulasan penyewa gedung. Akurasi sembilan puluh persen di laptopnya jebol begitu ketemu ulasan campur bahasa, dan biang keroknya bukan modelnya, tapi teksnya yang belum dibersihkan."
hook: "Model yang hafal kata ramah bisa kelihatan pintar sampai ada penyewa yang mengeluh panjang sambil tetap ngasih bintang tiga."
---

Layar monitor kedua gue sore ini isinya baris ke-1.402 dari sebuah *spreadsheet* usang. Bunyi teksnya bikin gue melotot: *"AC lobi gedung bocor parah sampe karpet bau apek, tp mas agennya ramah bgt jd gpp deh."* Di kolom sebelahnya, ada angka rating: 3.

Aris duduk di seberang meja gue di kantor lantai 28 SCBD, mukanya udah kusut banget kayak kertas tisu kena tumpahan kopi. Di samping laptopnya, ada coretan spidol di papan tulis kecil: *Sentiment Analysis Pipeline for Client Retention*. Ide ini awalnya meletup dari Vina. Minggu lalu, Vina dengan senyum lebarnya yang khas orang *business development* bilang di depan manajemen kalau tim kami lagi menyiapkan *AI-driven sentiment engine* buat membaca ribuan ulasan penyewa gedung komersial kami. Vina butuh satu metrik manis buat bahan jualan ke calon investor: tingkat kepuasan tenant berbasis *machine learning*.

Masalahnya, beban eksekusi jatuh ke pundak Aris. Dan Aris, dengan segala kepolosan analis junior yang belum genap dua bulan megang data hidup, langsung menelan mentah-mentah arsip ulasan lima tahun terakhir. Termasuk tumpukan data peninggalan era Bram yang formatnya berantakan dan nggak pernah dibersihkan sama sekali. 

Aris sempat bangga karena model yang dia latih di laptopnya menghasilkan akurasi sembilan puluh persen saat evaluasi awal. Tapi begitu diuji pakai ulasan penyewa bulan ini, hasil prediksinya berantakan total. Keluhan soal kebocoran pipa dan lift macet malah diklasifikasikan sebagai sentimen positif cuma gara-gara ada kata "ramah" dan bintang tiga.

---

## Teks Mentah Itu Bukan Angka, Ris

Gue narik kursi ke dekat meja Aris waktu dia mulai frustrasi mau menghapus semua ulasan yang bintang tiga. Dia mikir bintang tiga itu anomali yang ngerusak data. Padahal masalah utamanya bukan di angka tiga itu, melainkan cara dia memperlakukan teks ulasan manusia seolah-olah itu data tabel keuangan yang rapi.

Komputer nggak bisa membaca curhatan manusia secara langsung. Mesin cuma paham matriks angka. Sebelum kita bisa menyuruh algoritma menebak apakah sebuah kalimat bernada puas atau ngamuk, ada jembatan panjang yang harus dibangun lewat *preprocessing* teks. Ini tahap paling kotor, paling memakan waktu, tapi paling menentukan hidup-matinya model kita.

Aris melewatkan fondasi ini karena langsung memasukkan teks mentah ke fungsi pemodelan. Langkah awal yang seharusnya dilewati adalah *cleaning*, yaitu membuang karakter yang nggak punya nilai semantik buat klasifikasi sentimen, seperti tanda baca ganda, tautan, atau *emoticon* aneh yang korup saat diekspor dari sistem *legacy*. 

Dari teks yang bersih, proses dilanjutkan ke *tokenisasi*. Di tahap ini, kalimat panjang dipotong-potong menjadi unit-unit kata individual yang disebut *token*. Potongan kata ini kemudian disaring lagi lewat *stopword removal*. Kata-kata fungsional seperti "di", "ke", "dari", atau "yang" biasanya dibuang karena frekuensi kemunculannya sangat tinggi tapi sama sekali nggak membawa informasi sentimen. 

Setelah kata-kata parasit itu hilang, kita masih punya masalah dengan variasi bentuk kata. Kata "menyewakan", "disewa", dan "penyewa" pada dasarnya merujuk pada satu konsep yang sama. Di sinilah teknik *stemming* atau *lemmatization* masuk buat memotong imbuhan dan mengembalikan kata ke bentuk akarnya. 

Gue nunjukin ke Aris satu baris keluhan klien yang isinya campur aduk bahasa Indonesia santai, istilah properti, dan singkatan khas WhatsApp: *"maintenance fee udh naik tp service ga bgs bgt"*. Kalau teks kayak gini nggak dibersihkan lewat kamus normalisasi dan *stemming*, kata "ga", "tdk", dan "tidak" bakal dianggap sebagai tiga entitas yang sama sekali berbeda oleh mesin.

---

## Dari Kata Menjadi Bobot Matematis

Setelah teks berubah jadi kumpulan kata dasar yang bersih, tantangan berikutnya muncul: bagaimana caranya kata-kata ini bisa dibaca oleh algoritma matematika? Kita butuh representasi numerik. 

Pendekatan paling primitif yang sempat dicoba Aris adalah *Bag-of-Words*. Di metode ini, mesin cuma membuat daftar seluruh kosakata unik yang ada di semua ulasan, lalu menghitung berapa kali sebuah kata muncul di setiap baris ulasan tanpa peduli urutan katanya. Masalahnya, ulasan properti kantor kami selalu dipenuhi kata-kata umum seperti "gedung", "lantai", "kantor", atau "unit". Kata-kata itu muncul di hampir setiap baris ulasan, baik ulasan positif maupun negatif. Akibatnya, representasi *Bag-of-Words* bikin vektor data jadi padat oleh kata-kata yang sebenarnya nggak membedakan rasa puas atau kecewa.

Gue minta Aris beralih ke representasi yang lebih cerdas, yaitu TF-IDF, singkatan dari *Term Frequency-Inverse Document Frequency*. 

TF-IDF bekerja dengan cara yang sangat elegan untuk kasus teks bisnis. Bagian *Term Frequency* mengukur seberapa sering suatu kata muncul dalam satu ulasan tertentu. Tapi kehebatannya ada pada pengali *Inverse Document Frequency*, yang memberikan penalti atau bobot rendah pada kata-kata yang muncul di terlalu banyak ulasan lain di seluruh korpus dokumen. 

Sebaliknya, kata-kata spesifik yang jarang muncul di ulasan lain tetapi muncul berkali-kali di ulasan tertentu, misalnya kata "bocor", "sengketa", "strategis", atau "berisik", bakal mendapatkan nilai bobot TF-IDF yang sangat tinggi. Lewat pembobotan ini, teks ulasan resmi berubah menjadi vektor angka berdimensi tinggi yang benar-benar menonjolkan kata-kata bermuatan emosi atau masalah substantif, bukan sekadar kata formalitas gedung perkantoran.

---

## Ilusi Akurasi dan Dalil "No Free Lunch"

Waktu vektor TF-IDF Aris sudah terbentuk rapi, dia mulai bereksperimen dengan algoritma klasifikasi. Di praktikum kampus gue diajarin beberapa model klasik yang sangat efisien untuk data teks tanpa perlu menyalakan komputasi awan yang mahal. Scikit-learn di laptop kantor sebenernya udah lebih dari cukup.

Aris mencoba Naive Bayes sebagai *baseline*. Algoritma ini bekerja berdasarkan teori probabilitas bersyarat dengan asumsi independensi antar kata. Kelebihannya luar biasa cepat saat dilatih dan sering kali sangat tangguh buat klasifikasi teks sederhana. Skor F1 yang didapat Naive Bayes di data Aris mencapai 0,85. 

Tapi Aris belum puas. Dia mencoba *Support Vector Machine* atau SVM dengan kernel linear. Algoritma SVM bekerja dengan mencari bidang pemisah berdimensi tinggi (*hyperplane*) yang memaksimalkan jarak antar kelas sentimen. Karena representasi teks TF-IDF biasanya menghasilkan ribuan fitur kata yang tersebar renggang (*sparse high-dimensional space*), SVM linear sering kali jadi juara bertahan di tugas pemrosesan teks alami. Benar saja, skor F1 Aris melonjak jadi 0,91. Dia juga sempat mencoba *Random Forest*, yang menggunakan kumpulan pohon keputusan, dan menghasilkan F1 di angka 0,89.

Di atas kertas, SVM kelihatan seperti pemenang mutlak. Aris hampir saja mematenkan model SVM ini ke dalam laporan buat deck presentasi Vina. Tapi gue tahan tangannya.

Gue ingatkan dia pada prinsip fundamental yang gue pelajari di kelas minggu ini: *No Free Lunch theorem*. Nggak ada satu model tunggal yang secara universal selalu paling unggul untuk segala jenis distribusi data. Skor F1 0,91 milik SVM itu diperoleh dari data latih dan uji yang labelnya ditarik otomatis dari bintang ulasan klien masa lalu.

Di sinilah letak jebakannya. Rating bintang adalah label yang bias. Banyak penyewa gedung kami yang orang Indonesia asli bersikap sungkan. Mereka ngasih bintang 4 atau 3 karena menghargai satpam atau agen lapangan, padahal isi teks ulasannya penuh sumpah serapah soal eskalator mati dan toilet kotor. Begitu model SVM yang kelihatannya superior itu diuji dengan data ulasan baru yang belum pernah dilihat sebelumnya, angka presisi untuk mendeteksi komplain anjlok parah. Modelnya tertipu oleh korelasi palsu antara kata-kata sopan dengan label bintang tinggi.

Kecepatan Naive Bayes, ketajaman ruang batas SVM, atau kemudahan interpretasi *Random Forest* nggak ada artinya kalau kita cuma memuja akurasi tanpa membedah *precision* dan *recall* per kelas sentimen. Buat tim operasional gedung, kesalahan paling fatal adalah *false negative*, yaitu saat komplain keras dari penyewa beranggaran besar terdeteksi sebagai sentimen netral atau positif cuma karena penyewanya memakai bahasa yang terlalu santun.

Menjelang jam tujuh malam, Aris akhirnya sadar kalau pekerjaan bikin AI bukan cuma soal pamer *import* pustaka Python dan skor metrik tinggi di *slide* rapat. Dia mulai menyisir ulang data pelabelan manual bersama gue, memisahkan ulasan ambigu berbintang tiga ke dalam pengujian tersendiri, dan merancang ulang alur *cross-validation* yang lebih masuk akal.

---

## Menurut lo gmn? 🤔

1. Dalam kasus ulasan bernada campur aduk seperti *"AC lobi gedung bocor... tp mas agennya ramah bgt jd gpp"*, menurut lo apakah bintang 3 sebaiknya dibuang dari data latih sentimen biner (positif/negatif), atau tetap dipertahankan dengan perlakuan label khusus? Apa trade-off bisnisnya buat tim retensi klien?
2. Kalau lo di posisi Aris yang harus memilih antara model Naive Bayes (cepat, F1 0,85) dan SVM linear (komputasi lebih berat, F1 0,91), metrik mana di antara *precision* atau *recall* untuk kelas negatif yang bakal lo prioritaskan agar tim operasional gedung nggak kecolongan komplain fatal?
3. Kalau lo yang dikasih tugas merapikan teks ulasan yang campur bahasa dan penuh singkatan, mana yang lo kerjain lebih dulu: normalisasi singkatan atau *stemming*? Apa yang bakal lo bayar kalau urutannya kebalik?

---

Gue baru aja selesai merapikan berkas di meja dan mematikan layar monitor saat suara petugas kebersihan lantai 28 mulai terdengar mendorong troli di lorong luar. Udara malam di dalam ruangan kantor mulai terasa pengap karena pendingin sentral gedung sudah dimatikan otomatis sejak pukul enam tadi.

Koleksi playlist jazz santai gue pasang di earphone buat nemenin perjalanan pulang ke stasiun.

Sampai jumpa di catatan berikutnya. Gerbong komuter jam segini nggak pernah kasihan sama yang telat.

Nik
