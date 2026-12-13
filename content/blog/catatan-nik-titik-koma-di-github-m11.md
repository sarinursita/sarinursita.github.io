---
title: "Catatan Nik: Titik Koma di GitHub, Janji Manis ke Klien, dan Jebakan Dokumen Berstempel Basah"
subtitle: "Gue nonton Aris jatuh cinta sama angka akurasi sembilan puluh delapan koma empat persen dari data contoh, padahal dokumen klien masih bau tinta stempel basah."
type: "blog"
date: "2026-12-15T05:00:00+07:00"
draft: "true"
ws_chat: 1804
ws_msg: 22234
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "implementasi-artificial-intelligence", "ocr-dan-regex", "catatan-nik"]
summary: "Aris adaptasi repo klasifikasi dokumen dari GitHub tanpa membaca papernya, dan angka akurasi sembilan puluh delapan koma empat persen itu ternyata cuma dari data contoh bawaan repo. Gue lalu buka paper rujukannya dan baru ngerti kenapa penulisnya tetap memakai regex di samping CNN dan Word2Vec: kode nomor surat pendek nggak punya tetangga semantik, jadi model teks cuma bisa nebak. Kami juga belum pernah menyisihkan data uji, padahal Vina sudah bilang pipeline-nya siap live."
hook: "Angka akurasi di layar Aris kelihatan bagus banget, sampai gue ingat dia belum pernah menyentuh satu lembar pun arsip asli klien."
---

Layar monitor Aris masih nampilin baris teks hijau menyala bertuliskan *accuracy: 98.4%* waktu Vina melangkah cepat ke mejanya sambil bawa tumbler kopi. Tanpa nanya model apa yang jalan atau data apa yang barusan diuji, Vina langsung melirik sekilas, melempar senyum lebarnya yang biasa dipakai buat mengunci komisi sewa gedung perkantoran di SCBD, lalu mengetik pesan cepat di ponselnya. 

Dalam hitungan detik, pesan itu terkirim ke Bu Retno dan tim manajemen aset klien: *"Pipeline AI klasifikasi dokumen kami sudah ready buat uji coba live minggu depan."*

Gue yang lagi duduk di seberang partisi cuma bisa memijat pelipis pelan-pelan. Gue tahu persis apa yang baru saja terjadi di terminal Aris. Angka akurasi 98 persen itu bukan hasil menguji ribuan tumpukan arsip korespondensi sewa milik klien yang selama sepuluh tahun terakhir cuma discan asal-asalan lewat mesin fotokopi lantai dasar. Angka itu berasal dari *toy dataset* bawaan repo GitHub yang barusan di-*clone* Aris setengah jam sebelumnya. 

Repo itu rapi, bintangnya banyak di GitHub, dan Aris merasa sudah menemukan jalan pintas tercepat di dunia untuk menyelesaikan masalah sortir ribuan PDF gambar tanpa perlu lembur akhir pekan. Masalahnya, Aris cuma membaca berkas `README.md` sepintas, menyalin perintah instalasi, lalu langsung mengeksekusi skrip tanpa pernah membuka tautan PDF paper akademik yang tertera persis di baris pertama deskripsi repositori tersebut.

---

## Ilusi Toy Dataset dan Kenyataan Pahit Tesseract OCR

Klien kami punya tumpukan dokumen korespondensi sewa yang luar biasa menyiksa: surat perpanjangan masa sewa, addendum biaya servis, surat peringatan tunggakan listrik, sampai nota kesepahaman renovasi interior. Selama bertahun-tahun, semua lembaran itu cuma discan jadi PDF gambar beresolusi rendah, disimpan di folder bersama, lalu diketik ulang manual satu per satu ke lembar kerja oleh staf magang. Waktu klien minta proses ini diotomatisasi, Aris dengan percaya diri menyambar tugas itu dengan satu kata kunci di mesin pencari: *document text classification open source*.

Repo yang dia temukan memang bagus, tapi dibangun di atas asumsi data yang bersih. Begitu tumpukan PDF asli milik Bu Retno dimasukkan ke dalam pipeline, ilusi kecerdasan buatan itu langsung buyar seketika. 

