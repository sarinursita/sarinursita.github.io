# STATE.md

<!-- Ditimpa setiap akhir sesi. Satu-satunya sumber posisi kerja. -->

## Now

**Jurnal Ana batch sesi 12 digenerate (Minggu 27 Des 2026, Wiz).** Tiga draft `draft: true`, gate LOLOS 3/3,
pembuka/pamungkas BERSIH 3/3, body == WS byte-exact 3/3 (`verify-body-vs-ws.py` EQUAL: True). Model:
PPOP + PLDP `gemini/models/gemini-3.6-flash` (biaya 0); **PCPS tier 1 balas 503 → tier 2
`sumopod/gemini/gemini-3.8-flash`**, DeepSeek tidak kepakai.
- PPOP101 S12 (Sel 29 Des) *Saat Otak Kita Capek Berpikir, Kenapa Hati yang Malah Terasa Sesak?*, 1.390 kata,
  chat 1861 / ws_msg 22423, murid **Raka** (TK, nama baru).
- PLDP101 S12 (Kam 31 Des) *Kenapa Makin Dewasa, Kita Malah Makin Pengen Berbagi?*, 1.309 kata,
  chat 1862 / ws_msg 22425, kasus **Miss Claire** (rekan guru kanon) burnout.
- PCPS101 S12 (Sab 2 Jan 2027) *Saat Rumah Retak dan Dapur Dingin: Catatan Kecil tentang Anak yang
  Tertinggal*, 1.528 kata, chat 1863 / ws_msg 22428, murid **Daffa** (TK, nama baru).
- Edit surgical (WS in-place + file blog + arsip): pembuka cuaca → cold open 3/3, "Mbak"/"Mbak Sari" →
  "Sari"/"kamu" (PPOP 21×, PLDP 19×, PCPS 17×), PLDP `catatannya Andika`/H1 `Jurnal Ana:` di body/`Mas Yusuf`/
  `Miss Emma` dibereskan, PPOP `Christchurch` → `Wellington` + em dash 3× dibuang, PCPS `Universitas Princeton`
  → `sebuah universitas di Amerika`, `Leo` → `Raka` (PPOP) / `Daffa` (PCPS). **Belum tayang** — nunggu "gas"
  Sari (flip `draft: false` satu baris). Sesi 11 (22/24/26 Des) juga masih `draft: true`.


**Jurnal Ana batch sesi 11 digenerate (Minggu 20 Des 2026, Wiz).** Tiga draft `draft: true`, gate LOLOS 3/3,
pembuka/pamungkas BERSIH 3/3, body == WS byte-exact 3/3 (`verify-body-vs-ws.py` EQUAL: True). Model
`gemini/models/gemini-3.6-flash` (key Gemini Sari, biaya 0), fallback tidak kepakai.
- PPOP101 S11 (Sel 22 Des) *Kenapa Anak-Anak Suka Breakdown Saat Melihat Hal Baru? (Dan Rahasia Otak Manusia
  Menurut Islam)*, 1.231 kata, chat 1838 / ws_msg 22344, murid Toby (kanon).
- PLDP101 S11 (Kam 24 Des) *Kenapa Usia 20-an Terasa Seperti Rumah yang Belum Selesai Dibangun?*, 1.527 kata,
  chat 1839 / ws_msg 22347, kasus Fikri (walk-on, nama baru).
- PCPS101 S11 (Sab 26 Des) *Kenapa Anak Penurut Belum Tentu Hasil Pengasuhan yang Sukses?*, 1.409 kata,
  chat 1840 / ws_msg 22348, kasus anak 4 th tanpa nama.
- Edit surgical (WS in-place + file blog + arsip): pembuka cuaca dibuang 3/3, "Mbak Sari" → "Sari"/"kamu"
  (37 sebutan), PLDP "Auckland" dihapus (kanon = Wellington), "kampus Western" → "kampusku", 2 em dash →
  koma, "Rasullullah" → "Rasulullah". **Belum tayang** — nunggu "gas" Sari (flip `draft: false` satu baris).

