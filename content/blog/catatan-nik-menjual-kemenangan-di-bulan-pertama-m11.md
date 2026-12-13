---
title: "Catatan Nik: Menjual Kemenangan di Bulan Pertama, Balik ke Excel di Bulan Ketiga"
subtitle: "Gue diminta memoles studi kasus DSS kantor buat ajang penghargaan, dan baru sadar semua angka keberhasilannya diambil dari empat pekan pertama waktu vendor masih nangkring di lantai 28."
type: "blog"
date: "2026-12-17T05:00:00+07:00"
draft: true
ws_chat: 1813
ws_msg: 22252
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "smart-information-system", "studi-kasus-dss", "catatan-nik"]
summary: "Vina mau mengirim studi kasus DSS penentuan harga sewa ke ajang penghargaan regional, lengkap dengan grafik efisiensi tiga puluh lima persen. Pas gue buka log server, pemakaiannya nyaris nol: agen sudah balik ke Excel. Gue bedah empat fase Simon yang dipotong di gerbang implementation, model regresi rumit yang dipilih karena paling canggih padahal keputusannya cukup aturan ambang, dan pelajaran pilot yang tidak pernah dihitung sebagai utang pemeliharaan. Mas Danu jadi saksi paling jujur: dia cuma butuh tahu dalam sepuluh detik apakah penawaran penyewa masih di atas batas toleransi."
hook: "Semua angka di slide penghargaan itu diambil dari empat pekan pertama, waktu vendor masih berdiri di belakang kursi semua orang."
---

Draft presentasi setebal dua puluh slide di layar laptop gue punya judul yang sangat mentereng: *Driving Agile Commercial Valuation: A Success Story of Predictive Decision Support System*. Di slide ketiga, ada grafik batang berwarna hijau neon yang melesat ke atas, memamerkan lonjakan efisiensi penetapan harga sewa ruang kantor sampai tiga puluh lima persen.

Slide itu disiapkan Vina buat diajukan ke ajang penghargaan inovasi teknologi properti tingkat regional, sekaligus materi studi kasus buat brosur pemasaran konsultan kami. Vina mampir ke meja kerja virtual gue lewat panggilan singkat tadi pagi, suaranya riang banget. Dia minta gue merapikan narasinya biar kelihatan lebih *academic-friendly* dan berbobot buat dewan juri. Katanya, materi kuliah S2 sistem informasi gue pasti berguna banget buat memoles istilah-istilah di bab metodologi.

Masalahnya cuma satu. Pas gue buka lampiran lembar kerja audit di balik angka-angka mentereng itu, seluruh metrik keberhasilan tersebut diambil murni dari data pemakaian empat pekan perdana. Tepatnya saat sistem baru saja diluncurkan di lantai 28 SCBD beberapa bulan lalu.

Gue lalu membuka log aktivitas server produksi hari ini. Nyaris nol. Garis grafiknya mendatar seperti monitor detak jantung pasien yang sudah lewat. Sistem pendukung keputusan alias *Decision Support System* (DSS) yang dibanggakan itu ternyata sudah ditinggalkan penghuninya. Agen lapangan dan tim penilai sewa kami sudah kembali ke habitat purba mereka: berkas Excel dengan tab beranak pinak yang disimpan di desktop masing-masing.

Membaca materi kuliah yang lagi gue pelajari pekan ini tentang studi kasus penerapan DSS, gue mendadak sadar betapa seringnya organisasi terjebak dalam delusi yang sama. Organisasi terlalu sibuk merayakan kelahiran sebuah sistem, sampai lupa menguji apakah sistem itu benar-benar bisa bertahan hidup di dunia nyata.

---

## Alur Klasik Simon yang Sengaja Dipotong di Gerbang Paling Kritis

Kalau gue tengok teori dasar pengambilan keputusan milik Herbert Simon yang dibahas di modul, sebuah keputusan manajerial yang sehat seharusnya mengalir lewat empat fase berurutan: *intelligence*, *design*, *choice*, dan *implementation*. 

