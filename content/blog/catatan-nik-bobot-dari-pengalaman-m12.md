---
title: "Catatan Nik: Menjumlahkan Delapan Puluh Lima Juta Rupiah dengan Angka Empat Koma Lima di Lantai Dua Puluh Delapan"
subtitle: "Gue ngintip sel total spreadsheet Aris dan ketemu harga sewa delapan puluh lima juta dijumlah langsung sama skor kepuasan empat koma lima. Di situ baru kelihatan kenapa MADM ada."
type: "blog"
date: "2026-12-24T05:00:00+07:00"
draft: "true"
ws_chat: 1837
ws_msg: 22342
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "smart-information-system", "madm", "catatan-nik"]
summary: "Materi Smart Information System pertemuan 12 soal MADM: empat komponen (alternatif, kriteria, bobot, matriks keputusan), kriteria benefit lawan cost, dan normalisasi matriks yang wajib. Komite klien memilih lokasi kantor dengan menjumlahkan harga sewa mentah dengan skor kepuasan, jadi gedung dengan sewa paling mahal malah dinyatakan menang. Setelah Aris menormalisasi pakai SAW, Vina mengubah bobot di kolom Excel tanpa dasar. Gue bedah juga pairwise comparison skala Saaty 1-9, consistency ratio di bawah 0,10, dan pembobotan objektif Entropy serta CRITIC."
hook: "Gedung C menang mutlak dengan skor 85.000.009,2. Angka itu muncul karena harga sewa delapan puluh lima juta dijumlahkan langsung dengan skor kepuasan empat koma lima, kapasitas parkir seratus dua puluh mobil, dan jarak stasiun dua koma satu kilometer."
---

Aris memegang dahi di depan dua layar monitornya di lantai 28 SCBD, sementara Vina sudah siap-siap merapikan tas karena rapat komite investasi klien baru saja selesai. Di layar monitor Aris, sebuah berkas *spreadsheet* dengan judul *Rekomendasi_Lokasi_Kantor_Final.xlsx* masih terbuka. Vina menatap Aris sambil tersenyum lebar. Katanya, angka tidak pernah bohong dan Gedung C adalah pemenang mutlak dengan skor total 85.000.009,2.

Aris cuma bisa mengelus dada. Pas gue intip rumus di sel totalnya, Vina dan tim komite klien secara harfiah menjumlahkan harga sewa gedung (delapan puluh lima juta rupiah per tahun) dengan skor kepuasan penyewa eksisting (empat koma lima dari skala lima), kapasitas parkir (seratus dua puluh mobil), dan jarak ke stasiun MRT (dua koma satu kilometer). Hasilnya? Gedung C menang mutlak cuma gara-gara harga sewanya paling mahal di antara lima kandidat!

Ini contoh paling riil dari kasus pengambilan keputusan terstruktur yang dipaksa manual tanpa paham konsep dasarnya. Di mata kuliah sistem informasi minggu ini, kita lagi bedah topik *Multi Attribute Decision Making* atau MADM. Kebetulan banget drama rapat sore ini di lantai 28 adalah miniatur sempurna dari seluruh kesalahan fatal yang sering terjadi kalau orang bisnis mencoba membuat alat bantu keputusan tanpa memahami strukturnya.

MADM itu pada dasarnya adalah metode untuk memilih alternatif terbaik dari sejumlah pilihan terbatas berdasarkan beberapa kriteria yang sering kali saling bertentangan. Dalam kasus pemilihan lokasi kantor ini, ada empat komponen utama MADM yang harusnya ditata dengan benar:

* **Alternatif**: Pilihan lokasi yang mau dinilai. Klien punya lima kandidat gedung kantor di area Jakarta Selatan.
* **Kriteria**: Ukuran atau pembanding yang dipakai untuk mengevaluasi alternatif. Ada harga sewa, jarak ke pelanggan utama, skor kepuasan penyewa, dan kapasitas area parkir.
* **Bobot**: Tingkat kepentingan relatif dari masing-masing kriteria.
* **Matriks Keputusan**: Tabel yang memuat nilai evaluasi dari setiap alternatif pada setiap kriteria.

