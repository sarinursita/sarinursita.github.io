---
title: "Catatan Nik: Layar Terminal Aris yang Membara dan Dongeng Multimodal di Lantai Dua Puluh Delapan"
subtitle: "Vina menjual sistem end-to-end multimodal ke klien padahal di lantai dua puluh delapan gue baru lihat Aris menyuapkan berkas audio ke model gambar. Transfer learning punya tiga syarat, dan Aris melanggar ketiganya sekaligus."
type: "blog"
date: "2026-12-29T05:00:00+07:00"
draft: "true"
ws_chat: 1851
ws_msg: 22392
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "implementasi-artificial-intelligence", "deep-learning", "catatan-nik"]
summary: "Materi IAI pertemuan 13 soal implementasi deep learning untuk data gambar, audio, dan video yang dikerjakan sebagai eksplorasi asinkron. Vina sudah menulis di deck bahwa sistemnya end-to-end multimodal, sementara gue mendapati Aris melempar berkas audio helpdesk ke model konvolusi gambar, rekaman pidato dipotong tiga puluh detik berisi dua orang bicara plus suara AC, kamera lobi diolah dua puluh lima frame per detik sehingga antreannya menumpuk berhari-hari, dan label kesal cuma ada di empat persen tiket. Gue juga bedah kenapa data tak terstruktur butuh fitur yang dicari sendiri bertingkat, kenapa audio harus diubah dulu jadi spectrogram, dan tiga syarat transfer learning yang dilanggar sekaligus."
hook: "Kipas laptop Aris berputar kencang sampai terdengar dari seberang partisi, dan layarnya cuma menampilkan CUDA out of memory. Di sebelahnya Vina menutup map presentasi: klien sudah setuju pilot karena di deck tertulis sistem kami end-to-end multimodal."
---

Kipas laptop Aris berputar kencang sampai suaranya terdengar seperti turbin pesawat baling-baling dari seberang partisi meja kerja gue. Begitu gue melangkah mendekat dengan cangkir kopi kedua, cowok itu cuma bisa menatap layar hitam penuh teks merah bertuliskan *CUDA out of memory* dengan pandangan kosong. 

Di sebelahnya, Vina baru saja menutup map presentasi dengan senyum merekah khas *business development* lantai dua puluh delapan. 

"Pokoknya aman, Ris," kata Vina enteng sebelum melangkah keluar menuju lift. "Klien ritel properti kita yang di TB Simatupang itu sudah setuju proposal pilot. Di *deck*, gue tulis sistem kita sudah *end-to-end multimodal*. Kamera lobi gedung jalan, rekaman komplain telepon penyewa jalan. Tinggal colok satu AI pintar, semuanya langsung keluar jadi skor kepuasan *real-time*. Lo beresin *script*-nya sebelum makan siang ya."

Gue cuma bisa memijat pelipis. Sejak Bram mengundurkan diri dan membawa separuh tim senior, Vina memang makin leluasa menjual istilah-istilah mutakhir yang dia baca dari artikel teknologi semalam ke telinga para direksi klien. Masalahnya, kata *multimodal* di mulut orang bisnis terdengar seperti kotak ajaib serbaguna, padahal di balik layar, Aris sedang babak belur mencoba menyuapkan data rekaman audio telepon berformat WAV langsung ke dalam arsitektur model visual yang kami pakai waktu praktikum klasifikasi gambar kemarin.

---

## Kenapa Piksel Tidak Bisa Ditimbang Seperti Kolom Excel

Gue menarik kursi di samping Aris dan melihat baris kode yang bikin laptop kantornya nyaris terbakar. Dia benar-benar mengambil pustaka model konvolusi gambar, lalu melempar berkas suara *helpdesk* ke dalamnya dengan harapan model itu bakal langsung paham mana nada suara penyewa yang sedang marah.

"Ris," tegur gue pelan. "Lo nggak bisa melempar getaran suara ke filter yang dirancang buat mencari garis tepi daun jendela."

Aris mengacak rambutnya frustrasi. "Mbak Nik, Vina bilang pokoknya pakai model *deep learning* yang kemarin gue pelajari di kelas. Katanya kan *deep learning* bisa mikir sendiri tanpa perlu pusing rekayasa fitur."

Di titik ini gue sadar, pemahaman Aris tentang materi kuliah kecerdasan buatan minggu ini masih separuh jalan. Kebetulan minggu ini sesi pertemuan ketiga belas sifatnya asinkron. Dosennya sengaja membebaskan mahasiswa melakukan eksplorasi mandiri di repositori masing-masing sebelum seluruh temuannya dirangkai jadi draf laporan *mini-project*. 

