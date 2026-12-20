---
title: "Catatan Nik: Janji Vina di Lantai 28 dan Berkas Tanpa Tanggal Lahir"
subtitle: "Gue minta Aris membuka berkas penjelas model di drive bersama, dan yang ketemu cuma satu CSV bernama data_clean_final_v3 tanpa asal-usul."
type: "blog"
date: "2026-12-21T05:00:00+07:00"
draft: "true"
ws_chat: 1826
ws_msg: 22315
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "analisa-dan-desain-smart-system", "model-card-dan-datasheet", "catatan-nik"]
summary: "Materi SSAD pertemuan 12 soal dokumentasi sistem cerdas: model card dan datasheet. Model tenant scoring kantor gue dilatih dari data penyewa korporat, dan karena nggak ada dokumen batas pemakaian, Vina dengan pedenya menawarkannya buat apartemen perorangan. Gue lalu bedah sembilan bagian model card, tujuh kelompok pertanyaan datasheet, dan enam risiko dokumentasi yang paling sering bocor di tim."
hook: "Vina sudah menjanjikan model tenant scoring ke apartemen mewah di Surabaya, padahal nggak ada satu dokumen pun yang membatasi model itu boleh dipakai untuk apa."
---

"Bisa kok, Pak! Sistem *tenant scoring* kita serbaguna banget. Mau dipake buat ruang kantor SCBD bisa, mau dipake buat menyeleksi calon penyewa *luxury apartment* baru Bapak di Surabaya juga tinggal jalan!"

Suara Vina terdengar ceria di pengeras suara laptop gue pas rapat gabungan jam sepuluh pagi tadi. Di layar Teams, Pak Budi dari pihak klien kelihatan manggut-manggut puas. Tapi di bilik sebelah gue di kantor lantai 28 SCBD, Aris langsung memegang dahinya pakai dua tangan. Muka Aris pucat seolah baru melihat hantu di koridor.

Begitu rapat ditutup dan tombol *leave meeting* ditekan, Aris melompat dari kursinya dan menghampiri meja gue.

"Nik, *model scoring* yang dibilang Bu Vina itu kan cuma dilatih pakai data penyewa korporat gedung perkantoran lima tahun terakhir," bisik Aris panik. "Kalau dipakai buat calon penyewa apartemen perorangan di Surabaya, ya hancur. Pola arus kas korporasi sama pola dompet perorangan kan beda jauh!"

Gue cuma bisa menghela napas. Gue minta Aris membuka berkas penjelas model yang tersimpan di *drive* bersama. Hasilnya? Kosong. Tidak ada satu dokumen pun yang menjelaskan model itu dulu dibuat untuk apa, datanya diambil dari mana, dan dalam kondisi apa model itu bakal gagal total.

Kejadian pagi ini rasanya telak banget menampar materi SSAD minggu ini soal dokumentasi sistem cerdas. Tim sering sibuk bikin model canggih dan pamer angka akurasi di slide presentasi, tapi lupa membekali model itu dengan surat izin jalan dan kartu identitas.

---

## Saat Berkas Tanpa Asal-usul Bikin Pusing Satu Tim

Waktu gue minta Aris menunjukkan berkas asli data pelatihan model itu, dia cuma menyodorkan satu file *spreadsheet* bernama `data_clean_final_v3.csv`. Tidak ada catatan siapa yang membersihkan data itu, kapan diambilnya, atau variabel apa saja yang sudah dibuang di tengah jalan.

Setiap dataset yang dipakai untuk melatih sistem cerdas seharusnya punya paspor sendiri yang dinamakan *datasheet for datasets*. Gebru dan timnya merumuskan konsep ini supaya siapa pun yang mau memakai ulang suatu data tidak seperti membeli kucing dalam karung.

Tanpa *datasheet*, gue nggak bakal tahu cerita di balik angka-angka itu. Di file milik Aris tadi misalnya, ternyata ada sepuluh ribu baris transaksi penyewa durasi pendek yang dihapus begitu saja oleh analis terdahulu tanpa alasan yang jelas. Akibat penyiangan data tanpa catatan ini, model jadi terlihat super akurat waktu menilai perusahaan besar, tapi buta total terhadap dinamika penyewa skala menengah.

