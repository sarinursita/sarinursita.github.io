---
title: "Catatan Nik: Dua Klien Menawar Satu Ruang Kantor yang Sama dan Tragedi Kotak Berisi Getter-Setter di Lantai Dua Puluh Delapan"
subtitle: "Gue duduk di rapat lantai dua puluh delapan waktu Aris menunjukkan diagram kelas yang kotaknya rapi, dan baru sadar aturan bisnis kami tinggal di skrip tombol formulir web."
type: "blog"
date: "2026-12-30T05:00:00+07:00"
draft: "true"
ws_chat: 1857
ws_msg: 22415
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "software-design", "ooad", "catatan-nik"]
summary: "Materi Software Design pertemuan 13 soal OOAD: konsep dasar object-oriented (objek, kelas, atribut, operasi, enkapsulasi, pewarisan, polimorfisme), prinsip OOP, analisis berbasis objek, dan UML. Satu unit ruang kantor seluas seribu meter persegi ditawarkan ke dua konsorsium perbankan pada jam yang nyaris bersamaan, karena aturan satu unit tidak boleh ditawarkan ke dua penyewa cuma ditulis sebagai pemeriksaan logika di skrip tombol formulir web, dan kelas UnitProperti buatan Aris isinya cuma getter serta setter sehingga kolom status bisa diubah dari luar. Gue bedah juga kenapa menyalin skema basis data jadi kelas menyisakan satu kelas bernama Sistem yang mengerjakan semua langkah use case, kenapa Penyewa mewarisi Alamat adalah pewarisan demi berbagi kode padahal hubungannya bukan is-a, dan kenapa class diagram dan sequence diagram Aris saling bertentangan soal Tagihan.bayar()."
hook: "Satu unit ruang kantor di koridor Sudirman ditawarkan ke dua konsorsium perbankan pada jam yang nyaris bersamaan. Penyebabnya bukan komputer rusak atau jaringan putus, tapi aturan bisnis kami yang cuma hidup sebagai sebaris pemeriksaan logika di skrip tombol formulir web."
---

Dua cangkir kopi tubruk yang sudah dingin membeku di sudut meja rapat lantai 28, sementara layar proyektor menampilkan mimpi buruk tim operasional: satu unit ruang kantor seluas seribu meter persegi di koridor Sudirman baru saja ditawarkan secara resmi ke dua konsorsium perbankan yang berbeda pada jam yang nyaris bersamaan. Vina mondar-mandir di depan kaca besar sambil memijit pelipisnya, suaranya naik setengah oktaf saat menatap ponsel yang terus berdering dari perwakilan klien. Di sampingnya, Aris membuka dokumen teknis setebal puluhan lembar dengan tangan agak gemetar, lalu menunjuk sebuah diagram kotak-kotak rapi yang dibanggakannya sebagai bukti bahwa sistem baru mereka sudah dirancang dengan kaidah modern.

Masalahnya bukan pada komputernya yang rusak atau jaringannya yang terputus. Ketika Aris membuka repositori kode untuk menelusuri kenapa dua staf pemasaran bisa sama-sama mengunci unit yang sama, fakta pahitnya langsung terpampang di depan mata. Aturan bisnis paling mendasar di kantor kami, yaitu satu unit tidak boleh ditawarkan ke penyewa lain selama masa negosiasi belum kedaluwarsa, ternyata cuma ditulis sebagai sebaris pemeriksaan logika di dalam skrip tombol formulir web. 

Kode di tombol itu membaca data unit, melihat kolom status masih kosong, lalu langsung mengeksekusi pengubahan nilai status dari luar tanpa permisi. Ketika dua orang membuka halaman web itu bersamaan, dua-duanya berhasil mengubah status tersebut seenaknya. Kelas perangkat lunak yang dibikin Aris ternyata cuma pajangan tanpa nyawa, sebuah wadah kosong yang membiarkan siapa saja mengobrak-abrik isinya dari luar.

---

## Ketika Enkapsulasi Cuma Basa-Basi dan Tombol Web Mengatur Nasib Gedung

Melihat kode Aris, gue mendadak teringat materi kuliah minggu ini tentang konsep dasar *object-oriented*. Di atas kertas, Aris bangga mengaku sudah menerapkan konsep objek dan kelas. Dia membuat kelas bernama `UnitProperti` lengkap dengan puluhan atribut, mulai dari luas meter persegi, nomor lantai, sampai variabel status ketersediaan. Namun, ketika gue periksa baris demi baris, semua operasi yang ada di dalam kelas itu hanyalah pasangan *getter* dan *setter* standar untuk setiap variabel. Tidak ada satu pun operasi yang punya logika proteksi.