Di materi pembelajaran mandiri itu, fondasi paling mendasar yang ditekankan adalah alasan kenapa data tak terstruktur seperti gambar, suara, atau video mutlak membutuhkan *deep learning*, bukan algoritma *machine learning* konvensional yang gue pelajari beberapa pertemuan lalu.

Waktu kami mengolah data tabel valuasi properti, kami sendiri yang menentukan fiturnya. Kami menghitung rasio luas tanah, menghitung jarak ke stasiun MRT, lalu angka-angka rapi itu kami suapkan ke algoritma regresi atau *random forest*. Tapi begitu lo berhadapan dengan data tak terstruktur, fitur manual seperti itu langsung patah. Lo nggak bisa menyuruh komputer menebak kerusakan dinding atau raut muka orang di lobi hanya dengan menghitung rata-rata nilai kecerahan gambar.

Di sinilah letak kekuatan representasi hierarkis pada *deep learning*. Jaringan saraf tiruan berlapis banyak bekerja dengan cara mengekstraksi fitur secara bertingkat dan otomatis dari data mentah. Pada lapisan-lapisan awal, jaringan hanya mengenali pola paling primitif, seperti garis tepi diagonal, kontras terang-gelap, dan tekstur kasar. Informasi sederhana ini kemudian dialirkan ke lapisan tengah, tempat kombinasi garis-garis tadi dirangkai menjadi bentuk geometris sederhana, seperti sudut, lengkungan, atau lingkaran. 

Begitu masuk ke lapisan-lapisan yang lebih dalam, barulah bentuk-bentuk itu disatukan menjadi representasi tingkat tinggi yang punya makna semantik, seperti bentuk gagang pintu, retakan pada marmer, atau kontur wajah manusia. Jaringan itu belajar sendiri membangun abstraksi dari yang paling fisik ke yang paling konseptual. Tidak ada manusia yang perlu mendikte rumus piksel retak itu harus bagaimana. 

Tapi abstraksi bertingkat ini cuma bisa bekerja kalau bentuk data yang masuk sesuai dengan asumsi matematis lapisan jaringannya. Dan di meja Aris, asumsi itu ditabrak habis-habisan.

---

## Menyuap Suara ke Mulut Penglihatan dan Jebakan Frame Lobi

Kekacauan yang dibuat Aris berakar dari satu hal: dia menganggap semua data multimedia bisa diperlakukan setara begitu saja. Padahal, tiap jenis data tak terstruktur punya karakteristik spasial dan temporal yang menuntut representasi masukan yang sangat berbeda.

Gambar dua dimensi adalah susunan matriks piksel. Model visual bekerja dengan memeriksa korelasi antar-piksel yang berdekatan secara spasial. Sudut kiri atas berhubungan erat dengan piksel di sampingnya, membentuk tepi atau pola tertentu.

Suara, di sisi lain, bukanlah gambar. Suara adalah sinyal satu dimensi yang merekam fluktuasi tekanan udara terhadap sumbu waktu. Gelombang suara mentah tidak punya korelasi spasial dua dimensi seperti foto kamar mandi atau lobi gedung. 

Kalau lo mau memanfaatkan arsitektur jaringan visual untuk data audio, suara rekaman *helpdesk* itu harus ditransformasikan lebih dulu menjadi *spectrogram*. Dengan menggunakan transformasi Fourier, sinyal gelombang suara satu dimensi dipecah ke dalam komponen-komponen frekuensinya sepanjang waktu. Hasilnya adalah representasi visual dua dimensi, di mana sumbu horizontal mewakili perjalanan waktu, sumbu vertikal mewakili rentang frekuensi, dan intensitas warna atau kecerahan mewakili besarnya energi atau desibel pada frekuensi tersebut. 

Hanya setelah suara itu berubah menjadi *spectrogram*, lapisan konvolusi bisa memperlakukannya seolah-olah dia adalah gambar. Dari situ, jaringan bisa mendeteksi pola harmoni, intonasi tinggi yang melengking saat penyewa komplain AC mati, atau jeda hening yang canggung. 

Bukan cuma itu keblingerannya. Rekaman audio *helpdesk* kantor yang disikat Aris berdurasi panjang, lalu dia potong membabi buta per tiga puluh detik. Akibatnya, dalam satu potongan audio pendek, suara dengung kompresor AC kantor bercampur aduk dengan dua staf penanganan komplain yang sedang bicara tumpang tindih. Informasi nada suara penyewa tenggelam dalam kebisingan latar belakang.

