# SPEC — Modul `web-app-offline`

- **Module ID:** `web-app-offline`
- **Referensi PRD:** [`PRD.md`](PRD.md) (`v1.4`)
- **Bergantung Pada:** `adaptive-flow`, `profile-synthesis`
- **Dikonsumsi Oleh:** Pengguna Akhir (Browser Lokal 100% Offline)
- **Status:** Revisi `v1.4` (*Implementation-Ready*) — Terkunci Standar Industri, Literatur, & UI Editorial Terbuka Penuh

---

## 1. Objective

Membangun antarmuka aplikasi web mandiri berbasis **Vite + React + TypeScript** yang **100% offline, interaktif, ringan/anti-lag (< 16 ms per transisi)**, nyaman dibaca untuk sesi 15–25 menit, serta menyimpan seluruh progres dan *Living Profile* secara lokal ber-`schemaVersion` di browser pengguna.

---

## 2. Tech Stack

- **Build & Runtime:** Vite 6 + React 19 + TypeScript (`strict: true`).
- **Styling & Visualisasi:** CSS modern lokal (`CSS Custom Properties` untuk tema terang/gelap + kontras WCAG AA) dan komponen grafik **SVG/CSS murni** (0 library chart berat, 0 Google Fonts / CDN eksternal).
- **Penyimpanan Lokal:** `localStorage` (dengan lapisan abstraksi bersih di `src/storage/local-store.ts` agar siap migrasi ke `IndexedDB` di Fase 2).
- **Testing & Lint:** Vitest + `@testing-library/react` (`>= 16.1`, kompatibel React 19) + `@testing-library/jest-dom` + `jsdom` + ESLint + TypeScript `tsc --noEmit` (`npm run lint` menjalankan `tsc --noEmit && eslint .`).

---

## 3. Commands

```powershell
# Menjalankan aplikasi lokal (mode pengembangan)
npm run dev

# Build produksi statis (output ke dist/, siap dijalankan 100% offline)
npm run build

# Menjalankan preview hasil build produksi secara lokal
npm run preview

# Menjalankan seluruh unit test & component test
npm test

# Pengecekan tipe TypeScript & linter
npm run lint
```

---

## 4. Project Structure

```text
e:\Project\MBTI\
├── index.html                        # Entry HTML lokal (0 script/font eksternal)
├── package.json                      # Dependensi minimal + scripts dev/build/preview/test/lint
├── tsconfig.json
├── vite.config.ts                    # Konfigurasi build statis offline & Vitest
├── src/
│   ├── main.tsx
│   ├── App.tsx                       # Router fase ringan berbasis SessionPhase (tanpa router berat)
│   ├── styles/
│   │   ├── tokens.css                # Variabel warna terang/gelap (WCAG AA), tipografi sistem, spacing
│   │   └── base.css                  # Layout responsif desktop/mobile, fokus keyboard, animasi minimal
│   ├── storage/
│   │   ├── types.ts                  # PersistedAppState { schemaVersion: 1, session, calibrations, uiPrefs }
│   │   └── local-store.ts            # loadState() (dengan validasi & fallback aman), saveState(), clearAll()
│   ├── components/
│   │   ├── common/                   # ThemeToggle, DisclaimerBanner, ProgressBar, ConfirmModal
│   │   ├── onboarding/               # ModeSelector (3 mode), ResumeCard, ContextCalibrationStep (usia≥14, mood, role-masking)
│   │   ├── assessment/               # QuestionCard, EvenScale6, BipolarScale6, ForcedChoice2,
│   │   │                             # IpipScale5, DependsOnContextButton, PartBreakScreen, BestFitStep
│   │   └── results/                  # ResultsShell (4 tab progressive disclosure + OnThisPageNav sticky),
│   │                                 # ExecutiveSummaryCard (hero & reflectiveQuote), SpectrumBarSvg (θ ± SE),
│   │                                 # FacetsGrid, BehavioralTraitsGrid (12 indeks perilaku terbuka),
│   │                                 # CognitiveFunctionsChartSvg, StressGripPanel, BigFivePanel,
│   │                                 # PracticalCareerPanel (3 pilar: Karier, Pertumbuhan+Energi, Hubungan+Risiko),
│   │                                 # EvidenceTraceDrawer, CalibrationFeedbackBar
│   ├── domain/                       # Modul domain murni (question-bank, scoring-engine, adaptive-flow, profile-synthesis)
│   └── data/
│       ├── questions/                # Bank soal JSON (mbti-core-48, adaptive-pool, quick-subset, best-fit, ipip-120)
│       ├── narratives/               # Fragmen narasi modular JSON
│       └── taxonomy/                 # Salinan runtime 5 JSON taksonomi (diuji kesamaannya dgn docs/knowledge-base/taxonomy/)
└── tests/
    └── web-app-offline/
        ├── local-store.test.ts       # Uji schemaVersion, auto-save, fallback data korup, & clearAll
        ├── assessment-ui.test.tsx    # Uji skala genap 6-poin vs IPIP 5-poin, keyboard shortcuts, Back
        └── results-ui.test.tsx       # Uji progressive disclosure 4 lapisan, Evidence Trace, & Kurang Pas
```

