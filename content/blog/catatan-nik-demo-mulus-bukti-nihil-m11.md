---
title: "Catatan Nik: Demo Mulus, Bukti Nihil, dan Catatan Rapat yang Menguap Jadi Mitos"
subtitle: "Gue duduk di rapat yang seharusnya menyerahkan bukti, tapi yang keluar cuma animasi loading yang halus dan tiga versi ingatan soal kenapa satu kandidat solusi dulu ditolak."
type: "blog"
date: "2026-12-14T05:00:00+07:00"
draft: "true"
ws_chat: 1803
ws_msg: 22232
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "analisa-dan-desain-smart-system", "design-rationale", "catatan-nik"]
summary: "Bu Retno minta bukti bahwa sistem penilaian kelayakan penyewa kami beneran bekerja, dan yang kami punya cuma demo yang mulus. Di rapat yang sama gue baru sadar kandidat yang dulu ditolak nggak pernah dicatat siapa pun, jadi tiga orang di meja kami punya tiga versi alasan yang beda. Gue belajar bahwa matriks keputusan dan ambang lulus bukan formalitas: tanpa keduanya, arti cukup baik berubah tergantung siapa yang paling lantang bicara."
hook: "Aris bisa mengeluarkan skor kelayakan penyewa dalam satu koma dua detik, tapi belum bisa menjawab satu pertanyaan: dari mana angka itu datang, dan apa yang membuat kami yakin angka itu benar."
---

Layar monitor ruang rapat lantai dua puluh delapan menampilkan kotak hijau terang dengan tulisan tebal: *Skor Kelayakan: 88 (Direkomendasikan)*. Aris menoleh ke arah peserta rapat sambil tersenyum lega, jari telunjuknya masih menempel di atas *mouse pad*. Di sampingnya, Vina langsung menyandarkan punggung ke kursi putar dengan gestur andalannya, gestur orang yang merasa baru saja mencetak gol penentu di menit perpanjangan waktu.

Semuanya kelihatan tanpa cela. Aris baru saja mengunggah satu berkas formulir calon penyewa fiktif, menekan tombol validasi, dan dalam hitungan satu koma dua detik, sistem yang kami bangun berhasil memuntahkan angka.

Mas Danu, yang duduk di ujung meja sambil memangku map cokelat berisi berkas sewa fisik, cuma menggeser kacamatanya sedikit tanpa bersuara. Justru Bu Retno yang memecah keheningan dengan ketukan bolpoin pelan di atas buku catatannya. Suaranya datar banget, tipikal suara orang keuangan yang nggak gampang terpesona sama animasi *loading* atau warna hijau *mint* di antarmuka web.

"Sistemnya jalan, Mas Aris. Tapi pertanyaan gue tadi belum terjawab. Buktinya sistem ini beneran bisa memilah penyewa yang bakal nunggak pembayaran di mana ya?"

Ruangan langsung hening. Senyum Vina membeku seketika.

---

## Jebakan Demo: Terpasang Itu Bukan Berarti Bekerja

Aris gelagapan. Dia buru-buru mengeklik tab lain di perambannya, berniat mengunggah berkas contoh kedua buat nunjukin kalau angka skornya bisa berubah jadi 42 dan kotaknya berubah warna jadi merah marun. 

Gue langsung ngerti kenapa Bu Retno nggak terkesan. Yang Aris dan tim siapkan hari itu cuma *demo*, bukan *bukti*. Dan di mata orang yang megang arus kas operasional seperti Bu Retno, dua hal itu bedanya sejauh bumi sama langit.

Demo itu cuma membuktikan kalau sistemnya terpasang: kodenya nggak *error*, tombolnya merespons klik, basis datanya terhubung, dan algoritmanya bisa mengeluarkan kalkulasi tanpa bikin peladen *crash*. Tapi terpasang sama sekali nggak membuktikan bahwa sistem itu bekerja menyelesaikan masalah bisnis yang disepakati enam bulan lalu. Masalahnya kan sederhana: pemilik unit sering menolak calon penyewa yang sebenarnya punya profil keuangan sehat gara-gara agen nggak punya dasar penilaian yang seragam.

Waktu gue baca ulang materi SSAD soal peralihan dari analisis ke desain, kalimat intinya nempel banget di kepala gue: *traceability* membuktikan desain punya alasan, tapi tahap pengujian harus membuktikan kalau alasannya benar. Keterlacakan ke belakang sudah kami selesaikan tempo hari dengan menghubungkan kebutuhan Bu Retno ke modul perhitungan. Tapi keterlacakan ke depan, yaitu dari keputusan desain menuju bukti nyata di lapangan, bolong total.

Tabel bukti yang seharusnya kami bawa ke meja Bu Retno itu butuh empat komponen yang nggak bisa ditawar: keputusan teknis apa yang mau diuji, bagaimana cara mengujinya secara objektif, berkas bukti apa yang disimpan, dan berapa ambang lulus (*pass threshold*) yang disepakati. 