Masalah kedua muncul di feed kamera CCTV lobi. Aris menarik aliran video mentah beresolusi tinggi dan memprosesnya penuh pada kecepatan dua puluh lima *frame* per detik. 

Video bukan sekadar gambar diam. Video adalah data spatiotemporal, yaitu rangkaian gambar berurutan yang saling terikat oleh dimensi waktu. Gerakan orang berjalan, perubahan ekspresi dari tenang menjadi gusar, atau gestur tangan yang menunjuk plafon bocor membutuhkan pemahaman hubungan antar-*frame*. 

Ketika Aris memaksakan tiap *frame* diolah terpisah dengan resolusi penuh tanpa reduksi laju bingkai atau teknik *downsampling*, komputasi laptopnya langsung kolaps. Ratusan ribu matriks piksel menumpuk di memori tanpa sempat diekstraksi maknanya. Vina menjanjikan sistem pemantau instan, tapi pipa pemrosesan data kami bahkan tertahan di antrean gambar yang belum selesai diolah sejak dua hari lalu.

---

## Fatamorgana Transfer Learning dan Data yang Bocor

Melihat Aris yang mulai putus asa, gue mengambil alih papan tulis kecil di sudut kubikelnya. Gue tunjukkan berkas model yang dia unduh dari internet. Dia memakai model pra-latih (*pre-trained model*) yang dilatih menggunakan dataset terbuka berisi jutaan foto objek umum seperti kucing, mobil, anjing, dan perahu.

"Lo berharap model yang belajar mengenali moncong anjing dan roda traktor ini bisa mendadak paham bedanya raut muka penyewa yang kecewa sama staf lobi yang cuma lagi menguap?" tanya gue.

Aris meringis. "Kan katanya *transfer learning* bikin kita nggak perlu latih model dari nol, Mbak? Tinggal ganti lapisan klasifikasi akhirnya saja, kan?"

Secara teori, *transfer learning* memang berkah terbesar dalam rekayasa *deep learning* modern. Lo mengambil bobot parameter dari model raksasa yang sudah dilatih dengan sumber daya komputasi masif pada dataset besar, lalu memanfaatkannya sebagai titik awal untuk tugas spesifik lo. Lapisan-lapisan awal model yang sudah sangat mahir mendeteksi garis, lengkungan, dan tekstur dasar tidak perlu lo latih ulang. Lo cukup melakukan penyesuaian bobot pada lapisan akhir yang bertugas memetakan fitur ke label target.

Namun, *transfer learning* punya tiga syarat mutlak yang tidak boleh ditawar, dan Aris melanggar ketiganya sekaligus.

Syarat pertama adalah keselarasan ranah atau *domain relevance*. Fitur dasar visual memang bersifat umum, tapi makin dalam lapisan jaringan, fitur yang dipelajari menjadi sangat spesifik terhadap ranah data asalnya. Representasi visual dari dataset umum di internet punya jarak distribusi yang teramat jauh jika dipaksakan membaca *spectrogram* audio kebisingan kantor atau tangkapan kamera keamanan lobi yang remang-remang dari sudut atas plafon. Model pra-latih tidak bisa mentransfer pengetahuan yang sejak awal tidak pernah dimilikinya.

Syarat kedua adalah ketersediaan label kebenaran dasar (*ground truth*) yang memadai dan berkualitas untuk proses penyesuaian. Aris mengaku ke gue kalau dia cuma punya data berlabel "penyewa kesal" dari empat persen tiket komplain yang kebetulan sempat dicatat manual oleh staf magang bulan lalu. Sembilan puluh enam persen sisanya adalah rekaman mentah tanpa anotasi apa pun. 

Melatih ulang lapisan akhir dengan data berlabel yang amat langka seperti itu hanya akan menghasilkan model yang mengalami *overfitting* parah. Modelnya cuma menghafal suara dengung AC spesifik pada empat tiket itu, bukan belajar mengenali tanda-tanda kekesalan manusia.

Syarat ketiga, dan ini yang paling fatal untuk integritas analisis, adalah protokol pemisahan data uji (*data test split*). Karena dikejar target demo oleh Vina, Aris memotong semua berkas rekaman dan tangkapan video lobi, mengocoknya secara acak menggunakan *random split*, lalu membaginya menjadi delapan puluh persen data latih dan dua puluh persen data uji.

"Lo sadar nggak apa yang terjadi kalau data acak itu lo sebar begitu saja?" gue menunjuk diagramnya.

Aris terdiam beberapa detik, lalu matanya membelalak pelan.

