# Panel brief — TIDEWALKER rev3 (best-open-world-game-20261224-0000)

Repo: https://github.com/sulan195/makefun-best-open-world-game-20261224-0000
Deadline final 27 Des 2026 07.00 WIB. Pool $175 top-50. Blind rounds:
R1 cutoff 24 Des 18:00Z (25 Des 01.00 WIB). Juri pairwise dari contact
sheet + outline.

Vonis rev2: Luna 6,3/10 win 58–64% PERBAIKI DULU; panel laptop
Gemini web 4,0/10 win 36–44% est #5.400, AI Studio 4,5/10 win ~46%
est #4.200 — jauh luar zona top-50 (batas edisi sejenis 73,67%/
72,19%). Rev3 menjawab cacat pemblokir panel + Luna:
(1) HUD ramping tanpa overflow/tabrak di 4/4 screenshot (kartu quest
348px, kompas terpisah, toast di pelat bawah-tengah, modal peta
menyembunyikan HUD lain, minimap 180px, baris kontrol di dalam batas);
(2) cover: orb lentera emas raksasa dominan utuh di tengah frame,
pelat judul TIDEWALKER + hook di kanan atas tiap frame, kurir +
tide pools di foreground, vignette;
(3) state demo bervariasi & masuk akal: lentera 3/8→2/8→7/8,
mutiara 11/7/23, lore 3/2/7, deeds 2/1/4, kecepatan 12/24/51 km/h;
(4) 5 aktivitas khas distrik ber-mekanik (district deeds): Sort the
Catch, Dive the Tide Pools, Thresh the Harvest, Gather Glowcaps,
Forge an Ember Charm — prop cluster terbaca, E-interact, counter
deeds x/5 di HUD, penanda berlian + label di peta besar;
(5) bukti loop di HUD: rantai lentera ●●●○○○○○ 3/8 + deeds, quest
aktif + bearing + jarak, koleksi, kendaraan bergerak;
(6) kepadatan tanah terlihat: rumput instanced 5.600 lebih besar/
kontras, bunga lebih besar, speckle pasir/abu, laut diperluas
(tidak ada sudut 90°), wake perahu transparan, peta grid lebih rapat.

Screenshot (urutan dossier):
1. 1-cover-karang-lantern.jpg — orb lentera Karang baru menyala
   dominan, mercusuar belang, kurir, tide pools turquoise, Bab 4,
   lentera 3/8 deeds 2/5 mutiara 11/40, judul TIDEWALKER.
2. 2-atlas-map.jpg — peta besar tanpa HUD lain menimpa, 10 landmark
   bernama, 5 penanda deed berlabel, legenda, rute emas Bab 4.
3. 3-sail-to-karang.jpg — berlayar 24 km/h menuju mercusuar, rute
   emas di air+darat, lentera 2/8 deeds 1/5 mutiara 7/40.
4. 4-glide-last-light.jpg — glider 51 km/h menuju Sunyi Temple,
   lentera 7/8 deeds 4/5 mutiara 23/40 lore 7/12.

Isi terukur: 5 distrik, 5 district deeds, 10 landmark, quest chain
8 bab (2.448m rute), 3 kendaraan + jalan kaki, 40 mutiara, 12 lore
stone, 18 NPC bernama, rusa/domba/kucing/camar/kupu-kupu, siang-malam
6 menit, cuaca cerah/kabut/hujan, minimap + peta besar, fast-travel
rantai lentera. Simtest headless PASS 18/18 (termasuk district deed).
Godot 4.7 prosedural, tanpa aset eksternal. game/ 39MiB.

Baseline zona (gerbang f): middle of the pack TERBUKTI tidak tersedia
sebelum R1 (blind, judged 0, board hidden). Batas top-50 edisi
sejenis: flight 73,67%, escape-room 72,19%.

Pertanyaan wajib panel "biasa aja": apakah entri ini akan diingat
besok, dan kenapa? Plus cacat visual per screenshot (overflow HUD,
clipping, teks bertabrakan, kuadran kosong) dan urutan perbaikan
paling berdampak sebelum deadline 27 Des 07.00 WIB.