**Jurnal Ana PCPS101 S10 tayang 20 Des** (publish setelah Sari approve, `date` field tetap slot
`2026-12-19T08:15:00+07:00`). Post *Kenapa Anak Kecil Bisa Tahu Rumah Kita Sedang 'Mendung'?* (ws_msg 22261,
1.182 kata API, body == WS byte-exact), live 200 di
`/blog/jurnal-ana-kenapa-anak-kecil-bisa-tahu-rumah-kita-sedang-mendung/`, kartu muncul di `/blog/`. Gate LOLOS,
pembuka/pamungkas BERSIH (WARN frasa umum lintas post). Revisi Sari sebelum tayang (3 tahap): ejaan
**Hamden → Hamdan**, nama penulis diulang 5× → 1× body (+1 summary) dengan sebutan buku *Menumbuhkan Iman pada
Anak* sekali, dan **framing "catatan kuliah yang kamu kirim" dihapus** (materi = yang Ana pelajari, bukan kiriman
Sari). **Sesi 10 tuntas 3/3**; tak ada draft `draft: true` tersisa; batch sesi 11 (22/24/26 Des) belum digenerate.

**Jurnal Ana PLDP101 S10 tayang 17 Des 18:40 WIB** (publish setelah Sari approve, `date` field tetap slot
`2026-12-17T08:15:00+07:00`). Post *Pintu Kamar yang Tertutup Rapat dan Rahasia Menghadapinya* (ws_msg 22259,
1.426 kata API, body == WS byte-exact), commit `5f0cd30`, live 200 di
`/blog/jurnal-ana-pintu-kamar-yang-tertutup-rapat-dan-rahasia-menghadapinya/`, kartu muncul di `/blog/`. Gate
LOLOS, pembuka/pamungkas BERSIH. Revisi Sari pagi 17 Des (`modul/materi kita` → milik Ana, 4×) sudah masuk WS +
arsip + HTML live. **Sesi 10 sisa 1 draft `draft: true`**: PCPS101 (19 Des, msg 22261).

**Jurnal Ana PPOP101 S10 tayang 15 Des 16:05 WIB** (publish setelah Sari approve, `date` field tetap slot
`2026-12-15T08:15:00+07:00`). Post *Kenapa Kita Sering Hidup Seperti Robot Tanpa Jiwa?* (ws_msg 22257, 1.450 kata
API, body == WS byte-exact), commit `f27a074`, live 200 di
`/blog/jurnal-ana-kenapa-kita-sering-hidup-seperti-robot-tanpa-jiwa/`, kartu muncul di `/blog/`. Gate LOLOS,
pembuka/pamungkas BERSIH. Murid: **Toby** (4 th, TK) — anak kanon yang sama dengan post 10 Nov (2/30 post),
dipertahankan.

**Ian's Notebook Ep034-036 antre (batch Minggu 20 Des 2026, Wiz).** Tiga draft `draft: true`, jadwal tayang
21/23/25 Des 2026 05:00 WIB, nunggu approve Sari. Chat WS 1823/1824/1825, `ws_msg` 22308/22310/22312, body
file == `normalize_body(ws)` (diverifikasi ketiganya). Model `sumopod/gemini/gemini-3.8-flash` — tingkat 1
`gemini/models/gemini-3.6-flash` balas 503 di post 034, jadi 035-036 mulai dari tingkat 2 sesuai aturan
fallback; DeepSeek tidak kepakai. Fix kecil di file + `POST /api/message/<id>` in-place: 034 `Anda`→`Bapak/Ibu`
+ `anak saya`→`anakku`; 035 `*Lek*`→`*Kalau*`; 036 bukaan tanpa `Sar,`, `Lek`×2 + `Kalo`→`Kalau`, `satu hukum
besi` (dipakai 035) → `satu hal yang nggak bisa ditawar`. Karakter baru: **Tante Fenny** (walk-on pelanggan toko
kain Papi, ep034, sudah dilog). Cast: 034 Ci Mel, 035 Kevin, 036 Mas Hendra.

| Ep | Post | Tayang | Kata |
|---|---|---|---|
| 026 | `ians-notebook-026-tipografi-readability` | 2 Des | 1.456 |
| 027 | `ians-notebook-027-hook-pembuka-kelas` | 4 Des | 1.288 |
| 028 | `ians-notebook-028-caption-wajib-aksesibilitas` | 7 Des | 1.327 |
| 029 | `ians-notebook-029-lulus-kompeten-bukan-selesai-modul` | 9 Des | 1.365 |
| 030 | `ians-notebook-030-silabus-satu-halaman-rps-d1` | 11 Des | 1.229 |
| 031 | `ians-notebook-031-skkni-standar-industri-bootcamp` | 14 Des 17:29 | 1.138 |
| 032 | `ians-notebook-032-difusi-inovasi-rogers` | 16 Des 07:13 | 1.178 |
| 033 | `ians-notebook-033-rolling-fitur-wa-satu-per-minggu` | 18 Des 07:01 | 1.266 |
| 034 | `ians-notebook-034-testimoni-alumni-mouth-marketing` | 21 Des (queue) | 1.419 |
| 035 | `ians-notebook-035-skrip-satu-halaman-storyboard` | 23 Des (queue) | 1.308 |
| 036 | `ians-notebook-036-mic-dulu-kamera-belakangan` | 25 Des (queue) | 1.236 |