Masalahnya, karakteristik MADM itu penuh dengan *trade-off* atau kompromi. Kriteria-kriterianya hampir selalu bertentangan. Gedung yang lokasinya paling strategis di pusat kota biasanya harga sewanya melambung tinggi. Gedung yang murah meriah sering kali jaraknya jauh dari stasiun atau fasilitas publiknya minim. Tidak ada alternatif yang sempurna di semua lini, makanya solusi MADM itu sifatnya selalu kompromi terbaik, bukan jawaban mutlak yang bebas cela.

---

## Ketika Angka Rupiah Menelan Skor Kepuasan Sampai Tak Bersisa

Gue menepuk bahu Aris sambil menunjuk kolom harga sewa di layarnya. Yang bikin rumus Vina makin ajaib bukan cuma soal menjumlahkan apel dengan jeruk, tapi juga soal sifat dari kriteria itu sendiri.

Dalam kerangka MADM, kita membagi kriteria menjadi dua kelompok besar:

* **Kriteria *Benefit***: Kriteria yang nilainya semakin besar akan semakin menguntungkan pembuat keputusan. Contohnya skor kepuasan penyewa, kapasitas parkir, atau ketersediaan fasilitas. Semakin tinggi angkanya, semakin bagus.
* **Kriteria *Cost***: Kriteria yang nilainya semakin kecil akan semakin menguntungkan. Contoh utamanya adalah harga sewa tahunan, tarif listrik per kWh, atau biaya pemeliharaan gedung. Semakin kecil nilainya, semakin hemat perusahaan.

Nah, bayangkan apa yang terjadi di *spreadsheet* racikan Vina dan komite klien! Pertama, kriteria *cost* seperti harga sewa gedung langsung dijumlahkan begitu saja sebagai angka positif di rumus SUM Excel. Efeknya? Gedung yang harga sewanya paling mahal justru melambung tinggi skor akhirnya! Semakin tebal tagihan sewanya, semakin dianggap "menang" oleh rumus tersebut. Ini kan logika terbalik yang bikin merinding.

Kedua, ada masalah perbedaan skala dan satuan nilai. Harga sewa gedung bernilai puluhan juta rupiah, sementara skor kepuasan penyewa berada di rentang satu sampai lima. Ketika angka 85.000.000 dijumlahkan langsung dengan 4,5, nilai kepuasan penyewa itu secara praktis tidak punya pengaruh sama sekali terhadap hasil akhir. Angka 4,5 itu cuma jadi remah-remah yang tenggelam di balik samudra nominal rupiah. Mau skor kepuasan gedung itu 1,0 atau 5,0, perbedaannya sama sekali tidak mengubah urutan pemenang!

Di sinilah tahap paling krusial dalam MADM wajib hukumnya untuk dijalankan, yaitu **normalisasi matriks**. Normalisasi adalah proses mentransformasikan semua nilai kriteria dari berbagai satuan dan rentang yang berbeda ke dalam satu skala yang seragam, biasanya antara 0 sampai 1.

Tanpa normalisasi matriks, perbandingan antar-kriteria menjadi sangat tidak adil dan menghasilkan bias yang parah. Saat kita melakukan normalisasi:

1. Untuk kriteria *benefit*, nilai suatu alternatif dibagi dengan nilai maksimum pada kriteria tersebut, sehingga nilai tertinggi menjadi 1,0.
2. Untuk kriteria *cost*, nilai minimum pada kriteria tersebut dibagi dengan nilai alternatif, sehingga alternatif dengan biaya paling murah akan mendapatkan nilai paling mendekati 1,0.

Setelah semua nilai kriteria dinormalisasi ke dalam skala 0 sampai 1, barulah kriteria *cost* yang bernilai hemat dan kriteria *benefit* yang bernilai unggul berada di papan permainan yang sejajar. Harga sewa puluhan juta tidak lagi menelan skor kepuasan yang berangka tunggal.

---