Informasi asal-usul data inilah yang masuk dalam bagian *Motivation* dan *Composition* pada sebuah *datasheet*. Bagian *Motivation* menjawab kenapa data itu dikumpulkan dan siapa yang mendanainya. Sementara bagian *Composition* membeberkan isi perutnya: berapa banyak baris data, label apa yang dipakai, sampai hal yang paling krusial yaitu data apa yang **tidak** ada di situ.

Pemahaman soal apa yang hilang dari dataset ini jadi jembatan penting menuju evaluasi modelnya sendiri. Karena kalau datanya saja sudah punya selubung misteri, model yang dilatih dari data tersebut pasti menyimpan risiko tersembunyi waktu dipakai di lapangan.

---

## Kartu Identitas Model yang Lupa Ditulis Vina

Ketidaktahuan Vina soal batas kemampuan model kantor gue sebenarnya bukan murni salah dia. Vina itu orang bisnis; kalau tidak ada dokumen ringkas yang melarang, ya dia akan menganggap semua produk teknologi bisa dijual ke semua tempat.

Di situlah perlunya *model card*, konsep yang dirancang oleh Mitchell dan kawan-kawan. Kalau *datasheet* menceritakan asal-usul bahan mentah datanya, *model card* adalah kartu identitas resmi untuk model yang sudah siap pakai. Dokumen ini wajib menjawab pertanyaan paling dasar: model ini boleh dipakai untuk apa, dan kapan model itu dilarang keras dipakai?

Ada sembilan bagian baku dalam sebuah *model card*, tapi dua bagian yang paling sering dilewati tim proyek adalah *Intended Use* (khususnya subbagian *out-of-scope*) dan *Caveats*. 

Seandainya model *tenant scoring* kantor gue punya *model card* yang rapi, Aris tinggal menyodorkan satu lembar PDF itu ke meja Vina. Di kolom *out-of-scope* pasti tertulis tebal: **Tidak boleh digunakan untuk menilai calon penyewa properti residensial perorangan.** Vina tidak perlu berasumsi, dan klien tidak diberi janji palsu.

Selain memuat batas pemakaian, *model card* juga memaksa gue membongkar performa model secara jujur di bagian *Quantitative Analyses*. Model kantor gue mungkin punya tingkat akurasi 93% secara keseluruhan. Tapi begitu dibedah per kelompok (misalnya dibedah antara perusahaan BUMN besar lawan perusahaan *startup* baru), akurasinya di kelompok *startup* bisa anjlok ke angka 60%. Tanpa *model card* yang mencatat rincian per segmen ini, angka rata-rata akurasi cuma jadi topeng manis yang menutupi bahaya.

Transparansi angka per kelompok ini bukan cuma urusan teknis permodelan, tapi langsung bersinggungan dengan risiko operasional yang bisa merugikan kantor atau klien dalam jangka panjang.

---

## Enam Dosa Dokumentasi yang Bikin Penyesalan di Akhir

Melihat kepanikan Aris dan celoteh Vina tadi, gue jadi teringat enam risiko dokumentasi sistem yang sering banget gue jumpai di tempat kerja maupun proyek kuliah:

1. **Dokumentasi Basi (*Documentation Drift*):** Model di sistem sudah diperbarui versi tiga, tapi dokumen petunjuknya masih versi satu. Ini lebih bahaya daripada tidak ada dokumen sama sekali, karena orang mengambil keputusan berdasarkan informasi kadaluarsa.
2. **Dokumen Pajangan Rapat:** Dokumen disusun hanya seminggu sebelum audit atau pameran, dipoles indah di slide, lalu setelah proyek selesai dokumennya dikubur di folder pribadi.
3. **Kebocoran Data Pribadi:** Baris data contoh di lampiran dokumen lupa disamarkan, membuat nama lengkap dan riwayat keuangan penyewa asli bisa dibaca semua orang di kantor.
4. **Angka Rata-rata yang Menipu:** Mengagungkan satu angka akurasi tinggi tanpa membeberkan bahwa model itu gagal parah di kelompok data tertentu.
5. **Batas Pemakaian yang Gaib:** Tidak pernah menuliskan secara eksplisit apa yang *tidak* boleh dilakukan oleh model, seperti kasus Vina yang mau menjual model kantor ke proyek apartemen residensial.
6. **Keputusan Desain Hilang dari Ingatan:** Yang dicatat cuma hasil akhir modelnya, tanpa alasan kenapa algoritma lain ditolak. Saat senior seperti Bram resign, semua alasan teknis ikut terbawa pergi dan tim baru harus meraba-raba dari nol lagi.