- Queue sekarang = batch 034-036 (21/23/25 Des 2026), nunggu approve; Ep037 berikutnya masih di spec tekpen.
- Rotasi cast batch 034-036: 034 Ci Mel, 035 Kevin (balik setelah istirahat di 031-033), 036 Mas Hendra.

Last session: 2026-12-27 · wiz · Catatan Nik batch C (Jumat 1 Jan 2027) draft: #066 Metpen m13 (1.930 kata, seed D48, ws 1865/22435), model sumopod gemini-3.8-flash (tier 1 503), gate 0 temuan, nunggu approve

**Catatan Nik batch A (Sen–Sel 21–22 Des 2026, Wiz).** Dua draft `draft: true` nunggu approve, model
`gemini/models/gemini-3.6-flash` (biaya 0, fallback tidak kepakai), gate `check-frontmatter` 0 temuan,
body file == WS msg (revisi Wiz dikirim ulang sebagai pesan model):
- #057 SSAD m12 (Sen 21 Des) *Janji Vina di Lantai 28 dan Berkas Tanpa Tanggal Lahir*, 1.400 kata, seed D39,
  chat 1826 / ws_msg 22315. Pak Budi (klien) masuk `CHARACTER-LOG`.
- #058 IAI m12 (Sel 22 Des) *Tiga Ribu Foto Kamar Mandi Miring dan Halusinasi Angka Sembilan Puluh Empat
  Persen*, 1.517 kata, seed D40, chat 1827 / ws_msg 22318.
- Antrean §4a habis (D1–D38 semua terpakai); D39–D40 ditulis Wiz lalu ditandai terpakai.