## Angka Pengalaman dan Rahasia di Balik Bobot yang Bergeser

Tapi drama di lantai 28 tak berhenti pada masalah rumus penjumlahan yang asal tabrak. Saat Aris mencoba membenarkan matriks tersebut dengan melakukan normalisasi sederhana dan menerapkan metode *Simple Additive Weighting* (SAW), hasil peringkatnya mendadak berubah total. Gedung C yang dipuji Vina turun ke peringkat tiga, sementara Gedung A yang harga sewanya jauh lebih rasional naik ke urutan pertama.

Melihat perubahan itu, Vina langsung panik. Rapat komite investasi tinggal hitungan jam dan ketua komite klien sudah kepincut dengan Gedung C. Vina lalu mengambil alih laptop Aris, membuka kolom bobot kriteria, dan mengubah bobot "Jarak ke Pusat Perbelanjaan dan Lapangan Golf" dari yang tadinya 10 persen menjadi 50 persen, sambil memotong bobot kriteria harga sewa dan fasilitas gedung.

Saat Aris bertanya atas dasar apa bobot itu diubah tiba-tiba, Vina cuma menjawab santai, "Ini hasil diskusi informal gue sama ketua komite tadi pagi, Ris. Beliau bilang berdasarkan pengalaman beliau puluhan tahun di industri properti, akses *entertainment* itu faktor kunci buat *morale* eksekutif."

Saat ditanya kembali oleh tim audit internal atau perwakilan divisi lain soal matriks keputusannya, jawaban yang keluar dari mulut komite seragam: "Ini semua dari hitungan dan pengalaman kami." Tidak ada bukti keterlacakan, tidak ada dokumentasi penetapan bobot yang rasional.

Ini dia pemicu bias kedua dalam MADM: **penentuan bobot yang terlalu subjektif dan rentan dimanipulasi**. Di banyak organisasi, penetapan bobot kriteria sering kali disulap jadi alat pembenaran atas keputusan yang sebenarnya sudah diambil secara sepihak di luar ruangan rapat.

Untuk mengatasi manipulasi subjektif ini, dalam literatur MADM ada pendekatan yang jauh lebih terstruktur. Salah satunya adalah metode *Pairwise Comparison* (Perbandingan Berpasangan) yang dipelopori oleh Thomas L. Saaty dalam *Analytical Hierarchy Process* (AHP).

Dalam *Pairwise Comparison*, pengambil keputusan tidak asal menebak angka persentase bobot secara langsung. Mereka diminta membandingkan tingkat kepentingan relatif antara dua kriteria sekaligus menggunakan skala Saaty bernilai 1 sampai 9:

* **Nilai 1**: Kedua kriteria sama pentingnya (*equal importance*).
* **Nilai 3**: Kriteria satu sedikit lebih penting (*moderate importance*) dibanding kriteria lainnya.
* **Nilai 5**: Kriteria satu jelas lebih penting (*strong importance*).
* **Nilai 7**: Kriteria satu sangat jelas lebih penting (*very strong importance*).
* **Nilai 9**: Kriteria satu mutlak jauh lebih penting (*extreme importance*).

Keunggulan utama dari metode Saaty ini adalah adanya pengujian konsistensi logis melalui nilai *Consistency Ratio* (CR). Dalam pengambilan keputusan, manusia sering kali tidak konsisten. Misalnya, seseorang menganggap Kriteria A lebih penting dari B, dan B lebih penting dari C, tapi mendadak menyebut C jauh lebih penting dari A.

Dengan menghitung *Consistency Ratio*, kita bisa memastikan tingkat ketidakselarasan jawaban pengambil keputusan berada di batas toleransi yang bisa diterima, yaitu nilai CR harus kurang dari atau sama dengan 0,10 (10 persen). Kalau nilai CR lebih dari 0,10, artinya pembobotan itu berantakan dan pengambil keputusan harus menilai ulang perbandingannya, bukan asal geser persentase di Excel demi memenangkan gedung favorit!