Fase pertama, *intelligence*, adalah radar organisasi untuk mengenali masalah atau peluang. Di kantor gue, fase ini dimulai saat manajemen mengeluh proses penentuan harga sewa ruko dan ruang kantor komersial makan waktu terlalu lama. Tiap ada prospek penyewa masuk, penilai butuh waktu berhari-hari hanya untuk mencocokkan luas ruangan, fasilitas gedung, histori inflasi, dan tren okupansi kawasan. Ada ketidakkonsistenan harga yang bikin penawaran sering lepas ke kompetitor. Sampai di sini, identifikasinya sangat valid.

Fase kedua, *design*, adalah ruang kerja buat merumuskan, mengembangkan, dan menganalisis berbagai alternatif tindakan atau model pengambilan keputusan. Di sinilah tim proyek mulai merancang kerangka kerja. Sayangnya, alih-alih merumuskan kriteria yang realistis bersama pengguna harian, tim proyek langsung terpesona pada solusi yang paling berkilau di etalase teknologi.

Fase ketiga, *choice*, adalah aksi memilih alternatif tindakan atau model terbaik dari opsi yang sudah dirancang. Kantor gue akhirnya memilih sebuah model penentuan harga berbasis algoritma regresi non-linear yang rumit dari sebuah vendor eksternal. Di atas kertas dan di layar proyektor ruang rapat, model itu tampak magis. Masukkan belasan variabel pasar, klik satu tombol, dan sistem langsung memuntahkan rekomendasi angka sewa per meter persegi yang presisi sampai dua desimal di belakang koma.

Lalu tibalah fase keempat: *implementation*. Ini fase di mana solusi yang sudah dipilih benar-benar dipasang, dioperasikan, dipelihara, dan diintegrasikan ke dalam rutinitas kerja harian. Di sinilah bencana senyap itu terjadi.

Di draf studi kasus yang disodorkan Vina, fase *implementation* ini cuma diwakili oleh data satu bulan pertama. Waktu itu, vendor masih menempatkan dua konsultan pendamping di kantor kami untuk membantu setiap kali ada staf yang kebingungan. Semua orang masih patuh mengisi formulir digital karena ada pengawasan ketat dari manajemen. Angka adopsi mencapai sembilan puluh delapan persen. 

Tapi studi kasus yang jujur nggak boleh berhenti di garis finis peluncuran perdana. *Implementation* bukan sekadar acara seremonial potong tumpeng atau pelatihan dua hari di hotel bintang empat. *Implementation* adalah pembuktian apakah sistem itu diadopsi secara organik saat pendamping eksternal sudah angkat kaki. Begitu pendamping pergi dan para agen harus berkejaran dengan tenggat waktu klien, sistem itu langsung runtuh bukan karena servernya mati, melainkan karena pengguna menolak memakainya.

---

## Sindrom Model Paling Canggih: Membunuh Nyamuk Menggunakan Rudal Balistik

Gue penasaran kenapa penolakan itu bisa begitu masif, jadi gue menelepon Mas Danu, salah satu agen sewa senior yang sehari-hari menghadapi pemilik gedung dan calon penyewa. Mas Danu bicara dengan gayanya yang datar tanpa basa-basi. 

"Nik," kata dia sambil menghela napas panjang, "gue lagi berdiri di lobi gedung bareng calon penyewa yang mau ambil tiga lantai. Dia nawar harga sewa turun lima persen dengan komitmen kontrak lima tahun. Gue cuma butuh tahu dalam sepuluh detik: penawaran dia itu masuk akal nggak buat margin pemilik gedung? Di atas atau di bawah batas toleransi?"

