---
title: "Catatan Nik: Kuis Bintang Lima, Sulap Matriks Saaty, dan Pohon Terbalik di Lantai Dua Puluh Delapan"
subtitle: "Gue duduk di meja bundar lantai dua puluh delapan waktu Vina menyuruh Aris menjumlahkan lima kuesioner lalu membagi rata, dan dua jam kemudian parkir jadi bobot satu persen sementara harga sewa enam puluh persen."
type: "blog"
date: "2026-12-31T05:00:00+07:00"
draft: "true"
ws_chat: 1860
ws_msg: 22418
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "smart-information-system", "madm", "pembobotan-kriteria", "catatan-nik"]
summary: "Materi Smart Information System pertemuan 13 (KB2 Modul 8) soal metode pembobotan kriteria dalam MADM: direct weighting, rating berskala, pairwise comparison skala Saaty 1 sampai 9, Consistency Ratio di bawah 0,10, kerangka hierarki AHP, serta metode objektif Entropy dan CRITIC. Komite klien mengisi kuesioner skala satu sampai lima untuk lima kriteria, semua dinilai penting sehingga bobotnya rata semua di kisaran sembilan belas sampai dua puluh satu persen, lalu Aris diminta menghitung bobot objektif pakai Entropy dan kriteria parkir jatuh ke satu persen karena nilainya mirip di semua kandidat. Pairwise comparison diisi Aris sendirian tanpa nilai eigen dan Consistency Ratio-nya 0,34, dan hierarki AHP digambar belakangan supaya Gedung Cendana yang sudah dipilih direktur tetap menang. Gue juga bedah kenapa bobot yang diuji dari data tetap bisa menghapus kriteria yang paling penting buat klien."
hook: "Kertas kuesioner lima rangkap itu tergeletak di meja bundar lantai dua puluh delapan dengan pola centang yang nyaris seragam: kolom angka empat dan lima penuh spidol biru. Vina minta Aris menjumlahkan semuanya lalu bagi rata per kriteria."
---

Kertas kuesioner lima rangkap itu tergeletak di atas meja bundar ruang rapat lantai 28 SCBD dengan pola centang yang nyaris seragam: kolom angka empat dan lima penuh terisi spidol biru. 

Vina membolak-balik lembaran itu sambil mengetukkan kuku akriliknya ke meja marmer. Lima orang anggota komite dari pihak klien baru saja meninggalkan ruangan setelah sesi *brainstorming* penentuan kriteria gedung kantor baru mereka. Begitu pintu kaca tertutup rapat, Vina langsung menoleh ke arah Aris yang duduk kaku di depan laptopnya.

"Gampang ini, Ris," kata Vina enteng. "Lo tinggal jumlahin nilai dari lima orang itu, terus bagi rata per kriteria. Kalau total skor kriteria Biaya Sewa dapat 23 dari maksimal 25, ya persentasenya tinggal lo hitung proporsional. Beres, kan? Jadi deh bobot."

Gue yang lagi menyeruput kopi langsung menahan napas. Aris sempat bengong beberapa detik sebelum membuka spreadsheet miliknya. Sebagai orang yang duduk di tim valuasi sejak kepergian Bram, Aris tahu betul kalau menyulap angka preferensi menjadi bobot keputusan tidak sesederhana membagi nilai kuis majalah remaja. Tapi dorongan Vina yang serba cepat membuat anak itu buru-buru mengangguk pelan.

Masalah penentuan bobot dalam *Multi-Attribute Decision Making* (MADM) adalah jantung dari seluruh proses evaluasi. Lo boleh punya data alternatif seakurat mungkin, tapi kalau bobot kriterianya pincang, peringkat akhir yang keluar cuma ilusi matematika. Di kampus, kita sering disodori matriks yang bobot kriterianya sudah matang dalam bentuk vektor desimal yang kalau dijumlahkan hasilnya satu koma nol. Realitasnya di lapangan, angka nol koma sekian itu datangnya dari proses berdarah-darah yang rawan manipulasi.

---

## Rating Skala 1 Sampai 5 dan Jebakan Konsistensi yang Hilang

Langkah pertama yang diambil Vina adalah contoh klasik dari *rating berskala* yang disalahartikan sebagai *direct weighting* atau pembobotan langsung. Dalam pembobotan langsung, pengambil keputusan biasanya diminta langsung mengalokasikan nilai, misalnya membagi seratus poin ke lima kriteria. Sementara pada *rating berskala*, pengambil keputusan menilai tingkat kepentingan masing-masing kriteria secara mandiri, misalnya menggunakan skala Likert satu sampai lima.