"Potongan audio dari panggilan telepon yang sama masuk ke data latih sekaligus data uji ya, Mbak?" gumamnya lirih.

Tepat sekali. Terjadi kebocoran data (*data leakage*) yang masif. Potongan rekaman detik ke-10 sampai ke-40 dari satu penelepon yang sama ada di data latih, sementara detik ke-41 sampai ke-70 dari orang dan panggilan yang sama jatuh ke data uji. Model pra-latih Aris terlihat punya akurasi tinggi di atas kertas saat evaluasi internal bukan karena dia berhasil mengenali pola emosi, melainkan karena dia sudah menghafal nada dering latar, dengung ruangan, dan warna suara agen yang persis sama dari data latih.

Begitu model itu nanti diuji ke gedung lain dengan akustik lobi yang berbeda dan tata cahaya lampu yang baru, performanya dipastikan bakal hancur lebur. Pemisahan data untuk evaluasi sistem berbasis lingkungan fisik wajib disekat berdasarkan entitas independen, misalnya memisahkan seluruh data Gedung A murni sebagai data latih dan data Gedung B sebagai data uji, bukan dikocok acak per potongan detik.

---

## Menghubungkan Realitas Lapangan ke Mini-Project Kita

Sore harinya, setelah Vina pamit ke klien lain dan suasana lantai dua puluh delapan mulai sepi, gue menemani Aris merapikan kembali struktur direktori proyeknya. Kami mematikan script video mentah yang boros daya itu dan menghapus rencana fusi data multimodal yang cuma ada di angan-angan slide presentasi bisnis. 

Gue menyuruh dia fokus pada satu masalah konkret lebih dulu: membersihkan representasi audio telepon menggunakan konversi *spectrogram* yang benar pada rentang frekuensi percakapan manusia, menyaring desau latar, dan membuang ilusi bahwa satu model pra-latih visual bisa menyelesaikan seluruh persoalan indra manusia sekaligus.

Melihat kekacauan hari ini justru bikin gue makin sadar relevansi tugas mandiri kelas IAI minggu ini. Eksplorasi asinkron ini bukan cuma soal menjalankan *notebook* di cloud sampai keluar grafik akurasi yang menipu. Langkah ini adalah fondasi terakhir sebelum kita menyatukan seluruh komponen teknis ke dalam laporan akhir *mini-project*. 

Kalau dari awal kita keliru mendefinisikan representasi masukan tiap jenis data tak terstruktur, salah memilih model dasar untuk *transfer learning*, atau malas menyusun protokol partisi data uji yang kedap kebocoran ranah, seluruh analisis arsitektur dan sistem cerdas yang kita bangun di atasnya cuma jadi tumpukan kebohongan komputasi. Persis seperti demo yang tadi pagi dibanggakan Vina di depan klien.

Gue butuh sudut pandang lo buat membedah beberapa hal ini sebelum kita menyusun draf laporan *mini-project* kita bareng-bareng:

1. Di tengah maraknya klaim model serbaguna saat ini, bagaimana lo menetapkan batasan metodologis yang tegas antara kapan kita benar-benar butuh fusi data multimodal (menggabungkan visual dan audio sekaligus) dan kapan kita sebaiknya bertahan pada arsitektur terpisah dengan representasi fitur tunggal yang jauh lebih stabil serta hemat komputasi?
2. Dalam penerapan *transfer learning* untuk data audio spesifik operasional (seperti komplain suara pelanggan atau akustik gedung) yang diubah menjadi representasi visual (*spectrogram*), fitur-fitur dasar apa saja dari model pra-latih visual yang secara rasional masih bisa ditransfer (*domain overlap*), dan di lapisan mana batas adaptasi itu seharusnya berhenti sebelum model mulai mempelajari artefak visual yang tidak relevan dengan sifat akustik?
3. Kalau lo dihadapkan pada skenario evaluasi sistem multimedia pada jaringan properti komersial yang tersebar di beberapa lokasi dengan variasi fisik tinggi (akustik ruang, pencahayaan lobi, jenis kamera CCTV yang berbeda), strategi validasi dan partisi data seperti apa yang paling kedap terhadap kebocoran informasi (*information leakage*) antar-lokasi, agar angka metrik performa kita tidak sekadar mencerminkan kemampuan model menghafal lingkungan fisik tertentu?

Gue mau membereskan sisa cangkir kopi di meja Aris dan mematikan pendingin laptopnya yang akhirnya bisa bernapas lega sebelum melangkah ke stasiun buat mengejar KRL Commuter Line arah Bogor. 

Sampai ketemu di diskusi catatan berikutnya.

Nik