Waktu Mas Danu mencoba memasukkan skenario itu ke dalam sistem baru kami, dashboard-nya malah meminta dia mengisi bobot volatilitas pasar, memproyeksikan indeks utilitas energi tiga tahun ke depan, dan menjalankan simulasi distribusi probabilitas. Waktu Mas Danu akhirnya dapat satu angka rekomendasi dari sistem, angkanya lebih tinggi dari batas wajar pasar. Pas pemilik gedung bertanya dari mana dasar hitungan angka tersebut, Mas Danu gelagapan. Dia nggak bisa menjelaskan formula di dalam *black box* itu ke klien.

Ujung-ujungnya? Mas Danu membuka kembali kalkulator Excel sederhananya. Di lembar kerja Excel itu cuma ada tiga rumus logika kondisi sederhana (*if-then-else*): kalau masa sewa di atas tiga tahun dan luas di atas seribu meter persegi, berikan diskon bertingkat maksimal sekian persen, asalkan biaya layanan tertutup. Selesai dalam hitungan detik, transparan, dan sangat mudah dipertahankan di depan rapat direksi klien.

Inilah jebakan fatal dalam tahap perancangan dan pemilihan model DSS. Ada ilusi di kalangan pengambil keputusan bahwa semakin canggih, semakin berlapis, dan semakin matematis sebuah model, maka keputusannya akan otomatis semakin berkualitas. Kita lupa mencocokkan bentuk model dengan sifat keputusan yang dihadapi.

Sebagian besar keputusan operasional di lantai sewa properti komersial sebenarnya bukan masalah yang butuh optimasi non-linear multi-variabel yang pekat. Masalah mereka adalah keputusan terstruktur dengan batas-batas ambang yang jelas (*threshold rules*). Mereka cuma butuh aturan ambang batas yang tegas: kalau variabel A melewati batas X, jalankan tindakan Y. 

Memaksakan model prediktif yang rumit untuk keputusan yang dasarnya hanya butuh aturan ambang sederhana itu ibarat membunuh seekor nyamuk dengan rudal balistik. Nyamuknya belum tentu kena, tapi seisi ruangan pasti porak-poranda karena biaya operasionalnya kemahalan dan tingkat kerumitannya bikin pengguna frustrasi.

---

## Ilusi Keberhasilan Pilot dan Utang Pemeliharaan yang Ditinggalkan

Pelajaran paling pahit dari draf studi kasus ini adalah bagaimana gue membedakan antara keberhasilan uji coba (*pilot*) dan keberhasilan operasional jangka panjang. 

Waktu fase uji coba berlangsung, fenomena yang sering disebut *Hawthorne effect* bekerja penuh: orang-orang bekerja lebih rajin dan disiplin semata-mata karena mereka tahu sedang diamati oleh manajemen puncak dan vendor. Ditambah lagi, ada fasilitas *hyper-care* di mana setiap keluhan teknis langsung diselesaikan oleh tim pengembang dalam hitungan menit. Data yang masuk ke sistem selama bulan pertama itu bersih dan rapi karena disuapi langsung oleh analis yang didedikasikan khusus untuk proyek tersebut.

Namun, DSS adalah makhluk hidup yang butuh makan dan perawatan berkala. Model keputusan tidak pernah bersifat statis. Asumsi suku bunga berubah, regulasi zonasi bergeser, dan tren sewa pascapandemi terus bergerak. 

Begitu masa pendampingan vendor selesai, analis senior yang awalnya merancang parameter model tersebut dipindahtugaskan ke proyek regional lain di luar negeri. Dia pergi tanpa meninggalkan kamus data, tanpa buku panduan kalibrasi, dan tanpa dokumentasi asumsi matematis yang bisa dipahami orang lain. 

Aris, analis junior di tim valuasi kami, sempat gue tanya kenapa dia nggak mencoba memperbarui bobot variabel di sistem itu pas inflasi kuartal lalu melonjak. Aris cuma mengangkat bahu dengan wajah pasrah. Dia bilang, skrip formulasinya terkunci di modul tertutup milik vendor, dan kalaupun kodenya dibuka, nggak ada satu orang pun di lantai 28 yang berani mengutak-atik parameternya karena takut seluruh kalkulasi portofolio klien mendadak eror.

