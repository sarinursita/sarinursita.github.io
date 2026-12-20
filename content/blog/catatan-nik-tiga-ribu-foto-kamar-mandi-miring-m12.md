---
title: "Catatan Nik: Tiga Ribu Foto Kamar Mandi Miring dan Halusinasi Angka Sembilan Puluh Empat Persen"
subtitle: "Gue minta Aris buka tabel distribusi label dari tiga ribu foto unit sewaan, dan di situ baru kelihatan kenapa angka akurasi sembilan puluh empat persen itu cuma tebakan kelas mayoritas."
type: "blog"
date: "2026-12-22T05:00:00+07:00"
draft: "true"
ws_chat: 1827
ws_msg: 22318
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "implementasi-artificial-intelligence", "klasifikasi-gambar", "catatan-nik"]
summary: "Materi IAI pertemuan 12 soal praktikum ML untuk data gambar: alur end-to-end dari ekstraksi fitur sampai evaluasi. Aris mengubah tiga ribu foto unit sewaan dari galeri agen jadi fitur color histogram, GLCM, dan HOG, lalu Random Forest-nya dapat akurasi sembilan puluh empat persen. Ternyata 2.820 foto berlabel bagus dan cuma 180 rusak, jadi recall kelas rusak tinggal dua belas persen."
hook: "Vina sudah menjanjikan smart inspection ke manajemen pengembang kawasan Puri: agen tinggal jepret foto pakai HP, sistem langsung menandai unit mana yang perlu perbaikan. Yang belum dia tahu, galeri agen isinya tiga ribu foto kamar mandi miring."
---

Dua ratus foto pertama di folder yang dilempar Aris ke grup WhatsApp tim valuasi. Isinya cuma tembok putih, sudut plafon yang terpotong, dan sesekali bayangan jempol agen di pojok kanan bawah. Vina baru saja selesai mempresentasikan fitur *smart inspection* di depan manajemen pengembang gedung kawasan Puri dua jam lalu, dan seperti biasa, janjinya meluncur lebih cepat dari kesiapan sistem.

"Klien kita mau proses audit kondisi unit sewaan yang baru dikembalikan penyewa berjalan serba otomatis," kata Vina sambil mengetuk-ngetuk spidol di papan tulis lantai 28. "Agen di lapangan tinggal jepret foto pakai HP, upload ke aplikasi, lalu sistem AI kita langsung kasih tanda mana unit yang *layak huni* dan mana yang *perlu perbaikan*. Katanya tim teknis bisa bikin dalam seminggu."

Aris, yang duduk di sebelah gue sambil memegang cangkir kopi, cuma bisa melotot. Dia baru saja mengekstrak data gambar dari galeri HP para agen sewa selama tiga tahun terakhir. Hasilnya adalah tiga ribu berkas gambar dengan penamaan acak, dari `IMG_0001.jpg` sampai `WhatsApp Image 2026-12-22.jpeg`.

Gue melihat Aris mulai membuka laptopnya untuk memasukkan berkas-berkas itu ke pipeline pengolahan data. Tapi dari cara Vina berbicara, kelihatan banget kalau bisnis menganggap data gambar itu sama saja dengan data angka di *spreadsheet* Excel: tinggal dimasukkan ke dalam kotak, lalu keluar prediksi otomatis.

Padahal, memperlakukan pixel gambar sebagai masukan algoritma keputusan punya kerumitan yang beda jauh dibanding sekadar membaca matriks harga per meter persegi.

---

## Saat Pixel Berubah Jadi Angka dan Harapan Palsu Ekstraksi Fitur

Komputer tidak pernah melihat foto kamar mandi yang bocor sebagai "kamar mandi bocor". Yang dilihat mesin cuma matriks angka berisi nilai *red, green, blue* (RGB) di setiap koordinat pixel. Waktu Aris mencoba memasukkan gambar mentah berukuran 1920x1080 pixel langsung ke algoritma *machine learning* klasik, laptopnya langsung menjerit karena tiap satu foto diubah menjadi lebih dari enam juta angka fitur.

"Nik, ini kalau gue paksakan masuk ke model *decision tree* atau SVM tanpa diolah dulu, memorinya langsung *out of memory*," keluh Aris sambil menunjukkan layar terminalnya yang penuh garis merah.

Di situlah gue masuk ke tahap paling krusial dalam *end-to-end workflow* untuk data non-teks: *feature extraction* atau ekstraksi fitur. Sebelum algoritma pembelajar bisa membedakan kondisi ruangan, gue harus mengubah tumpukan pixel mentah itu menjadi representasi fitur numerik yang lebih ringkas tapi kaya informasi. 