---

## 5. Kontrak Penyimpanan Lokal & Gaya Komponen

```typescript
import type { SessionState } from '../domain/adaptive-flow/types';
import type { EvidenceTargetKey } from '../domain/scoring-engine/types';
import type { SectionCalibration } from '../domain/profile-synthesis/types';

export const CURRENT_SCHEMA_VERSION = 1 as const;
export const STORAGE_KEY = 'mbti_hybrid_offline_state_v1';

export interface UiPreferences {
  theme: 'light' | 'dark' | 'system';
  reducedMotion: boolean;
  autoAdvance: boolean;             // Default: true (~200 ms visual confirm sebelum lanjut; off di BestFitStep)
}

export interface PersistedAppState {
  schemaVersion: typeof CURRENT_SCHEMA_VERSION;
  session: SessionState | null;
  calibrations: Partial<Record<EvidenceTargetKey, SectionCalibration>>;
  uiPrefs: UiPreferences;
}

export interface LoadStateResult {
  state: PersistedAppState;
  recoveredFromCorruption: boolean;
}
```

### Aturan UI & Interaksi Wajib
1. **Layar Tes Fokus 1 Soal:**
   - Skala utama MBTI/Jungian hanya menampilkan **6 opsi genap** (`1–6`) atau **2 opsi *forced-choice*** (`A–B`) — **tanpa tombol tengah**.
   - Tombol **`"Tergantung situasi"`** ditampilkan sebagai kontrol sekunder terpisah di bawah garis skala utama.
   - Skala Big Five (Bagian 2 Mode Mendalam) menampilkan **5 opsi ganjil baku (`1–5`)** sesuai IPIP-NEO-120 dengan label titik tengah `3` yang diperbaiki menjadi **`"Netral"`** (menggantikan `"Antara Akurat Ataupun Tidak Akurat"`).
   - Pada layar `ContextCalibrationStep`, pengguna wajib mencentang konfirmasi **usia ≥ 14 tahun**, memilih mood stres, serta menandai konteks ***Role-Masking*** (*Alami vs Banyak Tuntutan Peran Kerja/Sosial*), disertai *disclaimer* kondisi krisis/depresi akut sebelum soal #1.
   - **Navigasi & *Survey UX*:** Mendukung pintasan keyboard (`1–6` / `1–5` / `A–B`, `Enter` lanjut manual, `Backspace` koreksi ke soal sebelumnya) dengan fokus visual jelas; **pintasan wajib dinonaktifkan saat fokus berada di `<input>` / `<textarea>`** (mis. saat mengetik catatan koreksi *Living Profile*). Toggle **"Lanjut Otomatis (~200 ms)"** aktif bawaan pada soal pilihan skala (menghindari salah klik instan sekaligus mengurangi kelelahan), tetapi **wajib nonaktif di `BestFitStep`** agar pengguna membaca dua paragraf kontras secara sadar (*System 2*).