Di sinilah letak jebakan yang paling sering menjebak pemula yang baru belajar pemrograman berorientasi objek. Sebuah objek seharusnya bukan sekadar tas jinjing tempat menaruh variabel. Objek adalah sebuah entitas mandiri yang memiliki identitas, menyimpan keadaan atau data internalnya sendiri, dan memiliki perilaku nyata untuk menjaga keutuhan data tersebut. Hubungan antara data dan perilaku inilah yang melahirkan prinsip enkapsulasi.

Enkapsulasi itu bukan formalitas murahan dengan menyetel variabel menjadi privat lalu serta-merta menyediakan fungsi pengubah nilai publik tanpa aturan. Enkapsulasi yang sebenarnya adalah mekanisme perlindungan agar aturan bisnis tetap berada di tempat yang paling tepat, yaitu di dalam objek pemilik data tersebut. 

Kalau kelas `UnitProperti` memiliki tanggung jawab melindungi statusnya sendiri, pihak luar tidak boleh diizinkan mengubah variabel status secara langsung. Yang seharusnya dipanggil adalah sebuah operasi bermakna bisnis, misalnya `reservasiUntukPenawaran(calonPenyewa)`. Di dalam operasi itulah kelas memeriksa apakah unit sedang kosong, apakah ada penawaran aktif yang belum kedaluwarsa, dan barulah statusnya diperbarui secara sah. 

Ketika Aris membiarkan status unit diubah langsung dari tombol antarmuka web, batas tanggung jawab sistem seketika hancur lebur. Antarmuka layar yang seharusnya cuma bertugas menerima input dan menampilkan keluaran malah disuruh menanggung beban aturan bisnis. Akibatnya sangat fatal. Begitu ada jalur akses lain yang dibuat tanpa lewat tombol formulir tersebut, misalnya skrip impor data otomatis atau integrasi layanan pihak ketiga, seluruh aturan validasi penawaran unit langsung terlewati begitu saja.

---

## Menyamakan Objek dengan Tabel Basis Data Adalah Dosa Warisan Paling Mahal

Saat kami telusuri lebih jauh struktur diagramnya, akar masalahnya semakin benderang. Aris tidak benar-benar melakukan analisis berorientasi objek, melainkan sekadar membuka skema basis data lama peninggalan era tim terdahulu sebelum Bram resign, lalu menyalin mentah-mentah setiap nama tabel menjadi nama kelas. 

Tabel di basis data relasional memang dirancang untuk normalisasi penyimpanan data, bukan untuk mencerminkan bagaimana sebuah sistem berperilaku di dunia nyata. Ketika analisis berbasis objek disederhanakan menjadi aksi fotokopi tabel, kami kehilangan esensi transisi dari *Object-Oriented Analysis* (OOA) menuju *Object-Oriented Design* (OOD). 

Fase OOA berfokus mencari objek apa saja yang eksis di ruang masalah dan apa tanggung jawab utama masing-masing objek tersebut berdasarkan deskripsi skenario kebutuhan. Sementara itu, fase OOD menentukan bagaimana objek-objek tersebut saling berkomunikasi, antarmuka publik mana yang boleh diakses, serta bagaimana sistem membedakan objek entitas dari objek penunjang.

Karena semua kelas yang dibuat Aris cuma salinan tabel basis data yang pasif, muncul masalah turunan yang jauh lebih mengerikan: dia menciptakan satu kelas raksasa bernama `Sistem` yang ukurannya mencapai ribuan baris kode. Kelas monster ini mengendalikan seluruh alur transaksi, mulai dari memeriksa riwayat calon penyewa, menghitung pajak sewa, sampai memvalidasi uang jaminan. 

Ini adalah pola anti-desain klasik. Aris mengira dia sedang menulis kode berorientasi objek, padahal yang dia bangun sebenarnya adalah gaya prosedural fungsional kuno yang dibungkus dengan selimut sintaks kelas. Objek-objek data dibiarkan mati tanpa tanggung jawab, sementara satu fungsi raksasa mengerjakan segalanya sendirian.

Kekacauan itu makin menjadi-jadi saat gue melirik bagaimana relasi antarkelas dimodelkan. Di diagram kelasnya, Aris membuat kelas `Penyewa` mewarisi kelas `Alamat`. Ketika gue tanya alasannya dengan nada heran, dia menjawab santai bahwa dia malas mengetik ulang atribut nama jalan, nomor gedung, kelurahan, dan kode pos di kelas `Penyewa`. Dia memakai pewarisan hanya untuk jalan pintas berbagi kode.

Ini kesalahan pemahaman mendasar soal pilar *inheritance*. Pewarisan menuntut hubungan konseptual yang sangat ketat, yaitu hubungan *is-a* atau sebuah generalisasi yang sah. Calon penyewa jelas bukan sebuah alamat gedung; calon penyewa adalah pihak yang memiliki alamat atau memiliki hubungan komposisi dengan sebuah objek alamat. Memaksa pewarisan demi penghematan pengetikan variabel bukan cuma merusak akal sehat pemodelan, tetapi juga mengacaukan struktur polimorfisme di kemudian hari saat sistem mencoba memperlakukan penyewa sebagai lokasi fisik di peta digital.

