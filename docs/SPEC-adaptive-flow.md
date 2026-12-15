# SPEC — Modul `adaptive-flow`

- **Module ID:** `adaptive-flow`
- **Referensi PRD:** [`PRD.md`](PRD.md) (`v1.3`)
- **Bergantung Pada:** `question-bank`, `scoring-engine`
- **Dikonsumsi Oleh:** `web-app-offline`
- **Status:** Revisi `v1.3` (*Implementation-Ready*) — Terkunci Standar Industri & Literatur

---

## 1. Objective

Mengatur keseluruhan *state machine* sesi tes secara **deterministik, murni, dan bebas *infinite loop***, mencakup:
- Pemilihan 3 mode tes (`QUICK`, `ADAPTIVE_STANDARD`, `DEEP_HYBRID` 2 bagian dengan jeda & lanjut).
- Kalibrasi konteks/mood awal.
- Mesin seleksi pertanyaan adaptif **CAT-lite** (*Fisher Information* / reduksi $\text{SE}(\hat{\theta})$ + penargetan faset ambiguitas/kontradiktif + *hard cap*).
- Penanganan seluruh *edge cases* kritis: tombol *"Tergantung Situasi"*, tombol **Kembali (*Back*)** di tengah fase adaptif, dan pemicu serta resolusi **Verifikasi *Best-Fit***.

---

## 2. Tech Stack

- **Bahasa:** TypeScript (`strict: true`), arsitektur **pure reducer** (`flowReducer(state, action, bank): SessionState`) agar seluruh transisi sesi dapat disimulasikan dan diuji tanpa merender DOM/React.
- **Test Runner:** Vitest.

---

## 3. Commands

```powershell
# Jalankan seluruh pengujian state machine, CAT-lite, edge cases, & hard cap
npx vitest run tests/adaptive-flow/
```

---

## 4. Project Structure

```text
src/domain/adaptive-flow/
├── types.ts                  # SessionState, SessionPhase, FlowAction, ModeConfig
├── cat-selector.ts           # Algoritma CAT-lite: cek lock dimensi & pilih soal berikutnya
├── best-fit-trigger.ts       # Seleksi 2–6 kartu verifikasi Best-Fit untuk dimensi borderline
├── reducer.ts                # Pure state machine reducer + logika Back/revisi & 2-bagian Deep Hybrid
└── index.ts                  # Public API: createInitialSession(), flowReducer(), getCurrentPrompt()
tests/adaptive-flow/
├── mode-transitions.test.ts  # Uji alur penuh 3 mode (Quick, Adaptive Standard, Deep Hybrid 2-bagian)
├── cat-selector.test.ts      # Uji lock dimensi jelas (stop di 48) vs ekspansi borderline (+6..+10)
├── edge-cases.test.ts        # Uji >25% Tergantung Situasi, hard cap, tombol Back di fase adaptif
└── best-fit-flow.test.ts     # Uji pemicu Best-Fit & resolusi konflik tanpa menghapus skor mentah
```

---

## 5. State Machine, Aturan CAT-lite, & Kontrak Kode