Aris akhirnya mencoba dua pendekatan klasik. Pertama, dia mengekstrak *color histogram* untuk menangkap distribusi warna di setiap ruangan. Logikanya Aris sederhana: ruangan yang dindingnya berjamur atau berkerak biasanya punya sebaran warna cokelat atau hijau kusam yang lebih dominan dibanding ruangan bersih yang didominasi warna putih terang. 

Tapi warna saja tidak cukup. Dinding yang disorot lampu kuning hangat saat sore hari bisa dikira berjamur oleh model kalau cuma mengandalkan warna. Karena itu, Aris menggabungkannya dengan ekstraksi fitur tekstur menggunakan *Gray-Level Co-occurrence Matrix* (GLCM) dan deteksi tepi *Histogram of Oriented Gradients* (HOG). Fitur tekstur ini menghitung seberapa sering pasangan pixel dengan intensitas tertentu muncul bersebelahan, sehingga pola retakan di tembok atau ubin pecah bisa terdeteksi sebagai tekstur kasar, beda dengan permukaan cat mulus yang teksturnya homogen.

Setelah dimensi gambar yang tadinya jutaan pixel berhasil diringkas menjadi beberapa ratus angka fitur tekstur dan warna, barulah data tersebut siap disuapkan ke algoritma klasifikasi. Aris tersenyum lega waktu proses pelatihan selesai dalam lima menit.

"Lihat nih, Nik!" Aris menunjukkan grafik evaluasi di layarnya dengan bangga. "Model Random Forest gue dapat *accuracy* 94%! Siap kirim ke Vina buat bahan presentasi ke klien besok."

Gue tidak langsung ikut senang. Angka 94% di atas kertas sering kali bukan tanda kemenangan, melainkan jebakan betonisasi yang menyembunyikan kebohongan dataset.

---

## Menjual Catatan Kelulusan Palsu di Atas Ketimpangan Kelas Data

Gue minta Aris membuka tabel distribusi label dari tiga ribu foto yang dipakai sebagai data latih. Dan di sanalah petaka sebenarnya terlihat jelas.

Dari 3.000 foto yang dikumpulkan dari galeri HP agen:
* 2.820 foto berlabel **Bagus / Layak Huni**
* 180 foto berlabel **Rusak / Perlu Perbaikan**

"Ris," kata gue pelan. "Agen properti lo itu manusia normal. Kalau ruangan bersih dan rapi, mereka rajin foto sepuluh kali dari berbagai sudut buat pamer di brosur sewa. Tapi kalau ada unit yang plafonnya jebol atau keramiknya pecah, mereka cuma foto sekali sekadarnya, atau bahkan nggak difoto sama sekali karena takut klien kabur."

Artinya, dataset yang dipegang Aris mengalami ketimpangan kelas (*class imbalance*) yang sangat parah. Kelas mayoritas (unit bagus) mendominasi 94% dari keseluruhan data, sementara kelas minoritas (unit rusak) cuma 6%.

Di sinilah letak lelucon angka *accuracy* 94% yang dibanggakan Aris. Sebuah model bodoh yang dikodekan untuk selalu menebak "Bagus" pada setiap foto tanpa melihat isinya sama sekali, bahkan jika lo kasih foto kucing atau foto halaman kosong, secara matematis akan tetap mendapatkan *accuracy* tepat 94%! Model itu kelihatan pintar hanya karena dia menebak kelas mayoritas yang muncul hampir sepanjang waktu.

Gue menyuruh Aris membongkar matriks evaluasinya dan melihat *confusion matrix* serta metrik evaluasi yang lebih jujur.

Kalau urusannya sama dataset yang tidak seimbang, *accuracy* adalah metrik paling menyesatkan. Gue harus lihat *precision*, *recall*, dan *F1-score* untuk masing-masing kelas:

1. ***Precision*** mengukur dari semua foto yang ditebak "Rusak" oleh model, berapa persen yang benar-benar rusak di lapangan. Kalau *precision* rendah, tim teknis gedung akan capek bolak-balik memeriksa unit yang sebenarnya tidak apa-apa hanya gara-gara model keliru menandai bayangan lampu sebagai noda bocor (*false positive*).
2. ***Recall*** mengukur dari total seluruh foto unit yang sebenarnya rusak, berapa persen yang berhasil ditangkap oleh model. Ini metrik paling kritis buat bisnis. Kalau *recall* untuk kelas "Rusak" rendah, artinya banyak unit hancur yang lolos dari pengawasan model (*false negative*), lalu disewakan ke klien baru, dan berujung pada komplain besar serta ganti rugi biaya perbaikan.
3. ***F1-Score*** adalah rata-rata harmonik antara *precision* dan *recall*, memberikan satu angka keseimbangan yang jauh lebih jujur dibanding *accuracy*.