Kelemahan fatal metode ini langsung kelihatan di spreadsheet Aris siang itu. Lima orang komite klien menganggap semua hal itu penting. Harga sewa mereka beri nilai lima karena anggaran lagi ketat. Lokasi mereka beri nilai lima karena prestise korporat. Luas area parkir mereka beri nilai empat koma delapan karena direksi mereka membawa mobil pribadi. Keamanan gedung mereka beri nilai lima. Keandalan genset cadangan mereka beri nilai empat koma lima.

Ketika semua kriteria dinilai penting, kuesioner itu kehilangan daya diskriminasi. Pengambil keputusan tidak dipaksa menghadapi *trade-off* atau kompromi nyata. Akibatnya, bobot yang dihitung dari rata-rata skala tersebut menghasilkan angka yang mirip-mirip: Biaya Sewa 21 persen, Lokasi 21 persen, Keamanan 20 persen, Luas Parkir 19 persen, Genset 19 persen. Tidak ada kriteria yang benar-benar memandu keputusan karena tidak ada prioritas yang berani dikorbankan.

Di sinilah metode perbandingan berpasangan atau *pairwise comparison* dari Thomas Saaty dalam *Analytic Hierarchy Process* (AHP) seharusnya masuk menyelamatkan akal sehat. Alih-alih menilai satu kriteria di ruang hampa, *pairwise comparison* memaksa pengambil keputusan membandingkan dua kriteria secara langsung menggunakan skala intensitas 1 sampai 9. Angka 1 berarti kedua kriteria sama pentingnya, angka 3 sedikit lebih penting, angka 5 jelas lebih penting, angka 7 sangat jelas lebih penting, hingga angka 9 yang berarti mutlak lebih penting. Skala genap 2, 4, 6, dan 8 dipakai sebagai nilai kompromi di antara dua tingkatan.

Ketika klien dipaksa memilih: mana yang lebih penting antara Biaya Sewa dan Luas Parkir, mereka tidak bisa lagi memberi nilai lima untuk keduanya. Mereka harus menetapkan posisi. Kalau Biaya Sewa dinilai 5 kali lebih penting dibanding Luas Parkir, maka secara matematis Luas Parkir bernilai 1/5 dibanding Biaya Sewa pada matriks perbandingan berpasangan.

Kelebihan utama metode Saaty bukan cuma pada ketajaman perbandingannya, melainkan pada keberadaan uji konsistensi logika pengambil keputusan. Manusia itu makhluk yang gampang plin-plan. Bisa saja dalam satu tarikan napas seseorang menyatakan Biaya Sewa lebih penting daripada Luas Parkir (A > B), lalu menyatakan Luas Parkir lebih penting daripada Genset (B > C), tapi saat ditanya hubungan Biaya Sewa dengan Genset, dia malah menjawab Genset jauh lebih penting daripada Biaya Sewa (C > A). Ini yang disebut inkonsistensi transitif.

Untuk mendeteksi inkonsistensi tersebut, AHP menghitung *Consistency Index* (CI) dari nilai eigen maksimum matriks, lalu membaginya dengan *Random Index* (RI) tabel standar untuk menghasilkan *Consistency Ratio* (CR). Ambang batas yang diterima secara luas adalah CR kurang dari atau sama dengan 0,10 alias sepuluh persen. Kalau nilai CR berada di atas sepuluh persen, berarti penilaian komite tersebut terlalu acak, kontradiktif, dan matriks perbandingannya wajib direvisi atau diulang dari awal.

Tebak apa yang terjadi di lantai 28 saat komite klien mulai mempertanyakan kenapa bobot rata-rata kuesioner mereka menghasilkan peringkat gedung yang tidak masuk akal? Vina panik, lalu menyuruh Aris membuat matriks *pairwise comparison* sendirian di mejanya tanpa melibatkan komite lagi. Aris mengisi angka-angka perbandingan itu dengan tebak-tebakan berdasarkan ingatannya saat mendengar obrolan rapat. Dia tidak pernah menghitung nilai eigen, apalagi *Consistency Ratio*. Ketika gue intip spreadsheet buatannya dan gue hitung manual nilai CR-nya, angkanya nangkring di 0,34. Itu artinya 34 persen penilaian Aris saling bertabrakan secara logika, tapi tabel itu tetap dicetak rapi untuk bahan paparan.

---

## Saat Variasi Data Membunuh Kriteria di Meja Hitung Entropy

Melihat angka-angka Aris yang goyah saat ditanya detail oleh salah satu perwakilan komite yang paham statistik, Vina langsung melempar jurus penyelamat berikutnya. 

"Kita pakai pendekatan sains murni aja, Ris," bisik Vina di lorong menuju pantry. "Hitung yang objektif dari data fisik gedung yang sudah kita survei. Biar klien nggak bisa debat karena angkanya keluar dari rumus, bukan dari opini orang."