### 5.1 Alur Fase (`SessionPhase`)
```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> CONTEXT_CALIBRATION : OPEN_CALIBRATION
    CONTEXT_CALIBRATION --> CONTEXT_CALIBRATION : START_SESSION dengan age14Confirmed = false (ditahan)
    CONTEXT_CALIBRATION --> CORE_PHASE : START_SESSION (age14Confirmed = true)

    CORE_PHASE --> CORE_PHASE : SUBMIT_ANSWER / GO_BACK (batas #1)
    CORE_PHASE --> COMPLETED : QUICK selesai (36 soal)
    CORE_PHASE --> ADAPTIVE_PHASE : ADAPTIVE_STANDARD / DEEP_HYBRID (48 inti selesai)

    ADAPTIVE_PHASE --> ADAPTIVE_PHASE : SUBMIT_ANSWER / GO_BACK (pangkas antrean sisa, maks 10 per dikotomi / cap 84)
    ADAPTIVE_PHASE --> BEST_FIT_VERIFICATION : Semua dikotomi terkunci atau cap 84 & ada kandidat Best-Fit
    ADAPTIVE_PHASE --> COMPLETED : ADAPTIVE_STANDARD (0 kartu Best-Fit)
    ADAPTIVE_PHASE --> PART_BREAK : DEEP_HYBRID (0 kartu Best-Fit)

    BEST_FIT_VERIFICATION --> BEST_FIT_VERIFICATION : SUBMIT_BEST_FIT (kartu/dikotomi masih tersisa)
    BEST_FIT_VERIFICATION --> COMPLETED : ADAPTIVE_STANDARD (semua kartu Best-Fit selesai / SKIP_BEST_FIT)
    BEST_FIT_VERIFICATION --> PART_BREAK : DEEP_HYBRID selesai Bagian 1

    PART_BREAK --> BIG_FIVE_PHASE : CONTINUE_TO_BIG_FIVE
    BIG_FIVE_PHASE --> BIG_FIVE_PHASE : SUBMIT_ANSWER / GO_BACK (berhenti di soal #1 IPIP)
    BIG_FIVE_PHASE --> COMPLETED : 120 soal IPIP-NEO-120 ID selesai

    COMPLETED --> COMPLETED : OVERRIDE_ACTIVE_TYPE (pilih ulang / Runner-Up)
    COMPLETED --> IDLE : RESET_SESSION
```

### 5.2 Aturan Kunci Dimensi & Seleksi CAT-lite
1. **Kriteria Dimensi Terkunci (*Locked*) setelah 48 Soal Inti:**
   Suatu dikotomi langsung **dikunci** (0 soal adaptif) jika SEMUA syarat terpenuhi:
   - `clarity === 'CLEAR' || clarity === 'VERY_CLEAR'`
   - `se <= 0.35`
   - Tidak ada faset pada dikotomi tersebut dengan `contrastStrength === 'STRONG'` (`isContrastingWithDichotomy` $\ge 20$ poin dari netral) **dan** `dependsOnContextCount <= 1`.
2. **Ekspansi Adaptif per Dimensi Belum Terkunci:**
   - Setiap dimensi terbuka diberi anggaran hingga **maksimal 10 soal adaptif per dikotomi** (batas berhenti dini setelah 6 soal adaptif bila `se <= 0.32` & `clarity !== 'SLIGHT'`), dengan total seluruh dimensi dibatasi ***hard cap* = 36 soal adaptif**, sehingga total Bagian 1 maksimal **84 soal** (juga mencegah *underflow* EAP).
3. **Skor Prioritas Item Berikutnya (`cat-selector.ts`):**
   Di antara kandidat item adaptif yang belum dijawab pada dimensi ber-$\text{SE}(\hat{\theta})$ tertinggi:
   $$\text{Score}(i) = I_i(\hat{\theta}) \times \big(1 + 0.35 \cdot \mathbb{I}[\text{faset kontras/ambigu}]\big) \times \big(1 - 0.15 \cdot \text{jumlah\_terpakai}(\text{faset}_i)\big)$$
   Rumus ini memaksimalkan *Fisher Information* tepat di posisi $\hat{\theta}$ user, sekaligus mengarahkan soal skenario ke faset yang baru diklik *"Tergantung Situasi"* atau saling bertentangan, dan menjaga keseimbangan eksposur antar-faset. Bila dua dimensi terbuka memiliki $\text{SE}(\hat{\theta})$ hampir setara ($\Delta\text{SE} < 0.03$), dahulukan **`SN`** lalu **`TF`** (karena literatur *OEJTS* & *MBTI Manual* menunjukkan sensitivitas *cross-loading* & *Slight rate* tertinggi pada keduanya).