Saat Aris menghitung ulang, *recall* untuk kelas unit "Rusak" ternyata cuma 12%! Dari 180 foto unit rusak, model cuma bisa mendeteksi 21 foto, sementara 159 foto rusak sisanya lolos begitu saja dan dicap "Bagus".

"Jadi kalau model ini live ke aplikasi," kata Aris dengan wajah pucat, "hampir semua unit rusak bakal dibilang aman sama AI?"

"Tepat," jawab gue. "Dan Vina bakal diprotes manajemen pengembang Puri di minggu pertama operasional."

---

## Perbandingan Model dan Data yang Tak Pernah Diambil Agen

Masalahnya bukan cuma di metrik evaluasi, tapi juga di alur pemrosesan data awal. Semua foto dalam dataset agen diambil pada siang hari saat matahari terang, menggunakan kamera ponsel kelas atas, dengan sudut pengambilan horizontal. 

Begitu aplikasi dipakai oleh staf *housekeeping* malam hari dengan lampu temaram 5 watt, atau saat foto diambil agak miring dengan kamera HP murah beresolusi rendah, fitur warna (*color histogram*) dan fitur tekstur (*HOG*) yang dilatih Aris langsung goyah. Rentang nilai fitur numerik yang dihasilkan saat *testing* bergeser jauh dibanding distribusi data saat *training*.

Aris lalu mencoba membandingkan beberapa algoritma Machine Learning klasik untuk melihat mana yang paling tahan terhadap variasi ini:

* **k-Nearest Neighbors (k-NN)**: Paling cepat dibuat, tapi sangat rapuh. Begitu ada pencahayaan gelap, jarak Euclidean antar-vektor fitur langsung melonjak jauh, membuat foto ruangan remang-remang disangka ruangan rusak.
* **Support Vector Machine (SVM) dengan RBF Kernel**: Bagus dalam memisahkan ruang fitur berdimensi tinggi hasil kombinasi HOG dan GLCM, tapi sangat sensitif terhadap pencilan (*outliers*) foto miring.
* **Random Forest**: Menjadi pendekatan klasik paling stabil karena menggunakan gabungan banyak *decision tree* yang membagi ruang fitur secara acak, sehingga tidak mudah goyah oleh satu atau dua fitur warna yang bergeser.

Tapi sebagus apa pun algoritma yang dipilih, kalau input datanya tidak mencerminkan kenyataan di lapangan, model cuma bakal memetakan pola yang salah secara konsisten. 

Ada satu hal lagi yang tidak tercatat dalam dataset Aris: *data yang tidak pernah diambil*. Agen tidak pernah memfoto bagian dalam pipa AC, bagian bawah wastafel yang bocor halus, atau bau apak ruangan. Sistem klasifikasi gambar apa pun yang gue bangun cuma bisa menilai apa yang tertangkap oleh lensa, bukan apa yang tersembunyi di balik estetika foto.

Aris akhirnya duduk bersandar, mematikan laptopnya, lalu menatap folder berisi tiga ribu foto itu dengan pandangan berbeda. Dia baru sadar bahwa membangun alur kerja *machine learning* untuk data gambar bukan soal seberapa cepat gue memanggil fungsi `.fit()` di library Python, melainkan seberapa paham gue terhadap bias fisik di balik proses pengambilan gambarnya.

---

Sari, dari kasus foto unit inspection kantor gue ini, gue mau lempar beberapa *food for thought* buat bahan analisis lo di post berikutnya:

1. Kalau lo dihadapkan pada kasus ketimpangan data yang ekstrem seperti foto unit ini (94% bagus vs 6% rusak), teknik penanganan data apa (*data-level* maupun *algorithmic-level*) yang paling tepat diterapkan pada alur *preprocessing* gambar sebelum tahap pelatihan model ML klasik?
2. Dalam perancangan sistem evaluasi ML untuk data non-teks di industri properti, bagaimana lo menentukan *trade-off* antara *Precision* dan *Recall*? Mana kesalahan yang berbiaya lebih mahal buat bisnis: *false positive* (unit bagus dikira rusak) atau *false negative* (unit rusak dikira bagus)?
3. Jika pengadaan data foto baru terbatas dan mahal, bagaimana strategi validasi (*cross-validation* / *data splitting*) yang harus dirancang agar model tidak mengalami *overfitting* pada gaya fotografi dari dua atau tiga agen tertentu saja?

Gue mau beres-beres dokumen penawaran dulu sebelum Vina balik dari rapat Puri dan minta slide presentasi baru.

Semoga besok nggak ada folder baru bernama `IMG_9999` yang nyasar ke grup WhatsApp tim.

Nik