Aris yang memang fasih dengan Python langsung menyalakan notebook miliknya. Dia beralih dari metode subjektif ke metode pembobotan objektif. Dua metode yang paling populer di ranah ini adalah *Entropy* dan *CRITIC* (*Criteria Importance Through Intercriteria Correlation*).

Metode subjektif seperti pembobotan langsung atau AHP menggali bobot dari persepsi, pengalaman, dan nilai-nilai yang dipegang oleh pembuat keputusan. Sebaliknya, metode objektif mengabaikan sama sekali apa yang disukai atau tidak disukai manusia. Metode objektif mengukur bobot murni dari perilaku data kinerja alternatif yang terkumpul di dalam matriks keputusan.

Metode *Entropy Shannon* mengukur seberapa banyak informasi yang terkandung di dalam suatu kriteria berdasarkan derajat dispersi atau penyebaran datanya. Logika dasarnya begini: semakin bervariasi nilai suatu kriteria di antara kandidat alternatif, semakin tinggi nilai kontras informasi kriteria tersebut dalam membedakan alternatif. Sebaliknya, kalau nilai suatu kriteria cenderung seragam atau mirip di semua alternatif, maka nilai entropinya mendekati satu, dan tingkat keberagaman (*diversity degree*) kriteria itu mendekati nol. Akibatnya, bobot kriteria tersebut dalam Entropy akan dihitung sangat kecil atau nyaris nol.

Sementara metode *CRITIC* melangkah sedikit lebih jauh. Selain memperhitungkan kontras data menggunakan standar deviasi dari setiap kriteria yang telah dinormalisasi, *CRITIC* juga memperhitungkan konflik antarkriteria melalui matriks korelasi linier. Kriteria yang memiliki standar deviasi tinggi dan berkorelasi rendah dengan kriteria lainnya akan dianggap membawa informasi unik yang bernilai tinggi, sehingga diberi bobot yang dominan.

Di atas kertas, metode objektif terdengar sangat adil dan elegan karena bebas dari bias manusia. Tapi Aris lupa satu hal fundamental mengenai perbedaan antara *informasi statistik* dan *preferensi manajerial*.

Dari empat kandidat gedung perkantoran yang masuk daftar survei tim kami, semuanya adalah gedung perkantoran kelas A di kawasan Segitiga Emas Jakarta. Karena kelasnya setara, fasilitas fisik mereka sangat mirip. Luas area parkirnya berkisar antara 4.800 hingga 5.100 meter persegi. Rasio lift penumpang terhadap luas lantai berada di angka yang hampir identik di seluruh kandidat.

Begitu Aris menjalankan fungsi perhitungan *Entropy* di komputernya, kriteria Luas Area Parkir dan Rasio Lift mendapatkan bobot masing-masing hanya 0,012 dan 0,009 alias sekitar satu persen. Kenapa? Karena data kedua kriteria tersebut tidak bervariasi di antara keempat gedung. Secara kalkulasi entropi, kriteria yang nilainya seragam dianggap tidak memberikan informasi pembeda yang berguna untuk meranking alternatif.

Bencana terjadi saat hasil itu diproyeksikan ke layar proyektor. Ketua komite klien, seorang direktur operasional yang sangat peduli pada kenyamanan parkir staf dan tamunya, langsung menunjuk angka satu persen itu dengan wajah masam.

"Mbak Vina, Mas Aris," katanya dengan nada dingin. "Parkir mobil buat kantor kami itu urusan mati-hidup. Kami pindah dari gedung lama salah satunya karena tamu kami selalu kehabisan parkir. Kenapa di hitungan tim konsultan fasilitas parkir bobotnya cuma satu persen, sementara selisih harga sewa yang bedanya cuma lima puluh ribu rupiah per meter persegi bobotnya sampai enam puluh persen?"

Aris tidak bisa menjawab. Dia terpaku pada layar terminalnya. Dia tidak menyadari bahwa kriteria yang nilainya seragam di data memang tidak berguna secara statistik untuk membedakan alternatif, tapi kriteria itu tetap bisa menjadi hal yang paling penting bagi kelangsungan bisnis klien. Metode objektif tidak punya mata untuk membaca prioritas strategis; ia cuma alat hitung variansi angka. Menghilangkan preferensi komite demi mengejar label "objektif berbasis data" justru membuat hasil analisis kehilangan relevansi kontekstual.

---

## Menggambar Pohon yang Tumbuh Terbalik

Sore harinya, suasana lantai 28 makin tegang. Vina sadar bahwa mengandalkan *Entropy* murni telah mempermalukan tim di depan komite operasional, sementara kuesioner rating skala 1 sampai 5 sebelumnya ditolak karena tidak punya landasan konsistensi.