Pipeline tersebut mengandalkan *optical character recognition* alias OCR lewat Tesseract buat mengubah piksel gambar menjadi rangkaian karakter teks. Di data contoh bawaan GitHub yang teksnya rapi dan diketik di latar putih bersih, Tesseract bekerja tanpa cela. Tapi begitu berhadapan dengan dokumen sewa gedung klien, OCR mulai membaca noise sebagai huruf. Kop surat bergambar logo perusahaan ditarik paksa menjadi susunan tanda baca acak seperti `@@#%%&`, stempel basah berwarna ungu pekat yang menimpa tanda tangan menutupi kalimat penting tentang penyesuaian tarif, dan tabel rincian deposit sewa terbaca melompat-lompat antarbaris tanpa struktur kolom yang jelas.

Teks hasil ekstraksi itu akhirnya bukan lagi kalimat korespondensi bisnis yang utuh, melainkan sup karakter yang berantakan. Namun bencana yang sebenarnya baru dimulai di modul berikutnya, tepat di tempat Aris mengambil keputusan teknis paling fatal: menghapus skrip yang dia anggap tidak modern.

---

## Dosa Membuang Regex Demi Terlihat Serba Deep Learning

Waktu gue duduk di samping Aris buat membedah isi kodenya, gue menemukan ada satu blok fungsi Python sepanjang hampir seratus baris yang dia jadikan komentar alias di-*comment out*. Waktu gue tanya kenapa fungsi itu dimatikan, Aris menjawab dengan nada sangat yakin bahwa fungsi itu cuma berisi baris-baris *regular expression* atau regex yang kaku, kuno, dan tidak mencerminkan solusi *deep learning* masa kini. Dia merasa jaringan saraf tiruan konvolusional alias *Convolutional Neural Network* (CNN) yang dipasangkan dengan representasi vektor kata Word2Vec di repo itu sudah lebih dari cukup buat menebak isi surat.

Di titik itu, gue langsung membuka paper dosen yang jadi rujukan repo tersebut, penelitian milik Rifiana Arief dan kawan-kawan yang terbit di *IJECE* tahun 2022 tentang klasifikasi berjenjang dokumen scan. Gue tunjukkan ke Aris satu bagian penting yang dia lewatkan karena malas membaca teks ilmiahnya: penulis paper justru sengaja menggabungkan dua pendekatan yang sifatnya bertolak belakang.

Metode *deep learning* seperti CNN yang dipadukan dengan Word2Vec memang luar biasa fleksibel buat memahami semantik teks tak terstruktur. Model ini bisa menangkap makna umum paragraf perihal surat, membedakan mana kalimat pengajuan diskon sewa dan mana kalimat teguran keterlambatan pembayaran denda, meskipun pilihan katanya berbeda-beda. Tapi CNN dan vektor kata punya kelemahan fatal: mereka sangat buruk saat harus menangani string pendek yang kaku, acak, dan tidak punya konteks linguistik alami, seperti nomor registrasi surat `/BDG-04/LSE-REV/X/2023` atau kode divisi internal seperti `/SA4.A1/`.

Kode-kode pendek berpola kaku itu tidak punya tetangga semantik yang logis di ruang vektor kata. Bagi Word2Vec, kode unik unit sewa lantai sembilan tidak ada bedanya dengan saltik ketikan biasa. Di sinilah paper itu memasukkan *Regular Expression Method* alias REM. Regex bukan sisa kode usang yang lupa dibersihkan oleh pembuat repositori, melainkan komponen jangkar yang bertugas menangkap pola string berulang dengan aturan pasti untuk memetakan kategori hierarkis seperti kode unit, divisi asal, dan format nomor naskah.

Dengan menghapus fungsi regex tersebut, Aris membiarkan CNN menebak kode unit dan asal surat hanya berdasarkan tebakan probabilitas kata-kata di sekitarnya. Akibatnya, surat peringatan tunggakan sewa untuk unit restoran di lantai lobi malah diklasifikasikan oleh sistem sebagai permohonan peminjaman ruang rapat direksi hanya karena di dalam surat itu ada kata "lantai" dan "pertemuan".

Lebih parahnya lagi, skrip regex bawaan repo yang sempat tersisa ternyata cuma dirancang buat membaca satu pola penomoran surat modern keluaran instansi tertentu. Dokumen arsip milik klien kami mencakup arsip lama dari masa lima tahun lalu yang masih memakai format nomor dengan garis miring terbalik ganda dan kode departemen lawas yang belum pernah dipetakan ke dalam aturan pencocokan pola mana pun.

---

## Jebakan Data Latih Tanpa Partisi Uji

