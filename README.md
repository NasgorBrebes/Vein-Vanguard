# Vein Vanguard

**Game edukasi 2D Turn-Based RPG** bertema kesehatan, nutrisi, dan pertahanan medis yang dikembangkan oleh **Kelompok Rajadi Laut** menggunakan **Unity 6000.3.9f1**. Pemain mengendalikan unit **Nanobot** di dalam simulasi pembuluh darah fiktif untuk mengidentifikasi bukti sumber ancaman, meracik formula plasma, dan menetralisir enam patogen melalui pemahaman konsep—bukan sekadar tebakan.

<p align="center">
  <img src="docs/superpowers/verification/ui-ux-refactor/title-1600x900.png" alt="Vein Vanguard Title Screen" width="820" />
</p>

---

## Download APK (Android)

Unduh build playable Android langsung melalui **GitHub Releases**:

> **Download langsung:** [**Vein-Vanguard-v1.0.0.apk**](https://github.com/NasgorBrebes/Vein-Vanguard/releases/download/v1.0.0/Vein-Vanguard-v1.0.0.apk)
>
> **Halaman Release:** [github.com/NasgorBrebes/Vein-Vanguard/releases/tag/v1.0.0](https://github.com/NasgorBrebes/Vein-Vanguard/releases/tag/v1.0.0)

| Detail Paket | Keterangan |
| :--- | :--- |
| **Versi** | `v1.0.0` (`versionCode: 1`) |
| **Ukuran File** | ~174,4 MB (`182.863.806` bytes) |
| **Arsitektur** | `arm64-v8a` (IL2CPP) |
| **Minimum Android** | Android 7.1 Nougat (API Level 25+) |
| **Orientasi** | Landscape (`1600×900` referensi dengan safe area) |
| **SHA-256** | `FA87C776F8576E2473F244869D94041E4351932894FD3471C1AC917FF17EC408` |

### Cara Pasang di Android

1. Unduh file [**Vein-Vanguard-v1.0.0.apk**](https://github.com/NasgorBrebes/Vein-Vanguard/releases/download/v1.0.0/Vein-Vanguard-v1.0.0.apk) di perangkat Android Anda.
2. Buka file `.apk` dari *File Manager* atau notifikasi unduhan.
3. Jika diminta izin pemasangan dari luar Play Store, aktifkan **Izinkan dari sumber ini (*Install unknown apps*)** lalu lanjutkan instalasi.
4. Jalankan **Vein Vanguard** dalam posisi layar *landscape*.

---

## Gambaran Umum & Topik Pembelajaran

Vein Vanguard menggabungkan eksplorasi peta 2D dan pertarungan bergiliran (*turn-based*) lintas **tiga topik edukasi kesehatan**:

1. **Pangan** — Mengenali sumber lemak jenuh (*mentega*, *minyak kelapa*) dan gula bebas (*sirup*, *jus buah tanpa gula tambahan*), membaca label gizi serta ukuran saji, dan memilih perubahan pangan berbasis bukti (rujukan pedoman WHO).
2. **Tembakau** — Membedakan peran zat berbahaya dalam asap tembakau (**Nikotin**, **Karbon monoksida**, **Tar**, **Benzena**, **Formaldehida**, **Kadmium**).
3. **Alkohol** — Memahami **Etanol**, hasil penguraiannya (**Asetaldehida** dan **Asetat**), enzim yang berperan (**ADH** & **ALDH**), serta peran organ **Hati**.

> *Catatan desain: Nanobot, patogen, plasma, HP, MP, dan damage adalah representasi permainan untuk edukasi literasi kesehatan, bukan klaim terapi atau dosis klinis.*

---

## Alur Misi & Roster Encounter

Alur permainan disusun secara **linear** melintasi dua peta:

```text
START ─▶ PROTOKOL DARURAT (Opening 60 dtk) ─▶ Portal Cyan ─▶ MAP 01 (4 Encounter)
      ─▶ "Map ke dua" + Portal Violet ─▶ MAP 02 (Ethanol Mimic ─▶ Toxifang) ─▶ MISI SELESAI
```

| Peta | Musuh | HP | Damage | Topik & Rekaman A / B | Soal Restore |
| :--- | :--- | ---: | ---: | :--- | ---: |
| `MAP 01` | **Lipid Golem** | 100 | 14 | **Pangan** — Mentega olesan / Minyak kelapa goreng | 12 |
| `MAP 01` | **Gluco Slime** | 130 | 18 | **Pangan** — Sirup pemanis / Jus tanpa gula tambahan | 12 |
| `MAP 01` | **Smoke Imp** | 130 | 18 | **Tembakau** — Zat ketergantungan / Gas pengganggu O₂ | 6 |
| `MAP 01` | **Frystack Duo** | 130 | 18 | **Pangan** — Olesan mentega burger / Kentang minyak kelapa | 6 |
| `MAP 02` | **Ethanol Mimic** | 130 | 18 | **Alkohol** — Alkohol minuman / Hasil penguraian ADH | 6 |
| `MAP 02` | **Toxifang, the Vein Serpent** *(Boss)* | 160 | 18 | **Gabungan** — Gas asap tembakau / Hasil metabolisme etanol | 12 *(gabungan)* |

- **Status Awal Nanobot**: `100 HP` dan `60 MP`.
- **Bonus Menang Encounter**: `+25 HP` dan `+20 MP` (dibatasi nilai maksimum; progres HP & MP berlanjut sepanjang sesi).
- **Total Konten**: **18 kartu formula** (`6 kartu` tampil per encounter dalam grid `3 × 2`) dan **42 soal unik** dalam `TriviaDeck` acak.

---

## Siklus Pertarungan

Pada fase pemain, **menu radial** muncul di sekitar Nanobot dengan empat aksi utama:

| Aksi | Biaya & Syarat | Mekanisme |
| :--- | :--- | :--- |
| **Diagnose** | `0 MP` · `0 Giliran` | Memindai musuh satu kali untuk membuka **Rekaman A** dan **Rekaman B**. Bukti tersimpan selama encounter berlangsung. |
| **Synthesize** | `20 MP` · `1 Giliran` *(setelah scan)* | Membuka dock bawah (`<= 36%` tinggi layar) dengan **6 kartu** & **senjata plasma dual-socket (Port A & Port B)**. Dua port terisi memicu *auto-charge* `0,65 detik`, lalu menembakkan plasma untuk **`0` / `20` / `40` damage** beserta panel pembahasan **HASIL SYNTHESIS**. |
| **Restore** | `1 Giliran` *(saat MP < 60)* | Menjawab 1 soal trivia 3 opsi dari dek teracak tanpa pengulangan langsung. Jawaban benar memberi **`+40 MP`**, jawaban salah **`+10 MP`** (maks `60 MP`) agar pemain tidak pernah buntu. |
| **Homeostasis** | `10 MP` · `1 Giliran` *(setelah scan)* | Mengaktifkan perisai yang mem-**parry 2 serangan musuh** (`0 damage` masuk ke Nanobot). Serangan pertama **memantulkan damage dasar musuh** kembali ke lawan; serangan kedua diblokir bersih. |

---

## Cuplikan Gameplay

| Pertarungan & HUD | Panel Diagnose |
| :---: | :---: |
| <img src="docs/superpowers/verification/ui-ux-refactor/battle-1600x900.png" alt="Battle HUD" width="430" /> | <img src="docs/superpowers/verification/ui-ux-refactor/diagnosis-1600x900.png" alt="Diagnose Panel" width="430" /> |
| **Synthesize Dual-Socket Plasma** | **Restore (Trivia Recharge)** |
| <img src="docs/superpowers/verification/ui-ux-refactor/synthesis-ready-1600x900.png" alt="Synthesize Dock" width="430" /> | <img src="docs/superpowers/verification/ui-ux-refactor/restore-correct.png" alt="Restore Correct" width="430" /> |

---

## Menjalankan & Membangun Proyek (Unity)

### Prasyarat
- **Unity `6000.3.9f1`** (URP, uGUI, TextMeshPro, Unity Input System)
- *Android Build Support* (jika ingin membangun APK dari Editor)

### Langkah Menjalankan di Editor
1. Clone repositori ini:
   ```bash
   git clone https://github.com/NasgorBrebes/Vein-Vanguard.git
   ```
2. Buka proyek di **Unity `6000.3.9f1`**.
3. Buka scene utama `Assets/Scenes/VeinVanguard.unity`.
4. Atur **Game View** ke resolusi *landscape* (misalnya `1600×900` atau `1920×1080`), lalu tekan **Play**.

### Kontrol
- **Android / Layar Sentuh**: Joystick virtual di kiri bawah atau ketuk area jalur peta untuk bergerak; seret/ketuk kartu di dock *Synthesize*.
- **Desktop / Editor**: `WASD` atau tombol panah untuk bergerak, `Tab` / `Shift+Tab` berpindah fokus UI, `Space` / `Enter` mengaktifkan kontrol, dan `Escape` menutup panel atau membuka pengaturan.

---

## Struktur Proyek

```text
Assets/
├── Game/
│   ├── NutrientSystem.cs           # Model giliran (FSM), stats, Homeostasis, & 42 soal TriviaDeck
│   ├── CombatSamples.cs            # Rekaman A/B, SampleTraits, & profil sumber pangan/data
│   ├── UniversalFormula.cs         # 18 kartu palet, aturan skor 0/20/40 damage, & pembahasan
│   ├── DiagnosticWorkbench.cs      # Panel Diagnose & dock Synthesize dual-socket (drag/tap/charge)
│   ├── BattleManager.cs            # Pengendali fase battle, VFX, audio, & siklus menang/kalah
│   ├── WorldFlow.cs                # Eksplorasi MAP 01 & MAP 02, patroli 6 musuh, Settings, & Credits
│   ├── UiPresentation.cs           # Tata letak responsif, menu radial, kamera battle, & shader arena
│   ├── OpeningCinematic*.cs        # Opening PROTOKOL DARURAT (60 dtk) + tombol SKIP
│   ├── PortalSpawnCinematic.cs     # Portal masuk cyan (MAP 01) & violet (MAP 02)
│   ├── EncounterTransition.cs      # Transisi mozaik menuju/keluar arena battle
│   ├── MissionEnding*.cs           # Pemutaran video ending & ringkasan akhir sesi
│   └── Editor/                     # PrototypeBuilder, acceptance checks, & verifikasi aturan
├── AsetBaru/                       # Artwork Map 02 (map_3), arena Stage 2, & sprite musuh lanjutan
├── Resources/                      # Peta, animasi Nanobot, dan aset runtime
├── Scenes/VeinVanguard.unity       # Scene aktif proyek
└── Unity_HUD/, Unity_MC/, ...      # Sprite sheet karakter, ikon HUD, & aset visual lainnya
```

---

## Pengujian & Verifikasi

Proyek ini memiliki suite verifikasi otomatis di Unity Editor (`Tools > Vein Vanguard > UI Refactor > Run Acceptance and Capture`):

- **42 PASS · 0 FAIL · 0 Console Errors** pada verifikasi Editor terbaru (lihat laporan lengkap di [`docs/superpowers/verification/2026-11-05-ui-ux-refactor.md`](docs/superpowers/verification/2026-11-05-ui-ux-refactor.md)).
- Tata letak antarmuka diuji pada **4 resolusi landscape**: `1280×720`, `1600×900`, `1920×1080`, dan `2000×900` (20:9), disertai validasi **216 pasangan kartu** lintas 6 encounter.
- Pengujian otomatis berjalan pada Windows Unity Editor; kalibrasi sentuh perangkat Android fisik dan penyimpanan progres antar-sesi masuk dalam tahap pengembangan lanjutan.

---

## Dokumentasi Terkait

- [Game Design Document — Revisi 9 November 2026](GDD_Vein_Vanguard_Revisi.md)
- [Ringkasan Prototipe Playable](README_Prototype.md)
- [Spesifikasi Mekanik Diagnose & Synthesize](Assets/Game/README-Diagnose-Synthesize.md)
- [Dokumentasi Menu, Eksplorasi & Presentasi](Assets/Game/README-Menu-Exploration.md)
- [Catatan Animasi Karakter](Assets/Game/README-Animations.md)
- [Laporan Verifikasi UI/UX Refactor](docs/superpowers/verification/2026-11-05-ui-ux-refactor.md)

---

## Tim Pengembang — Kelompok Rajadi Laut

| Nama | Peran |
| :--- | :--- |
| **Mohammad Ferry Irwansyah** ([LinkedIn](https://www.linkedin.com/in/mohammadferryirwansyah)) | Sound Designer & Project Lead |
| **Christian Gideon Valent** | Programmer |
| **Hilmi Aminuddien** | Game Designer |
| **Syachrul Ramadhan** | 2D Artist |