**Catatan Nik batch B (Rab–Kam 23–24 Des 2026, Wiz).** Dua draft `draft: true` nunggu approve, model
`gemini/models/gemini-3.6-flash` (biaya 0, fallback tidak kepakai), gate `check-frontmatter` 0 temuan,
body file == WS msg (revisi Wiz dikirim ulang sebagai pesan model, ws_msg sudah menunjuk pesan revisi):
- #059 SD m12 (Rab 23 Des) *Slide Deck Konferensi Tech dan Fantasi Arsitektur Tanpa Biaya di Lantai 28*,
  1.718 kata, seed D41, chat 1836 / ws_msg 22341. Vina, Aris; Bram cuma sebut lewat ("masih di kepalanya
  Mas Senior yang udah resign").
- #060 SIS m12 (Kam 24 Des) *Menjumlahkan Delapan Puluh Lima Juta Rupiah dengan Angka Empat Koma Lima di
  Lantai Dua Puluh Delapan*, 1.650 kata, seed D42, chat 1837 / ws_msg 22342. Vina, Aris, Dylan sebut lewat.
- D41–D42 ditulis Wiz (antrean §4a habis) lalu ditandai terpakai; tak ada karakter baru.

**Catatan Nik batch C (Jumat 25 Des 2026, Wiz).** Satu draft `draft: true` nunggu approve, model
`gemini/models/gemini-3.6-flash` (biaya 0, fallback tidak kepakai), gate `check-frontmatter` 0 temuan,
body file == WS msg (revisi Wiz di-POST in-place ke msg 22352, id tidak berubah):
- #061 Metpen m12 (Jum 25 Des) *Angka Merah Tiga Puluh Empat Persen dan Sulap Sinonim di Lantai Dua Puluh
  Delapan*, 1.735 kata, seed D43, chat 1842 / ws_msg 22352. Vina, Aris; Bram cuma sebut lewat.
- Antrean §4a habis (D1–D42 semua terpakai) → D43 ditulis Wiz lalu ditandai terpakai; tak ada karakter baru.

**Catatan Nik batch C (Jumat 1 Jan 2027, Wiz).** Satu draft `draft: true` nunggu approve, model
`sumopod/gemini/gemini-3.8-flash` (tier 1 `gemini/models/gemini-3.6-flash` balas 503 di percobaan pertama →
jatuh ke tier 2, DeepSeek tidak kepakai, biaya bukan 0 tapi tambahan), gate `check-frontmatter` 0 temuan,
body file == WS msg:
- #066 Metpen m13 (Jum 1 Jan 2027) *Proposal Jam Dua Pagi, Kotak-Kotak Bisu, dan Lembar Pengesahan Bodong di
  Lantai Dua Puluh Delapan*, 1.930 kata, seed D48, chat 1865 / ws_msg 22435. Vina, Aris; tak ada karakter baru.
- Antrean §4a habis (D1–D47 semua terpakai) → D48 ditulis Wiz lalu ditandai terpakai; percobaan 1 (chat 1864,
  1.185 kata) dan permintaan perpanjangannya dibuang karena melenceng.

**Catatan Nik m09: #042-#046 sudah tayang semua (4 Des 2026).**

| # | Post | Matkul | Status | Kata |
|---|---|---|---|---|
| 042 | `catatan-nik-implementasi-ai-m09` | IAI m09 | tayang 2 Des 12:55 WIB | 1.430 |
| 043 | `catatan-nik-analisa-dan-desain-smart-system-m09` | SSAD m09 | tayang 30 Nov 10:21 | 2.095 |
| 044 | `catatan-nik-software-design-m09` | Software Design m09 | tayang 2 Des 12:56 WIB | 1.507 |
| 045 | `catatan-nik-smart-information-system-m09` | SIS m09 | tayang 3 Des 10:23 WIB | 1.552 |
| 046 | `catatan-nik-metodologi-penelitian-m09` | Metpen m09 | tayang 4 Des 06:05 WIB | 1.605 |

- Nomor urut ikut urutan generate/POST-LOG, bukan tanggal tayang: #043 (SSAD) terbit 30 Nov, #042 (IAI) jadwalnya 1 Des.
- Materi m09 disusun dari **RPS**, bukan modul, karena modul/slide m09 belum terbit di LMS.
- #046 tayang lewat `daily_blog.py --approve`; file repo == WS msg 22104 (1.605 kata, byte-exact), fix guardrail "draf tugas gue" sudah ada di dua sisi sebelum tayang. Live 200.
- Kanon Aris: direkrut ~13 Okt 2026. Di #042 (1 Des) usianya di tim ~7 pekan, jadi frasa "belum genap dua bulan" masih benar — tapi frasa relatif begini cepat basi, ganti dengan penanda tanpa jangka waktu kalau post berikutnya menyebut dia lagi.

**Catatan Nik edisi evaluasi pra-UTS: SUDAH TERBIT SEMUA (5 post, 21 Nov 2026).**
Sari memutuskan publish borongan hari ini (bukan bertahap 23-27 Nov seperti rencana awal), karena UTS Senin 23 Nov.

| # | Post | Matkul | Jam terbit |
|---|---|---|---|
| 037 | `catatan-nik-evaluasi-ssad-m07` | SSAD | 05:50 |
| 038 | `catatan-nik-evaluasi-implementasi-ai-m07` | IAI | 06:00 |
| 039 | `catatan-nik-evaluasi-software-design-m07` | Software Design | 06:10 |
| 040 | `catatan-nik-evaluasi-smart-information-system-m07` | SIS | 06:20 |
| 041 | `catatan-nik-evaluasi-metodologi-penelitian-m07` | Metpen | 06:30 |

- `draft: false` kelimanya; tanggal digeser ke 21 Nov (jam-jamnya sudah lewat saat publish).
- Deploy: GitHub Actions run `44897612021` success; kelima URL dicek balas 200.
- Halaman matkul `msi.cerivitas.com/materi/<matkul>/` sekarang menaut "Refleksi Catatan Nik sebelum UTS" ke post evaluasi masing-masing (msi-study commit `06a3472`).
- Slot Senin–Kamis 23–26 Nov: **nol post baru**. Keempatnya sudah tertutup edisi evaluasi di atas (batch Minggu 22 Nov bagian A = Sen–Sel, bagian B = Rab–Kam). Materi m08 tidak ada karena pekan 8 = UTS (kedua matkul lompat m07 → m09).

**Jurnal Ana: PPOP101 sesi 8 tayang 1 Des (telat sehari, publish 2 Des 13:0x WIB).** msg 22098, 1.464 kata,
`date` tetap `2026-12-01T08:15+07:00`. Sisa sesi 8 masih di WS: **PLDP101 (3 Des, msg 22100, chat 1773)** dan
**PCPS101 (5 Des, msg 22102, chat 1774)** — dua-duanya belum tayang, nunggu approve Sari.

**Antrean draft blog: kosong.**

## Next

1. Tunggu approve Sari per matkul → set `approved: true`, cron yang tayangin jam 06:00/12:00 WIB.
2. Urutan ikut jadwal kelas: PLDP (Sen pagi), PCPS (Sen malam), ENES (Sel pagi), PPOP (Sel malam),
   PPIP (Rab pagi), ISGS (Rab malam). PPOP udah tayang duluan, slotnya dipakai PLDP.

## Blockers / open questions

- — (link Gitea writing-repository 404 kalau dibuka tanpa login: repo private, bukan link salah)

## Dead ends (jangan diulang)

- Script `publish-dean-due.sh` sempat push pakai askpass Gitea; repo blog cuma punya remote
  `origin` = GitHub, push-nya gagal diam-diam (`|| true`). Sudah dibenerin: cukup `git push origin`.

## Deployment / domain

Situs sekarang di **https://sarinursita.my.id** (GitHub Pages, workflow `deploy.yml`).
- DNS di panel Sumopod (NS `ns1/ns2.sumopod.com`): 3× A root @ → 185.199.109/110/111.153
  (yang .108 belum ditambah, tidak wajib), CNAME `www` → `sarinursita.github.io`.
- `static/CNAME` = `sarinursita.my.id`, `hugo.toml` baseURL ikut domain baru.
- `www` + domain lama `sarinursita.github.io` dua-duanya 301 ke domain utama. HTTPS enforced.
- Sertifikat GitHub aktif s/d 2027-02-01. Branch `custom-domain` sudah di-merge ke `main`.

## Last session

- 2026-12-27 · wiz · Catatan Nik batch C (Jumat 1 Jan 2027) draft: #066 Metpen m13 *Proposal Jam Dua Pagi, Kotak-Kotak Bisu, dan Lembar Pengesahan Bodong di Lantai Dua Puluh Delapan* (1.930 kata, seed D48, ws 1865/22435); model sumopod gemini-3.8-flash (tier 1 503), gate check-frontmatter 0 temuan; antrean §4a habis → D48 ditulis Wiz
- 2026-12-20 · wiz · Catatan Nik batch C (Jumat 25 Des) draft: #061 Metpen m12 *Angka Merah Tiga Puluh Empat Persen dan Sulap Sinonim di Lantai Dua Puluh Delapan* (1.735 kata, seed D43, ws 1842/22352); gate check-frontmatter 0 temuan; antrean §4a habis → D43 ditulis Wiz
- 2026-12-20 · wiz · Catatan Nik batch A (Sen–Sel 21–22 Des) draft: #057 SSAD m12 *Janji Vina di Lantai 28…* (1.400 kata, seed D39, ws 1826/22315) dan #058 IAI m12 *Tiga Ribu Foto Kamar Mandi Miring…* (1.517 kata, seed D40, ws 1827/22318); gate check-frontmatter 0 temuan; antrean §4a habis → D39–D40 ditulis Wiz; karakter baru Pak Budi
- 2026-12-20 · wiz · Jurnal Ana PCPS101 S10 (msg 22261, *Kenapa Anak Kecil Bisa Tahu Rumah Kita Sedang 'Mendung'?*) tayang setelah approve Sari; gate LOLOS, body == WS byte-exact (1.182 kata), live 200; revisi pra-tayang: Hamden→Hamdan, nama penulis 5×→2×, framing "catatan kuliah yang kamu kirim" dihapus; sesi 10 tuntas 3/3
- 2026-12-15 · wiz · Jurnal Ana PPOP101 S10 (msg 22257, *Kenapa Kita Sering Hidup Seperti Robot Tanpa Jiwa?*) tayang 16:05 WIB setelah approve Sari; gate LOLOS, body == WS byte-exact (1.450 kata), live 200; Toby = anak kanon yang sama dengan 10 Nov (2/30 post); sisa PLDP 17 Des + PCPS 19 Des `draft: true`
- 2026-12-14 · wiz · Ian's Notebook Ep031 (SKKNI) tayang 17:29 WIB, Ep032/033 masih draft
- 2026-12-13 · wiz · Catatan Nik batch bagian B (Rab–Kam 16–17 Des) draft: #054 SD m11 *Kotak-Kotak Rapi di Lampiran…* (1.569 kata, seed D36, ws 1812/22250) dan #055 SIS m11 *Menjual Kemenangan di Bulan Pertama…* (1.726 kata, seed D37, ws 1813/22252); gate check-frontmatter 0 temuan, dua-duanya `draft: true` nunggu approve
- 2026-12-12 · wiz · Jurnal Ana PCPS101 S9 (msg 22188, *Anak yang Nggak Menangis Waktu Ditinggal…*) tayang 07:47 WIB setelah approve Sari; body == WS byte-exact (1.869 kata), gate LOLOS, live 200; sesi 9 tuntas 3/3
- 2026-12-10 · wiz · Jurnal Ana PLDP101 S9 (msg 22186, *Mengapa Remaja Sering Terlihat Rumit…*) tayang 20:30 WIB setelah approve Sari; gate bersih, live 200; keputusan Leo = nama berulang boleh karena anaknya sama (3/26 post); sisa PCPS101 S9 (12 Des) nunggu approve
- 2026-12-04 · wiz · Catatan Nik #046 (Metpen m09) tayang 06:05 WIB setelah approve Sari; file==WS msg 22104 (1.605 kata), live 200; seri m09 selesai 5/5
- 2026-12-03 · wiz · Catatan Nik #045 (SIS m09) tayang 3 Des 10:23 WIB setelah approve Sari tanpa edit; gate 0 temuan, drift file==WS msg 22096 ratio 1.0, live 200; sisa #046 Metpen (4 Des)
- 2026-12-02 · wiz · Jurnal Ana PPOP101 S8 (msg 22098) tayang, date tetap 1 Des; gate bersih, body == WS byte-exact; sisa PLDP (3 Des) + PCPS (5 Des) nunggu approve
- 2026-12-02 · wiz · Catatan Nik #042 (IAI m09) + #044 (SD m09) tayang 12:55/12:56 WIB setelah approve Sari; #043 ternyata sudah live 30 Nov (POST-LOG masih draft, sudah dibetulkan); sisa #045 (3 Des) + #046 (4 Des)
- 2026-11-30 · wiz · batch Ian Ep028-030 draft (caption WCAG, CBT/KKNI L2, silabus 1 halaman + RPS D1), semua nunggu approve
- 2026-11-29 · wiz · Catatan Nik #043 (SSAD m09) dan #044 (SD m09) draft, materi dari RPS karena modul belum terbit
- 2026-11-22 · wiz · batch Catatan Nik bagian B (Rab–Kam 25–26 Nov): materi m08 tidak ada (pekan UTS), slot tertutup edisi evaluasi #039/#040, nol post baru
- 2026-11-22 · wiz · batch Catatan Nik Sen-Sel: slot 23-24 Nov sudah tertutup edisi evaluasi pra-UTS yang tayang 21 Nov (nol post baru); POST-LOG #037-#041 disamakan jadi `tayang`
- 2026-11-21 · wiz · 5 catatan Nik evaluasi pra-UTS terbit sekaligus (SSAD/IAI/SD/SIS/Metpen), tautan dari halaman matkul msi-study disambungkan
- 2026-11-09 · wiz · Catatan Nik #030 SSAD m06 tayang 05:32 WIB; #031 SD m06 masih draft (WS 1702)
- 2026-11-08 · wiz · Jurnal Ana PCPS101 S4 tayang (msg 21710, date tetap 7 Nov); sesi 5 (3 draft) siap di WS 1697-1699
- 2026-11-05 · wiz · Jurnal Ana PLDP101 S4 tayang (msg 21708, 1.781 kata); aturan nama murid: boleh berulang kalau anak sama, jangan jadi default
- 2026-11-04 · wiz · Ian Ep014 (ADDIE) tayang; Ep013 revisi kanon Nadia (lemburan/tapi karena); POST-LOG 013-014 dirapikan
- 2026-11-03 · max · Pindah blog ke domain sendiri `sarinursita.my.id` (DNS + Pages + HTTPS live)
- 2026-11-03 · wiz · Dean: PCPS live, 4 matkul approved, WA format dirapikan (kopi + ceklist)
- 2026-11-04 · wiz · Catatan Nik #026 SD m05: draft 2.867 kata, guardrail sweep, WS 1668/21752