Selain metode pembobotan subjektif yang terstruktur seperti AHP, ada juga metode pembobotan objektif seperti *Entropy* atau *CRITIC*. Metode objektif ini menentukan bobot kriteria secara murni dari variasi data yang ada di dalam matriks keputusan. Jika suatu kriteria memiliki nilai yang hampir seragam di semua alternatif (misalnya semua gedung punya kapasitas parkir yang sama persis), maka metode *Entropy* akan memberikan bobot yang sangat kecil pada kriteria tersebut karena kriteria itu tidak memberikan informasi pembeda yang berguna untuk mengambil keputusan.

Setelah matriks dinormalisasi dan bobot kriteria ditetapkan secara sah, barulah kita bisa menggunakan berbagai metode evaluasi MADM yang populer buat menghitung skor akhir setiap alternatif:

* **SAW (*Simple Additive Weighting*)**: Mengalikan nilai ter-normalisasi dengan bobot lalu menjumlahkannya secara linier.
* **WP (*Weighted Product*)**: Memanfaatkan perkalian dengan memangkatkan nilai alternatif sesuai dengan bobot kriteria.
* **TOPSIS (*Technique for Order of Preference by Similarity to Ideal Solution*)**: Memilih alternatif yang jarak geometrisnya paling dekat dengan solusi ideal positif dan paling jauh dari solusi ideal negatif.
* **ELECTRE dan PROMETHEE**: Menggunakan konsep *outranking* untuk membandingkan pasangan alternatif secara bertahap.

Di kantor sore tadi, Vina tidak mau tahu soal TOPSIS, AHP, atau *Consistency Ratio*. Yang penting buat Vina adalah slide presentasi kelihatan meyakinkan dan ada tabel berisi angka-angka berderet yang memberi kesan bahwa keputusan lokasi kantor itu diambil secara terukur dan rasional. Padahal, yang terjadi sebenarnya hanyalah intuisi ketua komite yang dibungkus dengan bungkus plastik berbentuk rumus Excel yang rusak.

Gue cuma bisa tersenyum prihatin melihat Aris yang terpaksa menyimpan berkas *spreadsheet* itu dengan nama baru. Begitu jam kerja selesai, gue langsung beres-beres laptop dan mengejar kereta komuter balik ke Bogor sebelum hujan turun makin deras.

---

## Pertanyaan Buat Diskusi Kita

Melihat kekacauan *spreadsheet* di lantai 28 tadi, gue makin sadar kalau materi MADM ini vital banget buat praktisi sistem informasi. Jangan sampai kita membangun sistem informasi cerdas atau *Decision Support System* yang cuma jadi stempel legitimasi atas intuisi subjektif bos yang cacat logika.

Buat bahan refleksi dan tulisan lo berikutnya, gue mau lempar beberapa pertanyaan buat diurai:

1. Kalau lo ada di posisi Aris sore tadi, bagaimana cara lo menjelaskan ke pemangku kepentingan non-teknis seperti Vina atau ketua komite bahwa menjumlahkan kriteria *cost* dan *benefit* secara langsung tanpa normalisasi matriks itu secara matematis merusak seluruh hasil rekomendasi?
2. Dalam situasi di mana data historis sangat minim dan pengambil keputusan sangat dominan dengan intuisinya, menurut lo kapan kita harus menggunakan metode pembobotan subjektif yang terstruktur seperti *Pairwise Comparison* (AHP), dan kapan kita harus memaksakan pembobotan objektif seperti *Entropy*?
3. Dari berbagai metode MADM yang ada (seperti SAW, WP, dan TOPSIS), metode mana yang paling tangguh dan fleksibel untuk diterapkan pada kasus pemilihan aset fisik properti yang kriteria evaluasinya kerap memiliki rentang nilai sangat lebar dan sensitif terhadap nilai ekstrem?

Gue mau lanjut nemenin Dylan yang telepon dari asrama Magelang buat cerita soal persiapan ujian sekolahnya.

Sudah malam, teh kamomil sudah habis, dan Dylan masih cerita soal ujiannya.

Nik