Sialnya, Aris nggak punya angka ambang lulus itu. Di tim kami, konsep "sistem bekerja cukup baik" cuma disepakati lewat perasaan lega setelah *testing* internal di laptop masing-masing tanpa patokan tertulis. Padahal, kalau ambang kelulusan baru ditentukan setelah kita melihat hasil uji coba, itu namanya bukan pengujian ilmiah, melainkan pembenaran biar proyek cepat serah terima. Bu Retno jelas butuh melihat perbandingan nyata: misalnya dari tiga puluh berkas historis penyewa lama yang pernah bermasalah, berapa persen yang berhasil ditandai tepat oleh model ini sebelum kontrak sewa diteken.

---

## Rekonstruksi Ingatan dan Hilangnya Alasan Penolakan

Melihat Aris mulai membuka skrip Python di layar proyektor buat membela diri, Vina buru-buru mengambil alih percakapan. "Gini lho, Bu Retno. Model penilaian internal ini kan kita bangun khusus supaya kita nggak tergantung sama pihak luar. Jadi jauh lebih fleksibel buat portofolio gedung klien kita."

Bu Retno menatap Vina lurus-lurus. "Kalau tujuannya cuma akurasi dan kecepatan, kenapa dulu kita tidak pakai penyedia layanan skor kredit pihak ketiga saja? Perusahaan yang data eksternalnya sudah matang dan dipakai bank-bank swasta itu kan sempat presentasi ke kita."

Di titik ini, drama kantor yang paling klasik resmi dimulai: rekonstruksi ingatan rapat tanpa dokumen tertulis.

Vina menjawab dengan nada sangat yakin kalau dulu opsi penyedia luar itu ditolak gara-gara biaya integrasi lisensinya kemahalan buat anggaran kuartal berjalan. Aris memotong pelan, bilang setahu dia opsi itu dicoret karena *application programming interface* atau API milik vendor tersebut sering mengalami *downtime* pas uji coba awal. Sementara di kepala gue sendiri, gue ingat banget alasan utamanya adalah klausul hukum kerahasiaan: data identitas pribadi para penyewa gedung korporat nggak boleh keluar dari infrastruktur internal perusahaan klien.

Tiga orang di sisi meja kami, tiga versi jawaban yang berbeda. Semuanya terdengar masuk akal, tapi nggak ada satu pun lembar catatan yang bisa kami tunjukkan ke Bu Retno buat membuktikan versi mana yang benar.

Di materi SSAD, catatan proses memilih ini punya nama formal: *design rationale*. Inti dari *design rationale* sebenarnya bukan sekadar mendokumentasikan kenapa opsi A yang kita pilih, melainkan mencatat secara rinci kenapa opsi B dan C ditolak, beserta kondisi spesifik apa yang bisa membuat keputusan itu ditinjau ulang di masa depan. 

Ketiadaan catatan itu bikin posisi kami sangat rapuh. Seandainya tim kami punya matriks keputusan sejak awal, kami tinggal membuka satu halaman tabel ringkas yang membandingkan tiga kandidat solusi: aturan perhitungan sederhana berbasis riwayat, model statistik internal, dan layanan pihak ketiga. Kami bisa menunjukkan penilaian objektif berdasarkan tiga kriteria penyaring:

* **Kelayakan data:** apakah data mentah yang dibutuhkan beneran sudah tersedia di *database* kami hari ini, bukan sekadar janji manis "nanti menyusul setelah migrasi".
* **Kelayakan operasional:** siapa staf yang bakal menjalankan, memelihara, dan mengawasi sistem ini setiap hari saat tim pengembang sudah angkat kaki.
* **Kelayakan penjelasan:** seberapa mudah logika di balik hasil keluaran sistem bisa diuraikan ke pengguna awam dalam hitungan menit kalau sampai timbul sengketa.

Kalau dokumen pembanding itu ada, Bu Retno nggak bakal membuang waktu tiga puluh menit rapat cuma buat menginterogasi memori masa lalu kami. Pertanyaan "kenapa dulu nggak pakai vendor itu" bakal selesai dalam satu tarikan napas karena alasan penolakannya tercatat rapi, bukan menguap jadi cerita rakyat kantor yang versinya gonta-ganti tergantung siapa yang lagi ditanya.

---

## Menaruh Rem Setelah Mobil Selesai Dirakit

Mas Danu mendadak berdeham. Sejak tadi dia cuma mendengarkan perdebatan soal anggaran dan arsitektur data. Tapi begitu dia membuka suara, arah pembicaraan langsung bergeser ke lantai operasional yang paling riil.

"Mbak Vina, Mas Aris," kata Mas Danu sambil membolak-balik berkas sewanya. "Kalau gue lagi dampingi calon penyewa di lobi, terus tiba-tiba pemilik unit tanya ke gue, *'Danu, ini kenapa skor kelayakan PT Anugerah cuma dapat 45 padahal mereka sanggup bayar uang jaminan setahun di muka?'*, gue harus buka apa buat jawab mereka?"

