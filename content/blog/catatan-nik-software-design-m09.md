---
title: "Catatan Nik: Jebakan Delapan Puluh Halaman dan Tanda Tangan Terburu-buru"
subtitle: "Vina mau gue tanda tangan SRS delapan puluh halaman pagi ini juga, padahal isinya nyampur kebutuhan sama solusi teknis dan perubahan dua minggu terakhir cuma lewat grup chat."
type: blog
date: 2026-12-02T12:56:03.794006+07:00
draft: false
ws_chat: 1770
ws_msg: 22094
category: "Collab Journal"
tags: ["study", "collab-journal", "MMSI", "software-design", "srs", "catatan-nik"]
summary: "Gue menahan persetujuan SRS dari vendor portal penyewa gedung. Dokumennya tebal, tetapi tidak punya kriteria penerimaan, mencampur kebutuhan dengan keputusan teknis, dan semua perubahan masuk lewat WhatsApp tanpa change request. Yang gue minta bukan revisi dokumen, tapi sesi validasi dan change log yang benar."
hook: "Tanda tangan klien di atas PDF delapan puluh halaman kelihatan seperti kemajuan, padahal belum ada satu pun requirement yang pernah diuji."
---

Tumpukan kertas setebal delapan puluh halaman itu ditaruh Vina di atas meja kerja gue dengan bunyi berdebam yang cukup keras. Dari lantai 28 SCBD ini, pemandangan lalu lintas Sudirman yang macet total biasanya jadi pelarian gue saat pusing, tetapi pagi ini gue bahkan tidak sempat menoleh ke luar jendela kaca. Vina sudah berdiri di samping partisi meja gue, menyodorkan sebuah pulpen dengan ujung terbuka, meminta persetujuan gue detik itu juga. Katanya, pihak pemilik gedung perkantoran terpadu yang jadi klien utama kami sedang mengejar tenggat peluncuran kuartal depan, dan dokumen *Software Requirements Specification* alias SRS dari vendor portal penyewa gedung harus segera ditandatangani hari ini. Aris duduk di seberang gue, menatap tumpukan kertas itu dengan mata sayu sambil pura-pura sibuk memeriksa lembar sewa ruang kantor. Masalahnya sangat kentara: tidak ada satu pun orang di tim kami yang benar-benar membaca dokumen itu dari halaman pertama sampai halaman terakhir. Begitu gue membuka sepuluh lembar acak, alarm bahaya di kepala gue langsung menyala kencang. Dokumen itu bukan cetak biru sistem yang matang, melainkan jebakan biaya yang siap meledak di akhir proyek.

## Membedakan Apa yang Dibutuhkan dan Bagaimana Cara Bikinnya

Sar, SRS itu sebenarnya sederhana kalau dilihat dari niatnya: dokumen resmi yang menyatakan apa yang harus dilakukan sistem (*what*), bukan bagaimana sistem itu dibangun (*how*). Yang bikin ribet justru standar yang menempel di belakangnya. SRS yang baik harus lengkap, konsisten, tidak ambigu, bisa diuji, bisa dilacak, dan punya prioritas yang jelas. Struktur formalnya juga begitu: pendahuluan berisi tujuan, ruang lingkup, definisi, dan referensi. Lalu deskripsi umum yang menjelaskan perspektif produk, fungsi utama, karakteristik pengguna dari pengelola gedung sampai penyewa lantai kantor, batasan, dan asumsi. Setelah itu baru kebutuhan khusus: fungsional, non-fungsional, antarmuka, basis data, dan batasan desain. Ditutup lampiran dan indeks.

Kenyataannya, dokumen delapan puluh halaman yang disodorkan vendor ini melanggar prinsip paling mendasar tersebut. Dokumen itu mencampuradukkan kebutuhan pengguna dengan keputusan solusi teknis tanpa alasan bisnis yang jelas. Di bab kebutuhan fungsional, gue menemukan poin yang secara eksplisit menuliskan kalimat: "portal penyewa gedung harus memakai *Redis* untuk *caching* sesi dan harus dibangun dalam bentuk aplikasi *mobile* berbasis *framework* tertentu." Ini jelas rancu. Keputusan desain teknis seperti pemilihan *Redis* atau arsitektur aplikasi *mobile* bukan bagian dari kebutuhan inti pengguna gedung. Kebutuhan operasional penyewa gedung itu sederhana: mereka butuh mengajukan izin kerja lembur, memesan fasilitas ruang rapat bersama, atau melaporkan kerusakan pendingin ruangan dengan cepat dari ponsel pintar mereka, tanpa portal mengalami kendala *down* pada jam sibuk pergantian penyewa.

