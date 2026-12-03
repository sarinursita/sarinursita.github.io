---
title: "Catatan Nik: Ketika Angka Pesanan Minta Dibungkus Sistem Pendukung Keputusan"
subtitle: "Gue diminta bikin alat bantu keputusan buat membenarkan satu angka yang Vina sudah sebut ke klien, dan jawabannya bukan yang dia mau dengar."
type: blog
date: 2026-12-03T10:23:12.015788+07:00
draft: false
ws_chat: 1771
ws_msg: 22096
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "smart-information-system", "decision-support-system", "catatan-nik"]
summary: "Vina sudah menyebut angka kenaikan harga sewa ke klien sebelum tim analisis dimintai hitungan, dan sistem pendukung keputusan yang dia mau cuma buat menstempel angka itu. Gue bongkar empat fase keputusan, tiga elemen intinya, dan kenapa fase penerapan yang paling sering gagal."
hook: "Alat bantu keputusan yang dipesan setelah keputusannya diambil cuma bisa menghasilkan satu hal: pembenaran."
---

Spidol hitam di tangan Vina berdecit keras di atas *whiteboard* ruang rapat lantai 28. "Empat belas koma lima persen," katanya tanpa menoleh. Dia melingkari angka itu dua kali, tebal dan mantap, dengan gaya khas *head of sales* yang baru saja memenangkan obrolan makan siang di Pasific Place. 

Gue dan Aris cuma bisa saling lirik di ujung meja. Masalahnya sepele tapi mematikan: Vina sudah melempar angka kenaikan harga sewa itu ke perwakilan pemilik gedung perkantoran mega-proyek yang kami pegang, persis sebelum tim valuasi sempat membuka satu pun baris data historis. Sore harinya, waktu kami tarik ke meja kerja, Vina menepuk pundak Aris sambil tersenyum santai. "Ris, tolong masukin ke *dashboard* rekomendasi ya. Bikin simulasi yang nunjukin kalau angka 14,5 persen itu kalkulasi paling optimal dari sistem kita. Biar pas Mas Danu dan bosnya minta pertanggungjawaban, kita bisa bilang ini hasil *Decision Support System*."

Gue langsung memijat pelipis. Istilah *Decision Support System*, atau DSS, yang minggu ini gue pelajari justru mendadak terasa getir di lidah, Sar. DSS diciptakan buat membantu manusia waras mengambil keputusan di situasi rumit, bukan jadi tukang stempel digital buat menjustifikasi janji manis orang jualan yang terlanjur tergelincir di depan klien.

---

## Lompat Indah dari Angka Pesanan: Fase Simon yang Dibalik Punggung

Herbert Simon puluhan tahun lalu merumuskan empat fase pengambilan keputusan yang rapi: *intelligence*, *design*, *choice*, dan *implementation*. Fase pertama, *intelligence*, menuntut kita mengumpulkan data mentah, mendengarkan sinyal pasar, dan merumuskan apa sebenarnya masalah yang sedang dihadapi. Fase kedua, *design*, adalah ruang bermain untuk merancang berbagai alternatif solusi, membangun model hubungan sebab-akibat, dan menetapkan kriteria penilaian. Masuk ke fase ketiga, *choice*, barulah si pengambil keputusan memilih alternatif paling masuk akal berdasarkan bobot kriteria. Terakhir, *implementation*, mengeksekusi pilihan itu ke lapangan dan memonitor dampaknya lewat umpan balik.

Siklus itu aslinya berputar, Sar. Bersifat iteratif. Kalau di fase perancangan model alternatifnya terasa rapuh, kita balik lagi ke fase pencarian data. Kalau pas mau memilih ternyata kriterianya saling tabrakan, modelnya diperbaiki lagi. 

Tapi di lantai 28 kemarin, Vina melakukan manuver akrobatik yang menakjubkan. Dia melompati fase *intelligence* dan *design* dengan mata tertutup, langsung mendarat di fase *choice* dengan angka 14,5 persen di tangan, lalu memanggil tim analitik cuma buat memalsukan dua fase awal agar terlihat ilmiah. Masalah okupansi gedung yang sebenarnya sedang melandai di kawasan SCBD nggak pernah dirumuskan secara jujur. Yang ada cuma target komisi yang harus tercapai di kuartal empat.

Gue sempat menahan napas waktu Aris membuka laptopnya dan menunjukkan grafik tren okupansi penyewa kelas A yang mulai sensitif harga. Aris mencoba menjelaskan bahwa kenaikan di atas sembilan persen berisiko memicu eksodus penyewa lama. Vina cuma melambaikan tangan, santai sekali. Katanya, kalau algoritma atau kalkulasi di sistem cuma memunculkan angka sembilan persen, berarti parameter elastisitas harga di rumusnya yang kekecilan. Dia secara harfiah menyuruh kami merekayasa bobot model keputusan agar keluarannya pas dengan angka yang sudah dia janjikan ke Mas Danu.