Aris langsung menjawab cepat, "Penjelasannya ada di tabel kontribusi fitur kok, Mas Danu. Di *backend* kelihatan bobot rasio utang sama tren omzetnya. Nanti di akhir bulan juga bisa diekspor jadi lampiran laporan berkas PDF sepuluh halaman."

Mas Danu langsung menggeleng tipis. "Mbak Nik, pemilik unit itu memutuskan hari ini, menit ini juga saat mereka berdiri di depan meja resepsionis. Mereka nggak bakal nunggu laporan bulanan Mas Aris terbit dua minggu lagi cuma buat tahu kenapa calon penyewanya ditolak."

Celetukan Mas Danu langsung menghantam telak ke topik *explainability* yang ada di materi SSAD pekan ini, terutama bagian yang mengadopsi kerangka kerja *IBM AI Explainability Toolkit*. 

Banyak tim teknis sering menganggap kemampuan sistem buat menjelaskan dirinya sendiri (*explainability*) cuma sekadar aksesoris tambahan yang bisa ditempel belakangan setelah model matematikanya rampung. Padahal, kebutuhan penjelasan itu adalah kebutuhan perancangan yang derajatnya setara sama akurasi. Menempelkan fitur penjelasan di akhir proyek itu rasanya persis kayak mencoba memasang pedal rem setelah seluruh bodi mobil selesai dirakit dan dicat rapi.

Di modul itu kan dipilah sangat tegas:

1. **Objeknya:** apakah yang mau kita jelaskan itu karakteristik datanya yang timpang atau cara kerja model internalnya.
2. **Waktunya:** apakah modelnya memang sengaja dirancang transparan sejak awal (*intrinsic*) atau kita terpaksa memakai metode penjelas tambahan setelah modelnya jadi (*post-hoc*).
3. **Cakupannya:** apakah pengguna butuh gambaran umum performa sistem secara keseluruhan (*global*) atau alasan spesifik kenapa satu orang tertentu mendapat skor rendah (*local*).
4. **Sifat penampilannya:** apakah penjelasannya cuma berupa dokumen statis atau interaktif yang bisa diklik langsung saat keputusan bisnis diambil.

Mas Danu nggak butuh penjelasan global soal seberapa canggih formula Aris, dan dia jelas nggak punya waktu buat membaca lampiran PDF di akhir bulan. Kebutuhan Mas Danu adalah penjelasan lokal, spesifik per transaksi, yang langsung tampil di layar antarmuka pada detik pertama saat skor itu keluar. Pemilik unit butuh melihat tiga baris ringkas: misalnya, skor rendah murni karena perusahaan penyewa belum genap beroperasi dua tahun dan rasio liabilitas jangka pendeknya terlalu tinggi, bukan karena diskriminasi atau *glitch* sistem.

Karena Aris memilih model yang lebih rumit tanpa memikirkan antarmuka penjelasan sejak awal, sekarang kami terjebak. Mengubah model biar penjelasannya bisa keluar instan di layar lobi berarti harus membongkar ulang arsitektur yang sudah telanjur dikunci.

Rapat akhirnya bubar tanpa tanda tangan persetujuan. Bu Retno menutup mapnya, meminta kami datang lagi minggu depan bukan dengan demo berkas rekayasa, melainkan dengan dokumen perbandingan kandidat yang jujur dan tabel hasil pengujian dari data penyewa nyata.

---

## Menurut lo gmn? 🤔

1. Kalau lo ada di posisi gue dan Aris saat ini, di mana sistemnya sudah telanjur dibangun memakai model statistik internal yang sulit diurai secara instan, keputusan apa yang bakal lo ambil buat merespons kebutuhan Mas Danu di lobi tanpa harus merombak seluruh arsitektur sistem dari nol?
2. Bagaimana lo merancang tabel ambang kelulusan (*pass threshold*) yang adil untuk membuktikan ke Bu Retno bahwa sistem ini beneran layak pakai, terutama dalam menentukan batas toleransi kesalahan antara menolak penyewa yang sebenarnya bagus versus meloloskan penyewa yang berisiko nunggak?

---

Jam sembilan malam lewat sedikit, udara di luar jendela ruang kerja gue di Bogor mulai turun suhunya seiring deru angin yang agak kencang dari arah perbukitan. Aris barusan kirim pesan singkat di grup minta maaf soal insiden rapat tadi sore, dan gue cuma bisa membalas singkat supaya dia nggak terlalu larut dalam rasa bersalah. Pekerjaan rumah kita malam ini masih panjang buat menyusun ulang matriks keputusan yang tercecer.

Kopi gue sudah dingin dari satu jam lalu, dan layar laptop lo pasti juga masih menyala di seberang sana. Jangan lupa istirahat ya, Sar, jangan sampai mata lo ikutan buram gara-gara tumpukan matriks.

Nik