Contoh yang salah seperti kalimat vendor tadi membuat tim kami terikat pada implementasi teknis tertentu sebelum memahami konteks masalahnya. Bentuk penulisan yang benar seharusnya fokus pada perilaku sistem yang terukur: "halaman permohonan akses gedung wajib menampilkan status perizinan secara *real-time* dengan waktu muat maksimal dua detik pada jam sibuk operasional kantor." Kebutuhan yang baik harus berdiri sendiri untuk satu perilaku per nomor, memiliki identitas unik (*Requirement ID*), mencantumkan tingkat prioritas, menyebutkan sumber kebutuhan dari pihak mana, serta memuat kriteria penerimaan (*acceptance criteria*). Di dokumen setebal bantal ini, tidak ada satu pun kriteria penerimaan yang jelas. Hampir seluruh klausul ditulis dengan kalimat pasif yang mengambang, sehingga tim penguji maupun tim pengelola gedung tidak akan tahu parameter pasti kapan suatu fitur dinyatakan selesai dan berhasil.

---

## Tanda Tangan di Kertas Bukan Berarti Sistem Sudah Benar

Vina sempat protes saat gue menahan map persetujuan itu. Bagi divisi *sales*, jadwal peluncuran sistem kepada pemilik gedung adalah harga mati demi menjaga reputasi dan kelancaran pencairan komisi tahunan. Namun, gue mengingatkan Vina tentang konsep *requirement validation* yang gue pelajari di kampus. Validasi itu menjawab satu pertanyaan eksistensial: apakah dokumen ini benar-benar menyatakan sistem yang sesungguhnya dibutuhkan oleh para pengguna gedung? Ini sangat berbeda dengan verifikasi. Verifikasi hanya menanyakan apakah kami membangun sistem dengan cara yang benar sesuai spesifikasi rancangan teknis, sementara validasi memastikan apakah kami membangun barang yang tepat untuk kebutuhan bisnis nyata di lapangan.

Membubuhkan tanda tangan persetujuan klien di atas dokumen PDF setebal delapan puluh halaman bukanlah validasi. Itu cuma formalitas administratif yang berbahaya jika tidak ada satu pun kebutuhan di dalamnya yang diuji menggunakan skenario nyata. Gue menjelaskan ke Aris bahwa validasi yang benar butuh beberapa pendekatan sekaligus:

- **Requirement review lintas disiplin.** Yang duduk di ruangan harus campuran: perwakilan bisnis, pengguna akhir seperti tim operasional gedung dan agen lapangan, pengembang vendor, dan tim penguji. Review yang isinya cuma tim teknis akan lolos dari masalah "ini bukan yang diminta klien".
- **Prototyping.** Bikin purwarupa antarmuka sederhana supaya pengguna bisa bereaksi terhadap alur perizinan sewa ruang kantor, bukan cuma membaca kalimat.
- **Test-case generation.** Kalau analis atau penguji tidak bisa menulis skenario uji untuk satu butir kebutuhan, berarti butir itu belum jelas dan harus ditulis ulang.
- **Use-case walkthrough.** Telusuri alur normal dan jalur gagal, misalnya apa yang terjadi kalau sistem gagal memvalidasi kartu akses saat gerbang gedung mati listrik.

Gue menyodorkan lembar daftar periksa validasi kepada Vina: keabsahan (*validity*), konsistensi antarklausul (*consistency*), kelengkapan cakupan (*completeness*), ketercapaian secara realistis (*realism*), kemampuan untuk diuji (*verifiability*), dan ketiadaan makna ganda (*ambiguity*). Di dokumen vendor tersebut, klausul di halaman dua belas menyatakan bahwa penyewa kantor bisa mengakses rekap tagihan utilitas listrik bulanan kapan saja, tetapi di halaman enam puluh empat tertulis sistem hanya memproses kalkulasi utilitas di akhir periode pembukuan lewat sinkronisasi manual. Ketidakkonsistenan semacam ini kalau lolos sampai tahap pengodean akan memicu konflik besar antara pemilik gedung dan puluhan penyewa kantor multinasional yang menuntut transparansi biaya setiap hari.

---

## WhatsApp Grup Bukan Alat Manajemen Perubahan

Masalah ketiga yang membuat gue bersikeras menolak persetujuan instan ini adalah riwayat percakapan tim kami selama dua minggu ke belakang. Kebutuhan dalam sebuah proyek teknologi informasi memang pasti berubah. Itu hal yang wajar dan manusiawi. Perubahan bisa muncul karena adanya regulasi perpajakan baru terkait sewa komersial dari pemerintah daerah, pengguna yang baru menyadari alur kerja sebenarnya setelah melihat purwarupa portal, atau adanya pembaruan teknologi keamanan jaringan gedung. Namun, yang sangat berbahaya adalah perubahan yang terjadi secara liar tanpa pencatatan resmi. Selama dua pekan terakhir, instruksi modifikasi portal penyewa gedung berseliweran begitu saja di dalam grup percakapan WhatsApp: permintaan penambahan tombol ekspor data penyewa ke format *spreadsheet*, pengubahan format laporan rekonsiliasi keterisian gedung, sampai pengubahan hak akses manajer properti. Semua permintaan itu masuk tanpa *change request*, tanpa analisis dampak, dan tanpa pembaruan nomor versi dokumen.