2. ***Progressive Disclosure* & Kenyamanan Baca Editorial pada Halaman Hasil (4 Tab Ringkas, 100% Terbuka Tanpa Paywall):**
   - **Tata Letak Nyaman & Navigasi *Sticky* (`OnThisPageNav`):** Konten hasil menggunakan tipografi baca yang lega (`16–17 px`, *line-height* `~1.65–1.75`, lebar kolom isi maksimal `~72ch` agar tidak melelahkan mata), palet terang/gelap lembut (WCAG AA), dan pada layar desktop (`>= 1024 px`) menampilkan **sidebar *sticky* `"Di Halaman Ini"`** di sebelah kanan untuk melompat cepat antar-seksi (berubah menjadi bilah jangkar horizontal ringkas pada mobile `< 1024 px`). Seluruh wawasan terbuka 100% tanpa blur/gembok berbayar.
   - Ketiga mode (termasuk **Mode Ringkas 36 soal**) tetap menampilkan **4 tab ringkas**; khusus Mode Ringkas diberi banner batas presisi di Tab 2 & Tab 3 (karena faset ber-0 jawaban kontras ditandai *"Belum cukup data"* dan tanpa fase adaptif/*Best-Fit*).
   - **Tab 1 — Ringkasan (`ExecutiveSummaryCard`):** Hero kartu bertipografi editorial menampilkan tipe *Best-Fit* (`activeType`), julukan/headline komposisional, kutipan reflektif opsional (`reflectiveQuote`), tipe mentah (`reportedType` bila beda), *Runner-Up* + probabilitas posterior, *Confidence Score*, ringkasan 5 spektrum/identitas (*Neuroticism* IPIP pada Mode Mendalam atau status kesiapan mental pada mode Standar/Ringkas), pita $\theta \pm \text{SE}$ (SVG), dan peringatan *Validity Guard* / mood stres.
   - **Tab 2 — Spektrum, Faset, & Sifat Tambahan:** 4 dikotomi + **20 sub-faset** (faset kontras diberi penanda visual) + **Panel `BehavioralTraitsGrid` (12 indeks sifat perilaku terbuka penuh**: *Perfeksionisme, Ambisi, Ketahanan Stres, Empati/Altruisme, Rasa Kendali, Kecerdasan Emosional*, dll. dengan lencana sumber jujur IPIP vs estimasi faset MBTI tanpa kurva populasi fiktif) + kartu terpisah **Lensa 4 Temperamen (Keirsey)** + sub-bagian **Big Five (5×30 faset)** khusus Mode Mendalam.
   - **Tab 3 — 8 Fungsi & Stres:** Grafik SVG 8 fungsi kognitif (skor langsung vs urutan *stack* aktif) dengan **badge status epistemik teoritis-reflektif** + catatan sikap *tertiary* yang masih terbuka, serta panel **"Saat Normal vs Stres 2-Tahap (*Dominan Overdone* & *In the Grip*)"** lengkap dengan 3 tanda universal Quenk, peringatan *burnout*, *Do's & Don'ts*, dan jalur pemulihan.
   - **Tab 4 — Profil Praktis 3 Pilar (Karier, Pertumbuhan, & Hubungan):** Menggunakan kartu berdampingan **Kekuatan vs Kelemahan (+ blok "Cara Mengatasinya" di bawah tiap kelemahan)** untuk tiga pilar rapi:
     1. *Pilar 1 — Karier & Gaya Kerja:* kekuatan vs kelemahan kerja (+ mitigasi), **Gaya Kerja Ideal**, **Pendorong Energi vs Pemicu Stres Kerja**, dan **8–10 Ide/Klaster Karier** lengkap dengan lingkungan pendorong/penguras serta catatan non-membatasi.
     2. *Pilar 2 — Pertumbuhan Pribadi & Energi:* kekuatan vs kelemahan pengembangan diri (+ mitigasi), **Apa yang Memberi vs Menguras Energi**, **4-Langkah Keputusan *Zig-Zag* (`S → N → T → F`)**, dan strategi ***With/Against the Spin***.
     3. *Pilar 3 — Hubungan & Komunikasi:* kekuatan vs kelemahan relasi (+ mitigasi), **Kekuatan Super dalam Hubungan**, serta **Risiko Kebiasaan Hubungan & Mitigasinya** + panduan komunikasi antar-tipe.
   - Setiap blok utama menyertakan tombol **`Lihat dasar jawaban` (*Evidence Trace*)** yang bisa dibuka/tutup serta bar validasi **`Ini aku banget` / `Sebagian` / `Kurang pas`** + catatan koreksi pribadi.
3. **Pengaturan Privasi & Reset:** Tombol **"Hapus Semua Data Lokal"** (dengan modal konfirmasi) mengosongkan `session` & seluruh `calibrations` dari `STORAGE_KEY` sepenuhnya (mempertahankan `uiPrefs`) dan kembali ke layar awal.

---

## 6. Testing & Verification Strategy

1. **Component & Storage Tests (`Vitest` + `@testing-library/react`):**
   - `local-store.test.ts`: muat data valid, *fallback* aman saat JSON rusak atau `schemaVersion` tidak cocok (`recoveredFromCorruption: true`, tanpa *crash*), serta reset total `clearAll()` membersihkan `session` & `calibrations`.
   - `assessment-ui.test.tsx`: verifikasi skala MBTI memiliki tepat 6 opsi genap + tombol *"Tergantung situasi"* terpisah, IPIP memiliki 5 opsi, toggle `autoAdvance` vs `Enter`, `Backspace` dibatasi di soal #1 IPIP (tidak menembus `PART_BREAK`), dan jeda `PART_BREAK` menyimpan progres Bagian 1.
   - `results-ui.test.tsx`: verifikasi 4 tab *progressive disclosure*, tampilan **12 indeks sifat tambahan terbuka penuh** + **3 pilar kehidupan** (*Karier, Pertumbuhan, Hubungan*) lengkap dengan navigasi `OnThisPageNav`, buka panel *Evidence Trace*, klik *"Kurang pas"* memunculkan hipotesis penyebab & pembanding *Runner-Up*, shortcut keyboard nonaktif saat fokus berada di `<textarea>`, dan status kalibrasi bertahan lintas *reload*.
2. **Verifikasi Offline & Performa (Manual/DevTools saat Build):**
   - `npm run build` (build standar `dist/`, disiapkan untuk `npm run preview` atau server statis lokal; bila dibutuhkan pembukaan langsung klik ganda `file://`, modul ini siap ditambah plugin opsional `vite-plugin-singlefile` atas persetujuan pengguna) sukses dengan 0 error & 0 warning impor eksternal.
   - Saat dibuka via `npm run preview` dengan DevTools **Network: Offline**, seluruh alur (onboarding → tes → hasil → validasi → reload) berjalan **0 *failed network requests***.
   - Pengecekan kontras tema terang/gelap memenuhi WCAG AA dan tata letak responsif pada lebar 375 px (mobile) hingga 1440 px (desktop).

---

## 7. Boundaries

- **Always Do:** Gunakan *system font stack* lokal (0 Google Fonts/CDN); validasi data hasil `localStorage.getItem` di batas `local-store.ts`; tampilkan *disclaimer* non-klinis di layar pembuka & footer hasil.
- **Ask First:** Menambah library UI/charting/CSS pihak ketiga (`npm install`); mengubah `STORAGE_KEY` atau `CURRENT_SCHEMA_VERSION`.
- **Never Do:** Mengirim telemetry/analitik/data jawaban ke server luar; menaruh logika kalkulasi psikometri di dalam komponen React (semua hitung wajib memanggil `scoring-engine` / `adaptive-flow` / `profile-synthesis`).

---

## 8. Success Criteria

- [ ] `npm run build`, `npm test`, dan `npm run lint` seluruhnya lulus dengan exit code `0`.
- [ ] Uji *Network: Offline* pada hasil build menunjukkan **0 permintaan jaringan eksternal** dan seluruh fitur MVP berfungsi utuh.
- [ ] Transisi antar pertanyaan terasa instan (< 16 ms) dan render halaman hasil penuh selesai < 50 ms tanpa *freeze*.
- [ ] Data lokal yang sengaja dirusak di `localStorage` ditangani dengan pesan pemulihan aman (bukan layar kosong/error tak tertangani).

---

## 9. Open Questions

- Tidak ada; jika nantinya pengguna ingin membuka file hasil build langsung lewat klik ganda `dist/index.html` tanpa `npm run preview`, dapat ditambahkan opsi *single-file build* atau *PWA cache* lokal pada tahap implementasi modul ini atas persetujuan pengguna.