Masalah integrasi logika hibrida itu belum selesai diperbaiki, tapi Aris sudah terlanjur melakukan kesalahan metodologis kedua yang sering bikin orang bisnis tersandung: dia tidak pernah menyisihkan data uji yang benar-benar terisolasi. 

Sepanjang sore kemarin, setiap kali ada dokumen sewa yang salah diklasifikasikan, Aris langsung membuka skrip, mengubah kamus kata kunci, menyesuaikan bobot secara manual, lalu menjalankan ulang dokumen yang sama sampai labelnya keluar dengan benar. Dia mengira proses menambal kode sampai dokumen yang ada di mejanya berstatus *green* itu sama dengan melatih model.

Gue sampai harus menghentikan tangannya waktu dia mau mencatat angka keberhasilan itu ke dalam slide presentasi untuk Bu Retno. Di depan data latih yang terus-menerus diintip dan ditambal secara manual, model mana pun pasti akan kelihatan sempurna. Tapi sistem klasifikasi dokumen hierarkis di dunia nyata tidak dinilai dari seberapa hafal dia pada dokumen kemarin, melainkan bagaimana perilakunya waktu pertama kali disodori surat perjanjian sewa baru yang baru keluar dari mesin scan pagi ini dengan posisi kertas miring lima derajat dan cap jempol basah di atas klausul denda.

Tanpa adanya pembagian partisi yang ketat antara *training set*, *validation set*, dan *unseen test set*, klaim "sistem siap live" yang barusan dilempar Vina ke grup WhatsApp klien tidak lebih dari bom waktu. Begitu Bu Retno mengunggah lima puluh berkas korespondensi audit internal yang format penomorannya beda tipis, pipeline itu dipastikan bakal mengalami disorientasi total.

Ini sebetulnya benang merah yang sama persis kayak yang lagi lo rancang buat portal GPBSales lo itu, Sar. Lo sering cerita gimana lo harus mengolah data transaksi yang campur aduk antara format baku sama input manual staf lapangan yang suka-suka mereka. Kalau lo cuma modal *copy-paste* modul klasifikasi dari internet tanpa menelusuri dasar perancangan di paper aslinya, lo nggak akan pernah tahu batasan di mana algoritma statistik harus berhenti dan di mana aturan deterministik berbasis aturan kaku harus mengambil alih kendali. Narasi tesis lo justru bakal sangat berbobot kalau lo bisa menceritakan tarik-menarik antara fleksibilitas model teks dan kekakuan pola bisnis ini secara transparan.

Sekarang Aris lagi terduduk lemas di samping mejanya sambil menatap ratusan folder PDF yang baru saja dikirim tim Bu Retno lewat tautan penyimpanan awan, sementara Vina di seberang ruangan sudah mulai sibuk menyusun jadwal demo langsung di hadapan komite manajemen gedung.

---

## Menurut lo gmn? 🤔

1. Kalau lo di posisi tim kita sekarang, di titik mana lo bakal membagi beban kerja secara arsitektural antara Tesseract OCR, pembersihan teks berbasis aturan (*heuristic cleansing*), pencocokan pola regex untuk kode hierarki naskah, dan model klasifikasi teks berbasis semantik?
2. Dengan tenggat waktu demo klien yang sudah dipatok Vina minggu depan, langkah mitigasi teknis apa yang paling masuk akal untuk menangani aneka format penomoran surat lama yang belum sempat dipetakan ke dalam pola regex tanpa harus melatih ulang seluruh arsitektur model dari nol?
3. Bagaimana lo merancang skenario pengujian data (*data split & test validation*) yang objektif untuk membuktikan ke Bu Retno bahwa penurunan akurasi pada dokumen berstempel atau bertabel miring bukan karena kegagalan model AI, melainkan batasan pada lapisan pra-pemrosesan citra?

---

Jam di sudut kanan bawah laptop gue sudah lewat dari pukul delapan malam. Suara deru kendaraan di Jalan Tol Jagorawi yang biasanya kedengaran lamat-lamat dari jendela ruang tengah mulai tertelan suara gerimis tipis yang membasahi aspal komplek. Segelas seduhan teh chamomile gue di samping mousepad bahkan sudah dingin tanpa sempat gue sesap habis gara-gara seharian menyisir baris ekspresi reguler Aris yang bocor ke mana-mana. 

Selamat malam dari Bogor, Sar. Semoga minggu depan lo bisa baca satu paper tanpa harus nemu repo yang bikin panik.

Nik