### 5.3 Penanganan *Edge Cases* Wajib
- **Gerbang Usia (`age14Confirmed`):** Aksi `START_SESSION` hanya memulai `CORE_PHASE` bila `age14Confirmed === true`; jika `false`, fase tetap di `CONTEXT_CALIBRATION` (mencegah pengisian di bawah batas keterbacaan/usia minimum). Seluruh panggilan ke `scoreAssessment()` wajib meneruskan `moodContext`, `roleMasking`, dan `bestFitOverrides` dari `SessionState`.
- **Tombol *"Tergantung Situasi"*:** Dicatat sebagai `AnswerRecord { kind: 'DEPENDS_ON_CONTEXT' }`, menandai `facetId` item sebagai `ambiguousFacets`, lalu tetap memajukan cursor (menghormati *hard cap* agar tidak pernah berputar tak terbatas).
- **Navigasi *Kembali (`GO_BACK`)*:**
  - Di `CORE_PHASE`: mundur aman hingga `cursor = 0`.
  - Di `ADAPTIVE_PHASE`: `cursor` mundur ke soal sebelumnya (`presentedItemIds[cursor - 1]`). Saat jawaban direvisi, `reducer` memanggil ulang `scoreAssessment()`, **mempertahankan seluruh jawaban adaptif yang sudah terisi**, dan **membangun ulang `adaptiveQueueItemIds`** dari dimensi terbuka dengan kuota tersisa (`<= 10`/dikotomi & total `<= 84`).
  - Di `BIG_FIVE_PHASE`: `cursor` mundur paling jauh hingga soal pertama `BIG_FIVE_PHASE` (`core/adaptive length`), **tidak pernah mundur menembus `PART_BREAK`** ke Bagian 1.
- **Verifikasi *Best-Fit* (`best-fit-trigger.ts` & multi-dikotomi):**
  - Dipicu bila ada dikotomi `SLIGHT` **atau** gap posterior `#1` vs `#2` $< 0.15$. Dikotomi kandidat diurutkan dari `|rightProbability - 0.5|` terkecil.
  - Pemilihan kartu (maks `6` kartu): jika kandidat `1–2` dikotomi (termasuk kasus 0 `SLIGHT` tetapi gap $< 0.15$, pilih `2` dikotomi terketat), muat `2` kartu per dikotomi (`2–4` kartu); jika kandidat `3–4` dikotomi, muat `1` kartu utama per dikotomi lalu tambah kartu ke-2 untuk `1–2` dikotomi terketat hingga batas `6` kartu.
  - `SUBMIT_BEST_FIT` melakukan **upsert** ke `bestFitOverrides` (1 entri aktif per dikotomi) dan hanya melanjutkan ke fase berikutnya setelah seluruh dikotomi unik pada `bestFitCardIds` dikonfirmasi (atau saat `SKIP_BEST_FIT`). Di fase `COMPLETED`, pengguna tetap dapat memakai `OVERRIDE_ACTIVE_TYPE` untuk membandingkan/mengaktifkan tipe *Runner-Up* tanpa mengubah `reportedType`.

### 5.4 Kontrak Tipe Publik (`src/domain/adaptive-flow/types.ts`)