---

## Sequence Diagram Menagih Utang yang Nggak Pernah Dikenal oleh Class Diagram

Tragedi teknis sore itu akhirnya mencapai puncaknya ketika kami membandingkan dua dokumen yang diserahkan Aris: diagram kelas dan diagram urutan pesan. *Unified Modeling Language* (UML) sejatinya diciptakan sebagai bahasa visual standar agar analis bisnis, perancang arsitektur, dan pemrogram bisa membaca serta memvalidasi logika sistem yang sama tanpa salah tafsir. Salah satu fungsi paling berharga dari UML adalah sebagai alat pemeriksa konsistensi lintas diagram sebelum baris kode pertama ditulis.

Namun, di meja kerja Aris, diagram UML cuma diperlakukan sebagai formalitas hiasan lampiran dokumen proyek agar terlihat tebal di hadapan manajemen. Saat gue jejerkan *class diagram* dan *sequence diagram* miliknya, kedua dokumen itu saling bertentangan secara frontal.

Di dalam *sequence diagram* untuk skenario pelunasan sewa tahunan, Aris dengan percaya diri menggambar panah pesan yang memanggil operasi `Tagihan.bayar()`. Alur interaksi di diagram urutan itu terlihat sangat manis: sistem menerima notifikasi pembayaran bank, memanggil tagihan, lalu tagihan mencatat pelunasan kontrak. 

Begitu gue geser pandangan ke *class diagram* yang menjadi fondasi strukturnya, gue mendadak tertegun. Di dalam kelas `Tagihan`, operasi `bayar()` itu sama sekali tidak ada. Yang lebih parah lagi, kelas `Tagihan` berdiri terisolasi tanpa ada garis asosiasi apa pun ke kelas `Kontrak`. 

Pertanyaannya sederhana namun telak: bagaimana mungkin sebuah objek tagihan bisa mengeksekusi pelunasan kontrak di skenario perilaku dinamis, kalau di dalam struktur statisnya dia bahkan tidak mengenal objek kontrak tersebut? 

Ketidaksinkronan semacam ini membuktikan bahwa diagram-diagram itu digambar secara terpisah tanpa pernah diuji jalan menggunakan skenario nyata. UML kehilangan kekuatannya sebagai bahasa verifikasi ketika perancangnya cuma menganggap kotak dan panah sebagai coretan dekoratif. 

Desain sistem yang rapuh akhirnya terbukti bukan karena keterbatasan bahasa pemrograman atau kekurangan perangkat peladen di kantor, melainkan karena kebiasaan menumpuk logika di lapisan terluar sambil membiarkan inti model sistemnya ompong tanpa aturan yang jelas.

---

## Bahan Renungan untuk Catatan Balasan Lo

Melihat kekacauan integrasi penawaran unit di kantor seharian ini, ada beberapa pertanyaan mendasar yang rasanya pas banget buat lo ulik di tulisan jurnal lo berikutnya:

1. Ambil satu skenario *use case* dari proyek sistem informasi perpustakaan atau studi kasus yang lagi lo pegang di kampus. Tentukan tiga objek utama di sana dan tuliskan masing-masing satu kalimat tanggung jawab tunggalnya. Kalau di skenario itu ternyata ada satu objek yang mengurus semua langkah transaksi dari awal sampai akhir, bagaimana strategi lo memecah tanggung jawab tersebut agar tidak tercipta objek raksasa seperti kasus di kantor gue?
2. Dalam kasus unit properti tadi, kenapa kelas lain sama sekali dilarang mengubah variabel status secara langsung lewat operasi *setter* publik? Risiko integritas data atau kesalahan bisnis apa yang paling mungkin meledak kalau izin perubahan langsung itu tetap dibiarkan terbuka di sistem transaksi skala besar?
3. Sering kali pengembang tergoda memakai pewarisan hanya agar tidak perlu menulis ulang daftar atribut yang mirip, persis seperti Aris yang membuat kelas penyewa mewarisi kelas alamat. Kriteria konseptual apa yang wajib dipenuhi sebelum kita memutuskan memakai pewarisan, dan solusi pemodelan apa yang jauh lebih sehat kalau hubungan di antara kedua kelas itu ternyata bukan hubungan *is-a*?

Malam ini gue masih harus mendampingi Vina merevisi draf surat konfirmasi resmi untuk kedua bank tersebut agar kantor tidak terjerat sengketa alokasi ruang kantor. Laptop Aris akhirnya kami minta tutup dulu sampai perbaikan struktur model objeknya selesai dipetakan ulang di atas papan tulis.

Secangkir teh sereh hangat di atas meja sudah mulai mendingin tertiup angin pendingin ruangan.

Nik