Di titik itu, gue sadar betul betapa rapuhnya batas antara analisis objektif dan fabrikasi pembenaran. Sistem informasi secanggih apa pun bakal langsung kehilangan martabatnya begitu manusia yang mengendalikannya menolak fakta lapangan demi menyelamatkan muka.

---

## Tiga Elemen Inti yang Dipaksa Berdiri dengan Satu Kaki

Lo pasti ingat bab dasar yang gue pelajari, Sar, bahwa DSS itu bertumpu pada tritunggal yang tidak bisa dipisahkan: data, model keputusan, dan pengguna (*user*). Tiga elemen ini saling mengunci. Data menyediakan representasi realitas empiris, model menyediakan logika matematis atau relasional untuk memproses skenario, dan pengguna memegang kendali intuisi serta wewenang akhir. 

Kalau meminjam taksonomi Daniel Power, apa yang mau dibangun Vina ini masuk ke kategori *model-driven DSS*. Sistem ini bukan sekadar gudang penarik angka historis seperti *data-driven DSS*, melainkan mengandalkan manipulasi parameter finansial dan simulasi skenario buat melihat dampak kebijakan harga sewa terhadap pendapatan jangka panjang. Kekuatan utama *model-driven DSS* ada pada analisis sensitivitas: apa yang terjadi pada tingkat hunian kalau harga kita naikkan satu persen? Bagaimana kalau inflasi melonjak dua persen?

Aris, dengan segala kenaifan analis junior yang baru beberapa bulan menggantikan beban peninggalan era Bram dulu, akhirnya nekat. Gue dukung dia penuh. Alih-alih cuma menyajikan satu skenario tunggal pesanan Vina, kami begadang menyusun tiga skenario utuh ke dalam kalkulator model: skenario konservatif (kenaikan 7 persen), moderat (kenaikan 9,5 persen), dan skenario agresif milik Vina (kenaikan 14,5 persen).

Kami masukkan analisis sensitivitas di lembar terpisah. Di layar proyektor ruang rapat keesokan paginya, Aris membedah data itu dengan sangat tenang. Model menunjukkan kenyataan pahit: skenario agresif Vina cuma bisa unggul kalau dua asumsi surga terpenuhi sekaligus, yaitu tingkat okupansi gedung bertahan di angka 98 persen dan tidak ada satu pun penyewa jangkar (*anchor tenant*) yang meminta negosiasi ulang kontrak dalam dua tahun ke depan. Begitu sensitivitasnya diuji dengan asumsi moderat, misalnya satu penyewa lantai tiga seluas seribu meter persegi memutuskan pindah, angka 14,5 persen itu langsung membuat arus kas gedung anjlok lebih parah dibanding kalau kita menaikkan harga sewa di angka moderat.

Vina terdiam beberapa detik menatap grafik garis yang menukik merah di layar. Tapi namanya juga orang bisnis dengan jam terbang tinggi, dia nggak kehilangan akal. Dia tersenyum, menyandarkan punggung ke kursi kulitnya, lalu berkata, "Bagus banget analisisnya, Ris. Sangat komprehensif. Tapi klien kita kan optimis. Jadi kita pakai skenario agresif ini sebagai rekomendasi utama sistem, ya. Dua skenario lainnya kita simpan di lampiran internal saja."

Gue menelan ludah. Tiga elemen inti DSS tadi mendadak timpang. Datanya valid, modelnya presisi, tapi penggunanya memilih menutup mata pada kalkulasi risiko dan memaksakan kehendak subjektif.

---

## Matriks Keputusan Setengah Menang dan Jebakan Fase Implementasi

Gue tahu gue nggak bisa membatalkan angka yang sudah meluncur dari mulut Vina ke klien. Melawan frontal di depan direksi cuma bikin suasana tim jadi beracun. Akhirnya gue mengambil jalan tengah taktis, sebuah kemenangan kecil yang rasanya agak getir tapi penting buat menyelamatkan akal sehat tim kami ke depan.