Etika dalam perancangan sistem cerdas itu bentuk nyatanya ya ada di sini. Etika bukan sekadar wacana manis di bab pendahuluan, melainkan keberanian mencatat siapa yang tidak terlindungi oleh sebuah model dan di mana batasnya bakal jebol.

---

## Kaitannya Sama Tesis Lo, Sar

Gue tahu lo lagi pusing mengolah `GPBSales`, dataset penjualan buku digital lo itu. Tapi coba deh ingat-ingat lagi materi minggu ini waktu lo lagi menyusun bab metodologi tesis lo.

Angka-angka yang pernah lo ceritakan ke gue, soal persentase pembeli berbayar yang timpang, periode bolong tanpa catatan transaksi di pertengahan tahun, sampai kolom tanggal rilis buku yang sering kosong di file mentahnya, itu semua sebenarnya adalah materi utama untuk bagian *Composition* dan *Motivation* pada *datasheet* dataset lo.

Kalau lo menuliskan keterbatasan data `GPBSales` itu secara jujur dan detail di bab metode, lo secara otomatis mematikan pertanyaan maut dari penguji saat sidang nanti. Penguji tidak akan bisa mencecar "kenapa data lo bolong di bulan Juli?" karena lo sudah lebih dulu menjelaskan sebab dan dampaknya di dokumen penelitian lo.

Begitu juga kalau nanti lo mencoba menerapkan model prediksi sederhana untuk angka penjualan buku tersebut. Lo tidak usah bikin *model card* sembilan halaman penuh yang bikin pusing. Cukup bikin *model card* ringkas satu halaman berisi *intended use*, fitur yang dipakai, metrik uji, dan batas pemakaian. Tempel di lampiran tesis lo. Gue jamin dosen penilai bakal mengangguk-angguk kagum melihat kerapian dokumentasi lo.

---

## Bahan Racikan Pikir Buat Lo

Nah, karena Aris sekarang lagi sibuk membuat draf *model card* darurat sebelum rapat susulan minggu depan, gue mau melempar tiga pertanyaan uji diri ini buat bahan obrolan kita berikutnya:

1. Coba lo ambil satu model prediksi yang lagi lo rancang buat tesis (atau proyek analisis data yang pernah lo pegang). Tulis *Intended Use* model itu dalam tiga baris singkat: untuk apa, siapa penggunanya, dan sebutkan satu hal spesifik yang **dilarang keras** dilakukan oleh model itu. Kalau lo kesulitan menuliskan baris ketiga, apa artinya itu buat kejelasan batasan masalah sistem lo?
2. Dari dataset `GPBSales` yang lo pakai sekarang, sebutkan dua hal atau informasi penting yang **tidak** ada di dalam data mentah tersebut. Lalu jelaskan bagaimana ketiadaan dua hal itu bisa membiaskan kesimpulan akhir penjualan buku lo kalau tidak didokumentasikan dengan benar.
3. Bayangkan ada satu tim di kantor yang memperbarui algoritma klasifikasi mereka tapi tidak pernah memperbarui *model card*-nya selama satu tahun (*documentation drift*). Sebutkan dua dampak praktis paling merusak yang bakal langsung dialami oleh pengguna akhir sistem itu, dan siapa pihak yang paling dirugikan di akhir cerita?

---

Matahari Bogor sudah mulai tenggelam di balik bukit waktu gue menutup laptop gue. Suara serangga malam mulai terdengar menggantikan bisingnya Teams dan celotehan Vina dari Jakarta. Gue mau menyeduh teh hangat dulu sambil meluruskan punggung sebelum lanjut membaca jurnal Metpen.

Salam kopi hitam dari kota hujan,

Nik