Penerimaan pengguna (*user acceptance*) dan strategi pemeliharaan model (*model maintenance*) bukanlah bab tambahan yang dipikirkan belakangan setelah sistem jadi. Dua hal itu adalah jantung dari fase implementasi DSS itu sendiri. 

Kalau pengguna akhir merasa sistem itu memperlambat pekerjaan mereka dan mempersulit posisi tawar mereka di depan pemangku kepentingan, sistem itu akan ditolak secara pasif. Penolakan pasif di dunia korporat itu bentuknya bukan unjuk rasa, melainkan pengabaian secara halus. Orang-orang tetap membuka dasbor sekali sebulan buat formalitas, tapi semua keputusan riil tetap dibuat di lembar kerja tersembunyi yang nggak pernah masuk ke server pusat.

---

## Menulis Studi Kasus yang Punya Nurani

Tadi sore, gue mengembalikan draf slide itu ke Vina. Gue nggak menghapus angka efisiensi tiga puluh lima persen di slide ketiga, tapi gue menambahkan satu slide baru tepat setelahnya dengan judul yang cukup provokatif: *The Operational Reality: Why User Trust Trumps Model Sophistication*.

Gue bilang ke Vina, kalau kantor kami mau mengirimkan studi kasus yang benar-benar punya nilai edukasi dan integritas profesional, kami nggak bisa cuma memamerkan foto bayi yang tampak sehat di ruang bersalin, lalu pura-pura buta pas anak itu sakit-sakitan di tahun pertamanya. 

Studi kasus DSS yang matang harus berani membeberkan dinamika fase implementasi secara utuh. Siapa yang akhirnya memakai sistem itu setiap hari? Berapa lama waktu yang dibutuhkan pengguna lapangan untuk mempercayai rekomendasi mesin? Apa yang terjadi pada performa model saat arsitek utamanya pindah divisi? Dan yang paling penting: apakah model yang dipilih memang memecahkan friksi pengambilan keputusan pengguna, atau cuma memuaskan ego teknologi para pimpinan proyek?

Vina sempat terdiam membaca catatan revisi gue. Dia nggak marah, tapi gue bisa melihat matanya menatap grafik hijau neon itu dengan sudut pandang yang berbeda. Ajang penghargaan mungkin menyukai cerita sukses yang mulus tanpa noda, tapi dunia manajemen sistem informasi yang nyata justru belajar paling banyak dari retakan-retakan di fase penerapan.

Mumpung kita lagi membedah kasus implementasi sistem pendukung keputusan ini bareng-bareng, coba deh lo bedah situasi ini pakai kacamata arsitektur informasi dan perilaku organisasi:

1. Kalau lo diminta merancang ulang fase *design* untuk sistem penentuan harga sewa komersial ini, metode atau pendekatan apa yang bakal lo pakai untuk menentukan titik temu antara tingkat kecanggihan model (*sophistication*) dan kemampuan pengguna menjelaskannya ke klien (*explainability*)? Kapan batas tegas di mana lo harus menolak model matematika rumit dan memilih aturan ambang (*threshold rules*) sederhana?
2. Bagaimana cara merancang metrik evaluasi pasca-implementasi yang objektif untuk DSS, supaya manajemen nggak tertipu oleh ilusi performa bulan pertama (*pilot trap*) yang biasanya didongkrak oleh pendampingan vendor intensif?
3. Dalam kasus hilangnya kepemilikan model (*model ownership*) saat perancangnya pindah proyek, tata kelola seperti apa yang seharusnya disiapkan sejak awal fase *choice* agar organisasi nggak tersandera oleh model *black box* yang nggak bisa dipelihara secara mandiri?

Gue mau menutup laptop dulu buat jalan cari angin sore di sekitar Baranangsiang sebelum lanjut baca modul berikutnya.

Tabik dari meja kerja seberang,

Nik
