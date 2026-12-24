# TASK_STATE — best-open-world-game-20261224-0000 (Slot 1, siklus 24 Des 2026 09.28 WIB)

Anchor kit: "Make the best open world game" (baris pertama RULES.txt kit segar,
diunduh 24 Des 2026). Deadline 27 Des 2026 07.00 WIB (2026-12-27T00:00Z).
Pool $175, top-50 berbagi. Fee null. Kuota dicek 24 Des ±09.32 WIB:
can_submit true, entries_made 0, cap 6/hari. Blind rounds: R1 cutoff
2026-12-24T18:00Z, lalu 25 Des 12:00Z, 26 Des 06:00Z, final 27 Des 00:00Z.
Juri pairwise dari contact sheet screenshot + outline source; kriteria:
(1) open world lengkap terlihat (map, character, route, landmarks, task,
dunia diseberangi jalan kaki/kendaraan), (2) fun/depth navigasi &
discovery, (3) feel/polish, (4) look/originality, (5) struktur source.

## Bundle dry-run (SEBELUM build) — LULUS thinking_priced
Jalur ekspor database Muse (~/agents mati). Uji 24 Des ±09.32 WIB dengan
kit segar kompetisi ini + sesi ekspor terbukti
(session-365ebff7-...-v5.json, format dokumen JSON harness Muse):
bundle tertulis 48.425 byte; kit check: thinking_priced PASS
("2 usage records, each priced to a known model"),
transcripts_present/recorded/wellformed/run_record/own_work PASS.
Fail yang wajar untuk sesi contoh lama: thinking_in_window (sesi 23 Des,
sebelum open), thinking_reproduces/turns/revised (sesi contoh tidak
menulis entri ini), repo_readme (repo kart). Kesimpulan: jalur bundle
hidup; sesi pembangun ini (mulai sesudah open 24 Des 00:00Z) + orkestrator
wajib diekspor utuh dari database saat submit.

## Gerbang 7 bukti — status
(a) kuota dicek hari sama: YA (di atas).
(b) simulasi gameplay build ini: simtest headless (rute quest otomatis).
(c) vonis panel pada commit persis: PENDING — 2 item panel-queue.json
    (gemini-web + aistudio) menunggu sesi utama; Luna dijalankan koordinator.
(d) slot terakhir & tahan user aktif: kuota 0/6, bukan slot terakhir;
    tidak ada tahan user aktif teramati siklus ini.
(e) pindai visual resolusi penuh: dilakukan koordinator atas 4 screenshot.
(f) middle of the pack: TERBUKTI TIDAK TERSEDIA sebelum R1 — kompetisi
    blind, rounds API 24 Des: judged 0, ranked [null,null,null,null],
    board "hidden". Baseline zona dari edisi sejenis: batas top-50
    flight 73,67%, escape-room 72,19%; panel 5,0/win ~50% = jauh luar
    zona (pelajaran escape/kart). Baseline ini disebut di prompt panel.
    Panen pack wajib sesudah R1 (board ±5 di atas/bawah entri kita).
(g) studi referensi + premis + Nano Banana 3: di bawah, sebelum build.

## Studi referensi (g) — sebelum build
1. ASHLIGHT/Thornwick (pack survival, dipelajari 1 Des): kepadatan
   mengalahkan spektakel; minimap hidup, prop di setiap kuadran,
   makhluk ambient, camp bertumbuh. Diadopsi: uji kepadatan kuadran,
   minimap + peta besar, NPC/hewan ambient di semua distrik.
2. Post-mortem escape-room/kart/racing/arcade: juri menghargai
   KELENGKAPAN + KEJELASAN + konten terhitung (3 cabins/18 locks/40
   hotspots di batas zona; juara racing "20 circuits x2 = 40 layouts").
   Diadopsi: angka konten besar di judul/HUD/README (distrik, landmark,
   quest, koleksi, kendaraan), layar judul = pitch, HUD mengajar.
3. Open-world komersial sebagai bahasa genre (tanpa meniru nama/art):
   landmark vertikal penarik mata (menara/kastel/vulkano), rute jalan
   yang terbaca, fast-travel titik pandang, quest chain yang memaksa
   menyeberangi peta dengan moda berbeda, siklus siang-malam & cuaca.
   Premis pembeda kita: kurir atlas yang menyalakan kembali rantai
   lentera pasang (tide-lanterns) menyeberangi kepulauan yang tenggelam
   perlahan — setiap quest menyalakan satu lentera raksasa yang terlihat
   dari seluruh peta, jadi progres terbaca dari horizon, bukan menu.

Nano Banana 3: TIDAK dipakai putaran pertama. Alasan: panel laptop tidak
bisa didispatch koordinator siklus (satu pintu sesi utama), dan aset
gambar AI tidak masuk build Godot prosedural tanpa risiko gaya tempelan
(penyakit flat). Keputusan ditinjau lagi bila panel menyarankan tekstur/
poster; kebutuhan panel tetap diantrekan.

## Color board — LOCKED (sebelum konsep/build)
- Langit senja: indigo #1d2a52 → peach #f2a65a; malam #0b1026.
- Laut: teal dalam #0e4d5c, buih #bfe8dd.
- Daratan: rumput zaitun #5d7a3a, pasir #e0c184, hutan pinus #2e5339,
  batu vulkanik #4a3f3a, lava/ember #ff7a2f.
- Aksen lentera: emas lentera #ffc857, vermilion gerbang #c8432b.
- UI skin per-game: panel indigo gelap tembus cahaya, bingkai ganda
  brass #b08d4f + rivet, header serif (font bawaan Godot, bukan
  system-ui web), bar gradien emas. DILARANG kit krem/parchment.
Perubahan sesudah LOCKED hanya lewat kontrol perubahan tercatat di sini.

## Hook satu kalimat (konkret)
"Kamu kurir atlas berkerudung lentera yang berjalan, berlayar, naik
gerobak, dan meluncur dari puncak vulkano untuk menyalakan 8 lentera
pasang raksasa di kepulauan yang tenggelam, satu per distrik, sampai
seluruh horizon menyala."

## Skrip 30 detik pertama
0-3s layar judul pitch (judul + hook + angka konten + kontrol).
Klik/Enter → kamera menyapu pelabuhan senja: karakter di dermaga,
lentera pertama padam di depan, penanda rute emas berdenyut ke balai
kota, minimap + kompas + kartu quest "Bab 1: Temui Penjaga Atlas".
Jalan 20 detik mengikuti rute berbatu melewati pasar, NPC, gerobak,
kucing pelabuhan → dialog penjaga → 3 pecahan peta muncul di peta.
Pemain sudah melihat: karakter, rute, landmark, task, peta, kendaraan.

## Skala target (sejak build pertama, pelajaran escape-room)
5 distrik (Pelabuhan Lampion, Hutan Pinus Kabut, Dataran Kincir,
Pesisir Karang, Gunung Bara) + 2 pulau kecil; 10 landmark bernama;
quest chain 8 bab; 40 mutiara pasang; 12 batu lore; 3 kendaraan
(perahu, gerobak, glider) + jalan kaki; 18 NPC; siang-malam + cuaca
(cerah/kabut/hujan); minimap + peta besar; fast-travel lentera menyala.

## Log build
- 24 Des 09.32 WIB bundle dry-run lolos thinking_priced (di atas).