Jurus terakhir Vina keluar: *reverse engineering* metode AHP.

"Ris, bikin slide struktur hierarki AHP yang keren," perintah Vina sambil merapikan map presentasi. "Taruh Gedung Cendana di urutan paling atas sebagai pemenang, soalnya direktur utama mereka tadi sempat bilang ke gue kalau dia cocok sama lobi Gedung Cendana. Lo pecah kriterianya ke bawah, terus sesuaikan bobotnya biar Gedung Cendana dapet skor tertinggi. Gambar pohonnya biar kelihatan kita pakai metodologi terstruktur dari awal."

Gue cuma bisa menggelengkan kepala melihat pohon hierarki yang digambar Aris di perangkat lunak pembuat diagram. Pohon itu tumbuh terbalik secara epistemologis.

Struktur hierarki dalam AHP diciptakan oleh Saaty sebagai instrumen dekomposisi masalah kompleks. Hierarki tersebut dibangun dari atas ke bawah sebelum alternatif dinilai, bukan sesudahnya. 

Pada Level 1, lo menetapkan *Goal* atau tujuan tunggal keputusan, misalnya "Pemilihan Gedung Kantor Pusat Terbaik". Di Level 2, lo menurunkan tujuan tersebut ke dalam kriteria-kriteria utama yang relevan, misalnya Finansial, Lokasi, Fasilitas Fisik, dan Legalitas. Kalau masalahnya rumit, Level 3 bisa berisi sub-kriteria, misalnya kriteria Fasilitas Fisik dipecah menjadi Daya Listrik, Rasio Lift, dan Kapasitas Parkir. Baru di level terbawah, alternatif-alternatif gedung ditempatkan untuk dievaluasi terhadap masing-masing sub-kriteria.

Tujuan utama dekomposisi ini adalah membedah masalah besar menjadi elemen-elemen kognitif yang bisa dicerna manusia tanpa kehilangan gambaran utuh. Hierarki ini harus dibangun di fase perumusan masalah karena struktur inilah yang menentukan kriteria apa yang sah diukur dan bagaimana matriks perbandingan berpasangan dirancang.

Ketika hierarki AHP digambar belakangan hanya untuk menjustifikasi gedung yang sudah dipilih secara personal oleh pembuat keputusan, AHP kehilangan seluruh fungsinya sebagai alat bantu keputusan (*Decision Support System*). Ia berubah fungsi menjadi sekadar kosmetik laporan. Kriteria dan sub-kriteria disesuaikan, bobot perbandingan berpasangan direkayasa balik (*rigged*) agar memenangkan alternatif favorit, dan seluruh rigor metodologis hancur berkeping-keping.

Ironisnya, kalau dari awal tim memadukan metode subjektif dan objektif secara sehat, kekacauan ini tidak perlu terjadi. Preferensi komite terhadap kriteria strategis bisa ditangkap secara konsisten lewat AHP dengan pendampingan fasilitator agar nilai CR tetap di bawah sepuluh persen. Di sisi lain, variabilitas data dari metode *Entropy* atau *CRITIC* bisa dipakai sebagai pengoreksi atau pembobotan terpadu (*combined weighting*), bukan saling menggantikan secara ekstrem.

---

Sore meredup di jendela lantai 28, memperlihatkan siluet gedung-gedung bertingkat Jalan Sudirman yang mulai menyalakan lampu fasadnya. Aris masih sibuk menggeser kotak-kotak hierarki di layarnya agar garis panahnya terlihat simetris untuk materi presentasi besok pagi. 

Pikirkan beberapa hal ini buat bahan catatan belajar lo berikutnya, Sar:

1. Kalau sebuah komite beranggotakan lima orang memiliki preferensi yang saling bertolak belakang mengenai kriteria mana yang paling penting, bagaimana cara terbaik menggabungkan matriks *pairwise comparison* individual mereka menjadi satu matriks kelompok sebelum menghitung *Consistency Ratio*?
2. Mengapa kriteria yang memiliki nilai identik di semua alternatif secara matematis mendapat bobot mendekati nol dalam metode *Entropy*, dan pada skenario nyata seperti apa fenomena ini justru bisa membahayakan keputusan bisnis?
3. Jika nilai *Consistency Ratio* (CR) sebuah matriks perbandingan berpasangan melebihi angka 0,10, langkah sistematis apa yang harus diambil analis untuk memperbaikinya tanpa harus memanipulasi angka secara acak di spreadsheet?

Gue mau membereskan tas dan mengejar kereta komuter sebelum stasiun makin padat.

Tahun mau ganti, matriksnya belum tentu konsisten. Selamat tahun baru, Sar.

Nik