```typescript
import type {
  AnswerRecord,
  AssessmentResult,
  BestFitOverride,
  MoodContext,
  RoleMaskingContext,
} from '../scoring-engine/types';
import type { DichotomyCode } from '../question-bank/types';

export type TestMode = 'QUICK' | 'ADAPTIVE_STANDARD' | 'DEEP_HYBRID';

export type SessionPhase =
  | 'IDLE'
  | 'CONTEXT_CALIBRATION'
  | 'CORE_PHASE'
  | 'ADAPTIVE_PHASE'
  | 'BEST_FIT_VERIFICATION'
  | 'PART_BREAK'
  | 'BIG_FIVE_PHASE'
  | 'COMPLETED';

export interface SessionState {
  sessionId: string;
  mode: TestMode;
  phase: SessionPhase;
  age14Confirmed: boolean;
  moodContext: MoodContext;
  roleMasking: RoleMaskingContext;
  /** Urutan ID item yang telah/sedang ditampilkan untuk navigasi Back/Next yang konsisten. */
  presentedItemIds: readonly string[];
  /** Antrean ID item adaptif tersisa yang terus diperbarui dinamis pasca-SUBMIT / GO_BACK. */
  adaptiveQueueItemIds: readonly string[];
  cursor: number;
  answersByItemId: Readonly<Record<string, AnswerRecord>>;
  lockedDichotomies: readonly DichotomyCode[];
  ambiguousFacetIds: readonly string[];
  bestFitCardIds: readonly string[];
  bestFitOverrides: readonly BestFitOverride[];
  latestResult: AssessmentResult | null;
  startedAt: number;
  updatedAt: number;
}

export type FlowAction =
  | { type: 'OPEN_CALIBRATION'; now: number }
  | {
      type: 'START_SESSION';
      mode: TestMode;
      age14Confirmed: boolean;
      moodContext: MoodContext;
      roleMasking: RoleMaskingContext;
      now: number;
    }
  | { type: 'SUBMIT_ANSWER'; answer: AnswerRecord; now: number }
  | { type: 'GO_BACK'; now: number }
  | { type: 'SUBMIT_BEST_FIT'; override: BestFitOverride; now: number }
  | { type: 'SKIP_BEST_FIT'; now: number }
  | { type: 'CONTINUE_TO_BIG_FIVE'; now: number }
  | { type: 'OVERRIDE_ACTIVE_TYPE'; overrides: readonly BestFitOverride[]; now: number }
  | { type: 'RESET_SESSION' };
```

---

## 6. Testing Strategy

1. **Uji 3 Mode Penuh:** Simulasi otomatis dari `IDLE` hingga `COMPLETED` pada `QUICK` (tepat 36 soal), `ADAPTIVE_STANDARD` (48–84 soal + 0–6 verifikasi), dan `DEEP_HYBRID` (Bagian 1 → `PART_BREAK` → Bagian 2 tepat 120 soal IPIP).
2. **Uji Lock vs Ekspansi CAT-lite:** Profil ekstrem jelas berhenti tepat di **48 soal** (0 soal adaptif); profil 2 dimensi *borderline* memicu 12–20 soal adaptif hanya pada 2 dimensi tersebut; profil 4 dimensi 50/50 berhenti tepat di *hard cap* **84 soal**.
3. **Uji *Edge Cases*:**
   - Menjawab 100% *"Tergantung Situasi"* tetap terminasi bersih di *hard cap* dan menghasilkan peringatan `ValidityGuard` (> 25%).
   - Mengklik `GO_BACK` dari soal adaptif #56 ke soal inti #12 lalu mengubah jawaban tidak menghapus jawaban #49–#55 yang sudah terisi dan memperbarui antrean adaptif berikutnya secara konsisten.
   - `SUBMIT_BEST_FIT` mengubah `activeType` tanpa menghilangkan `reportedType`.

---

## 7. Boundaries

- **Always Do:** Terima timestamp `now` lewat parameter action (bukan `Date.now()` di dalam reducer) agar seluruh transisi 100% deterministik dan mudah dites; pastikan *hard cap* ditegakkan di satu tempat terpusat.
- **Ask First:** Mengubah jumlah soal inti (48) atau batas *hard cap* adaptif (+36).
- **Never Do:** Mengakses `localStorage`, DOM, atau menghasilkan angka acak tak ber-seed di dalam `adaptive-flow`.

---

## 8. Success Criteria

- [ ] Seluruh 4 suite uji di `tests/adaptive-flow/` lulus 100%.
- [ ] Tidak ada jalur simulasi (termasuk jawaban acak/ekstrem/semua *"Tergantung Situasi"*) yang dapat melampaui *hard cap* atau terjebak *infinite loop*.
- [ ] Jeda & lanjut pada `PART_BREAK` (Mode Mendalam) mempertahankan 100% data Bagian 1 saat diserialisasi dan dipulihkan kembali.

---

## 9. Open Questions

- Tidak ada; pengacakan urutan tampil item pada fase inti (bila diinginkan agar dimensi tidak berkelompok berurutan) cukup memakai urutan ter-interleave deterministik (`EI, SN, TF, JP, ...`) sehingga tidak membutuhkan RNG.
