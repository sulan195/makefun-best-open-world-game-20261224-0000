# Panel brief — TIDEWALKER rev4 (best-open-world-game-20261224-0000)

Repo: https://github.com/sulan195/makefun-best-open-world-game-20261224-0000
Deadline final 27 Des 2026 07.00 WIB. Pool $175 top-50. Rev3 tersubmit
ronde 1 (submission 01a2a87e, commit 2a64488) — slot aman; rev4 adalah
push keras sesudahnya, BELUM tersubmit. Submit final T-30 menit.

Vonis panel laptop rev3 (24 Des 14.24–14.30 WIB): AI Studio 5,0/10
win 47% est ~#4.100; Gemini web 5,0/10 win ~48% est ~#4.300 —
PERBAIKI DULU jauh luar zona top-50 (batas edisi sejenis 73,67%/
72,19%). Daftar cacat: HUD enam kotak berat memakan tepi frame, tepi
bidang laut bocor di ketinggian glider, label peta menabrak
("K◆ang Lighthouse"), tanah polos tak bertekstur, geometri primitif,
partikel kotak.

Rev4 menjawab, terukur:
(1) HUD 6 kotak → 5: pelat brand TIDEWALKER kanan-atas DICABUT (nama
    pindah ke judul minimap "TIDEWALKER · ATLAS — M"); kartu quest
    348→292px, status 348→292px, kompas 336→272px, minimap
    180→148px, toast 508→440px, margin panel 10→7; toast dan prompt
    interaksi tidak pernah tampil bersamaan (satu pelat bawah).
(2) Laut: bidang 5,2x → 16x WORLD_R (tepi jauh di luar far plane
    kamera 1600→4200), warna horizon langit disamakan ke laut senja,
    fog_sky_affect 0,35→0,65; pose glider lebih rendah/dekat
    (pitch 0,27→0,10) pulau mengisi frame.
(3) Peta: offset label per-landmark (Karang/Port Lampion/Sunyi/
    Crystal tidak lagi tertimpa penanda), outline gelap semua label,
    grid atlas 76→112 (garis pantai lebih halus, kurang pixel-block).
(4) Tanah: noise patch multi-skala diperkuat (grain terlihat skala
    screenshot); partikel burst + fireflies kotak → bola bulat;
    beam lentera/objective dirampingkan + lebih transparan.

Screenshot (urutan dossier, 1280x720, semua <256KiB):
1. 1-cover-karang-lantern.jpg — orb Karang menyala, HUD ramping
   tanpa pelat brand, lentera 3/8 deeds 2/5.
2. 2-atlas-map.jpg — label bersih nol tabrakan, rute emas Bab 4.
3. 3-sail-to-karang.jpg — berlayar 24 km/h, satu pelat bawah.
4. 4-glide-last-light.jpg — glider 51 km/h ke Sunyi Temple,
   lentera 7/8 deeds 4/5, horizon laut bersih.

Isi terukur sama: 5 distrik, 5 deeds, 10 landmark, 8 bab (2.448m),
3 kendaraan + jalan kaki, 40 mutiara, 12 lore, 18 NPC, siang-malam,
cuaca, minimap + peta besar, fast-travel. Simtest PASS 18/18.
Pindai visual resolusi penuh 4/4 oleh Muse: nol overflow/tabrak
label. Sisa jujur: geometri masih primitif low-poly (kelas visual
belum naik kelas), garis horizon laut/langit masih terbaca di shot
glider walau sudut bidang laut sudah hilang.

Baseline zona (gerbang f): middle of the pack belum tersedia (blind);
batas top-50 edisi sejenis flight 73,67%, escape-room 72,19%.

Pertanyaan wajib panel: apakah entri ini akan diingat besok, dan
kenapa? Skor /10 + win% + estimasi peringkat vs top-50, cacat visual
per screenshot, dan urutan perbaikan paling berdampak sebelum
deadline 27 Des 07.00 WIB. Vonis SUBMIT hanya bila estimasi masuk
zona hadiah.