Gue menegaskan kepada Vina dan Aris bahwa tata kelola manajemen perubahan kebutuhan (*requirement change management*) punya alur formal yang tidak boleh ditawar demi keselamatan anggaran proyek. Setiap usulan perubahan wajib diawali dengan formulir *change request* tertulis. Langkah berikutnya adalah melakukan *impact analysis* yang komprehensif, yaitu meneliti dampak perubahan tersebut terhadap lima aspek utama: perkiraan pembengkakan biaya, pergeseran jadwal peluncuran gedung, rancangan arsitektur sistem, skenario pengujian, serta keterkaitannya dengan butir kebutuhan lain yang sudah disetujui. Setelah analisis dampak selesai dipaparkan, barulah kelompok pemutus resmi atau *Change Control Board* (CCB) memutuskan apakah perubahan itu diterima, ditolak, atau ditunda ke rilis tahun depan. Semua keputusan wajib didokumentasikan secara tertulis, diikuti dengan implementasi teknis, pembaruan dokumen pelacak, dan komunikasi terbuka kepada semua pihak yang terdampak.

Kunci utama dari keberhasilan analisis dampak adalah kepemilikan *traceability matrix* atau matriks keterlacakan, yaitu tabel terstruktur yang menghubungkan setiap butir kebutuhan bisnis dengan modul desain, baris kode program, dan kasus uji yang relevan. Di dokumen vendor ini, tidak ada matriks tersebut. Tanpa adanya keterlacakan, menghitung dampak penambahan satu tombol ekspor laporan sewa hanyalah tebakan buta yang berisiko merusak modul pelaporan keuangan milik Pak Fajar. Gue mengingatkan Vina bahwa dokumen delapan puluh halaman ini harus kami tetapkan dulu sebagai *baseline*, yakni versi dasar SRS yang disetujui secara resmi sebagai titik acuan bersama.

Kalaupun nanti pengembang memakai pendekatan *Agile*, konsep dasar ini tetap berlaku. Perubahan kebutuhan akan dikumpulkan ke dalam *product backlog* dan diprioritaskan ulang pada setiap sesi perencanaan *sprint*, tetapi *baseline* cakupan kerja per *sprint* dan catatan keputusan perubahan tetap wajib ada, bukan ditentukan lewat obrolan santai di ruang obrolan ponsel. Begitu Vina menyadari bahwa biaya perbaikan sistem di akhir proyek bisa membengkak hingga puluhan kali lipat dan berpotensi memotong anggaran pemeliharaan gedung kami, dia akhirnya menurunkan pulpennya dan menyetujui sesi validasi ulang.

---

## Menurut lo gmn? 🤔

1. Dalam konteks portal penyewa gedung perkantoran mewah dengan ratusan penyewa korporat, bagaimana lo merancang matriks penentuan prioritas kebutuhan fungsional saat ada konflik kepentingan antara pemilik gedung yang ingin efisiensi energi maksimal dan penyewa korporat yang menuntut fasilitas pendingin ruangan menyala non-stop tanpa prosedur birokrasi rumit?
2. Jika dokumen SRS sudah terlanjur dijadikan *baseline* kontrak kerja sama dengan vendor teknologi, kriteria apa saja yang menurut lo paling kritis untuk dimasukkan ke dalam kerangka kerja *impact analysis* sebelum lo menyetujui revisi alur kerja perpanjangan masa sewa (*lease renewal*) yang mendadak diminta oleh tim legal konsultan properti?

Aris sekarang sedang sibuk mengirimkan undangan kalender untuk sesi validasi dua jam bersama tim operasional lapangan dan penguji sistem besok pagi. Vina sudah kembali ke ruangannya sambil membawa berkas perjanjian sewa lantai lain, meninggalkan gue dengan tumpukan catatan teknis yang harus segera gue rapikan sebelum jam kantor selesai.

Kalau lo nanti ketemu dokumen tebal yang minta ditandatangani buru-buru, cek dulu apakah ada kriteria penerimaannya. Teori rekayasa perangkat lunak cuma berguna kalau dipakai buat nahan tangan orang, bukan buat hafalan ujian di atas kertas.

Nik