Gue menyusun ulang tampilan antarmuka keputusan itu memakai *decision matrix* sederhana dengan kriteria jamak. Kami tetapkan bobot evaluasinya secara transparan: proyeksi pendapatan sewa kami beri bobot 40 persen, risiko kekosongan unit kami beri bobot 35 persen, dan stabilitas hubungan jangka panjang dengan penyewa kami beri bobot 25 persen. Di bawah matriks itu, gue buat satu lembar kerja khusus bertajuk "Lembar Asumsi Kritis". Di lembar itu tertulis dengan huruf tebal: *Rekomendasi skenario agresif 14,5 persen ini hanya valid apabila tingkat retensi penyewa mencapai 98 persen tanpa perpanjangan diskon operasional.*

Vina setuju menandatangani lembar itu karena di baris paling bawah, rekomendasinya tetap mencantumkan angka yang dia mau. Dia senang karena punya dokumen tebal berlabel DSS buat dibawa ke meja Mas Danu, dan gue sedikit bernapas lega karena jejak audit intelektual tim kami tercatat rapi. Kalau tiga bulan lagi gedung itu mendadak sepi seperti kuburan komersial, catatan di sistem menunjukkan bahwa kebobolan itu bukan karena model analitik kami yang rusak, melainkan karena ada manusia yang sengaja mengabaikan rambu-rambu sensitivitas.

Tapi cerita belum selesai sampai di situ, Sar. Di sinilah letak ironi terbesar dari materi Herbert Simon yang menyebutkan bahwa fase *implementation* adalah fase yang paling sering menjadi kuburan bagi sistem informasi.

Sistem simulasi keputusan yang kami bangun setengah mati dua malam berturut-turut itu akhirnya cuma jadi pajangan seremonial. Vina memakainya persis satu kali saat rapat resmi dengan dewan pemilik gedung. Setelah kesepakatan awal diteken di atas kertas bermeterai, alat itu tidak pernah disentuh lagi. Tim *leasing* operasional di lapangan, orang-orang seperti Mas Danu yang tiap hari berhadapan dengan calon penyewa yang menawar harga parkir dan biaya perawatan pendingin ruangan, sama sekali tidak pernah dilatih menggunakan matriks tersebut. 

Mereka nggak paham bagaimana cara membaca batas elastisitas sewa yang sudah dirumuskan Aris. Alhasil, fase implementasi berjalan pincang tanpa pelatihan, tanpa sosialisasi, dan tanpa mekanisme *monitoring* yang berjalan berkala. Sistem pendukung keputusan itu berubah menjadi artefak digital, bangkai perangkat lunak yang cuma dibuka kalau bos butuh justifikasi angka di hadapan pemegang saham.

Tadi sore waktu Dylan menelepon sebentar dari asramanya di Magelang cuma buat menanyakan kabar dan cerita nilai matematikanya yang naik, gue sempat merenung panjang menatap layar laptop yang masih menampilkan baris kode matriks Aris. Di kelas gue diajarkan teori indah tentang bagaimana sistem cerdas dan model analitik bisa memandu korporasi mengambil keputusan yang rasional dan terukur. Tapi di dunia nyata berlantai marmer SCBD, teknologi kerap kali cuma dijadikan bedak kosmetik untuk menutupi keputusan politik kantor yang sudah diketok palu sebelum komputer dinyalakan.

---

## Menurut lo gmn? 🤔

Nah, Sar, mumpung otak lo lagi tajam-tajamnya sehabis menyisir materi kuliah sistem informasi, coba bedah kekacauan di kantor gue ini pakai kacamata analitis lo:

1. Kalau sebuah organisasi secara struktural punya kecenderungan melompati fase *intelligence* dan *design* seperti yang dilakukan Vina, modifikasi arsitektur atau tata kelola seperti apa yang wajib dipasang pada sebuah DSS agar sistem tersebut tidak sekadar menjadi alat legitimasi keputusan yang bias (*confirmation bias engine*)?
2. Dalam klasifikasi Power, batas antara *model-driven DSS* dan *data-driven DSS* sering kali kabur di implementasi modern. Dari kasus simulasi kenaikan harga sewa gedung di atas, di titik mana integrasi data transaksi *real-time* dari tim lapangan seharusnya bisa memaksa model keputusan mengoreksi dirinya sendiri secara otomatis (*adaptive feedback loop*) sebelum bencana okupansi terjadi?
3. Kenapa menurut lo fase *implementation* hampir selalu menjadi titik paling rapuh saat memperkenalkan alat bantu keputusan baru ke tim operasional, dan parameter metrik apa yang paling konkret untuk mengukur apakah sebuah DSS benar-benar diadopsi atau cuma dipakai sebagai pajangan politis?

Gue baru mau melipat laptop dan menyeduh teh hangat kedua sebelum jam dinding menyentuh angka sepuluh malam. 

Secangkir teh peppermint hangat dari sudut meja,

Nik
