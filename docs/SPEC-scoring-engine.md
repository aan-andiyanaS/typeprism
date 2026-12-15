# SPEC — Modul `scoring-engine`

- **Module ID:** `scoring-engine`
- **Referensi PRD:** [`PRD.md`](PRD.md) (`v1.3`)
- **Bergantung Pada:** `question-bank` *(serta konstanta struktur 16 stack & jembatan OCEAN hasil ekstrak `knowledge-base`)*
- **Dikonsumsi Oleh:** `adaptive-flow`, `profile-synthesis`
- **Status:** Revisi `v1.3` (*Implementation-Ready*) — Terkunci Standar Industri & Literatur

---

## 1. Objective

Membangun mesin kalkulasi psikometri **100% deterministik, murni (*pure functions*), dan berjalan offline di browser (< 25 ms)** untuk mengubah seluruh rangkaian jawaban pengguna menjadi profil multidimensi yang jujur secara statistik:
- Estimasi skor laten kontinu $\hat{\theta}$ dan ketidakpastian $\text{SE}(\hat{\theta})$ melalui **Bayesian EAP (*IRT-ready*)**.
- Distribusi probabilitas posterior **16 tipe** (*Primary*, *Runner-Up*, dan seluruh kandidat).
- Skor **20 sub-faset** beserta deteksi pola kontras antar-faset.
- Pemetaan **hybrid 8 fungsi kognitif** (*direct measurement* + perbandingan *theoretical stack*) & indikator stres (*In the Grip*).
- Skoring lengkap **IPIP-NEO-120** (5 domain × 30 faset) pada Mode Mendalam + jembatan keselarasan MBTI ↔ Big Five.
- ***Validity Guard***, ***Confidence Score***, dan ***Evidence Trace*** (jejak bukti jawaban nyata).

---

## 2. Tech Stack

- **Bahasa:** TypeScript (`strict: true`), **0 dependensi runtime eksternal** (seluruh komputasi numerik Bayesian EAP & statistik ditulis ringan dengan Math standar JS agar bundle minimal dan < 25 ms).
- **Test Runner:** Vitest.

---

## 3. Commands

```powershell
# Jalankan seluruh unit test mesin skoring (determinisme, GRM/2PL, EAP, Big Five, Validity Guard)
npx vitest run tests/scoring-engine/

# Jalankan benchmark performa lokal (verifikasi < 25 ms untuk 204 jawaban)
npx vitest run tests/scoring-engine/performance.test.ts
```

---

## 4. Project Structure

```text
src/domain/scoring-engine/
├── types.ts                  # Kontrak I/O: AnswerRecord, ScoringInput, AssessmentResult
├── bayesian-eap.ts           # Kuadratur numerik Bayesian EAP (GRM 6-poin & 2PL forced-choice) + Fisher Info
├── facets-scorer.ts          # Agregasi 20 sub-faset & deteksi faset kontras terhadap dikotomi
├── cognitive-functions.ts    # Pengukuran hybrid 8 fungsi (direct + Beebe stack) & sinyal stres
├── big-five-scorer.ts        # Skoring IPIP-NEO-120 (5 domain × 30 faset, reverse scoring) + bridge MBTI
├── validity-guard.ts         # Deteksi speeding, extreme, >25% tergantung situasi, netral IPIP, kontradiksi
├── evidence-trace.ts         # Ekstraksi 2–4 jawaban paling berkontribusi & jawaban kontras per klaim
└── index.ts                  # Public API tunggal: scoreAssessment() & computeItemInformation()
tests/scoring-engine/
├── bayesian-eap.test.ts      # Uji akurasi numerik θ, SE(θ) mengecil saat item konsisten, total P = 100%
├── big-five-scorer.test.ts   # Uji reverse scoring plus/minus & 5×30 faset IPIP-NEO-120
├── cognitive-hybrid.test.ts  # Uji pengukuran langsung 8 fungsi vs stack teoritis & resolusi Best-Fit
├── validity-guard.test.ts    # Uji seluruh trigger kualitas jawaban & efek ke Confidence Score
└── performance.test.ts       # Uji latensi kalkulasi penuh < 25 ms pada 204 jawaban
```

---

## 5. Formulasi Matematis & Kontrak Kode

### Alur Pipeline Komputasi Deterministik (< 25 ms)
```mermaid
flowchart LR
    In["ScoringInput (answers, moodContext, roleMasking, bestFitOverrides, itemsById)"] --> Split{"Pisahkan Jenis Item"}

    Split -- "MBTI_LIKERT_6 / BIPOLAR_6 / FORCED_CHOICE" --> EAP["bayesian-eap.ts: Posterior Theta, SE, P 16 Tipe, Tie-Break I/N/F/P"]
    Split -- "MBTI + DEPENDS_ON_CONTEXT" --> Facet["facets-scorer.ts: 20 Faset + Kontras Faset"]
    Split -- "functionWeights + activeType" --> Cog["cognitive-functions.ts: 8 Fungsi Hybrid + Stress Stage"]
    Split -- "IPIP_LIKERT_5 (jika Mode Mendalam)" --> B5["big-five-scorer.ts: 5 Domain x 30 Faset OCEAN + Bridge"]
    Split -- "Seluruh AnswerRecord + ResponseTime" --> Guard["validity-guard.ts: Speeding, Extreme, Acquiescence, >25% Konteks, Kontradiksi"]

    EAP --> Trace["evidence-trace.ts: 2-4 Bukti Kontributif & Kontras per EvidenceTargetKey"]
    Facet --> Trace
    Cog --> Trace
    B5 --> Trace

    EAP --> Out["AssessmentResult (reportedType, activeType, burnoutReversalRisk, workSocialDivergence, confidenceScore)"]
    Guard --> Out
    Trace --> Out
```

### 5.1 Bayesian EAP (*IRT-Ready*) & *Fisher Information*
- **Grid kuadratur tetap:** $Q = 81$ titik seragam pada $\theta \in [-4.0, +4.0]$ ($\Delta\theta = 0.1$) dengan prior standar $\ln P(\theta_q) = -\tfrac{1}{2}\theta_q^2$.
- **GRM 6-poin (`MBTI_LIKERT_6`, `MBTI_BIPOLAR_6`):**
  - Nilai respons $v \in \{1..6\}$ dibalik menjadi $c = 7 - v$ jika `polarity === -1` (pada `MBTI_BIPOLAR_6`, `polarity` dikunci `1`; sehingga $c$ besar selalu mengarah ke kutub kanan $\theta > 0$).
  - Peluang kumulatif batas: $P^*(k \mid \theta) = \frac{1}{1 + \exp(-a_i(\theta - b_{ik}))}$ untuk $k \in \{1..5\}$, dengan $P^*(0) = 1$ dan $P^*(6) = 0$.
  - Likelihood kategori: $P(X_i = c \mid \theta) = \max\big(10^{-9},\; P^*(c-1 \mid \theta) - P^*(c \mid \theta)\big)$.
- **2PL *Forced-Choice* (`MBTI_FORCED_CHOICE`, `polarity` dikunci `1`):**
  - Respons $v \in \{1, 2\}$ (`1` = `leftOption` kutub kiri, `2` = `rightOption` kutub kanan).
  - $P(\text{kanan} \mid \theta) = \frac{1}{1 + \exp(-a_i(\theta - b_i))}$, $P(\text{kiri} \mid \theta) = 1 - P(\text{kanan} \mid \theta)$ (dijepit ke `[1e-9, 1 - 1e-9]`).
- **Jawaban `DEPENDS_ON_CONTEXT`:** Kontribusi log-likelihood `0` (likelihood `1`) pada seluruh grid — tidak menggeser $\hat{\theta}$ maupun mengecilkan $\text{SE}(\hat{\theta})$, tetapi dicatat sebagai sinyal ambiguitas faset & *Validity Guard*.
- **Estimasi Posterior (*Log-Likelihood + Log-Sum-Exp*, Anti-Underflow):**
  - Hitung log-posterior $\ell_q = \ln P(\theta_q) + \sum_i \ln P(x_i \mid \theta_q)$, lalu stabilkan: $m = \max_q \ell_q$ dan $w_q = \frac{\exp(\ell_q - m)}{\sum_r \exp(\ell_r - m)}$.
  - $\hat{\theta} = \sum_q \theta_q w_q$, $\text{SE}(\hat{\theta}) = \sqrt{\sum_q (\theta_q - \hat{\theta})^2 w_q}$, dan $P(\text{kanan}) = \sum_{\theta_q > 0} w_q + 0.5\,w_{\theta_q=0}$.
  - **Konsistensi `dominantPole` & *Tie-Breaking* (*MBTI Manual* Ed. 3):** `dominantPole` dikotomi **selalu ditentukan dari `rightProbability >= 0.5`** (tepat di $0.5 \to$ kutub kanan **`I, N, F, P`**) sehingga `reportedType` dijamin 100% identik dengan peringkat #1 `typeProbabilities`.
- **Rumus *Fisher Information* (`computeItemInformation(item, theta)`):**
  - Untuk `2PL`: $I_i(\theta) = a_i^2 P(\text{kanan}\mid\theta)\big(1 - P(\text{kanan}\mid\theta)\big)$.
  - Untuk `GRM 6-poin` (*Samejima*): $I_i(\theta) = \sum_{c=1}^{6} \frac{\big(a_i [P^*(c-1)(1-P^*(c-1)) - P^*(c)(1-P^*(c))]\big)^2}{\max(10^{-9},\, P(X_i=c\mid\theta))}$.
- **Probabilitas 16 Tipe:** Untuk tiap tipe $T = (d_1, d_2, d_3, d_4)$, $P(T) = \prod_{j=1}^4 P(d_j)$ (dijamin $\sum_{T} P(T) = 1$).
- **Ambang *Preference Clarity*** (berbasis probabilitas kutub dominan $p = \max(P_{\text{kiri}}, P_{\text{kanan}})$):
  - `SLIGHT`: $p < 0.65$ | `MODERATE`: $0.65 \le p < 0.80$ | `CLEAR`: $0.80 \le p < 0.92$ | `VERY_CLEAR`: $p \ge 0.92$.

### 5.1b Rumus Eksak Sub-Skorer, *Validity Guard*, & *Confidence Score*
- **Skor 20 Faset (`facets-scorer.ts`):** Untuk tiap item `VALUE` pada `facetId`, skor terarah ke kanan $s \in [0, 1]$ adalah $(c-1)/5$ (`6-poin`) atau `v === 2 ? 1 : 0` (`2PL`); rata-rata tertimbang per faset $\times 100$ menghasilkan `scoreRight0To100`. Jika `answeredCount === 0` (mis. semua `DEPENDS_ON_CONTEXT` pada Mode Ringkas), beri `scoreRight0To100 = 50` dan `isUndetermined = true`. Faset kontras jika arah menyimpang $\ge 10$ poin dari `50` berlawanan dengan `dominantPole` dikotomi (`contrastStrength`: `'STRONG'` bila $\ge 20$ poin menyimpang ke kutub lawan [$\ge 70$ vs kiri / $\le 30$ vs kanan], `'MODERATE'` bila $10\text{–}19.9$ poin, `'NONE'` selainnya).
- **`workSocialDivergence`:** `true` jika ada minimal 1 dikotomi yang memiliki $\ge 2$ jawaban `WORK` dan $\ge 2$ jawaban `SOCIAL | GENERAL` dengan selisih rerata skor terarah $[0..1] \ge 0.30$.
- **Skor Hybrid 8 Fungsi (`cognitive-functions.ts`):**
  - `MBTI_LIKERT_6`: tiap `fn` pada `functionWeights` menerima endorsement $((v - 1)/5) \times w$ dengan bobot maks $w$.
  - `MBTI_BIPOLAR_6`: `leftFunctionWeights` menerima $((6 - v)/5) \times w$ dan `rightFunctionWeights` menerima $((v - 1)/5) \times w$ (bobot maks per sisi = $w$, dibagi rata saat di tengah).
  - `MBTI_FORCED_CHOICE`: `v === 1` memberi $1 \times w$ ke `leftFunctionWeights` (`0` ke kanan); `v === 2` sebaliknya.
  - `directScores0To100[fn]` = $\frac{\sum \text{endorsed}}{\sum w_{\max}} \times 100$ (fallback `50` bila $\sum w_{\max} = 0$) — netral terhadap jumlah item adaptif.
  - **`stressStage` & `burnoutReversalRisk`:** `'IN_THE_GRIP'` bila `moodContext === 'HIGH_STRESS'` atau (`moodContext === 'PRESSURED'` dan skor langsung fungsi inferior $\ge$ skor dominan $- 10$); `'DOMINANT_OVERDONE'` bila `moodContext === 'PRESSURED'` atau (`roleMasking === 'WORK_MASKED'` dengan skor dominan $\ge 75$); selainnya `'NORMAL'`. `burnoutReversalRisk = true` bila `stressStage !== 'NORMAL'` dan (`bigFive?.domains.N.score0To100 >= 65` atau `workSocialDivergence` atau `hasBestFitConflict`).
- **Big Five IPIP-NEO-120 (`big-five-scorer.ts`):** Skor item `plus` $= v$, `minus` $= 6 - v$; skor faset $= \frac{\text{mean} - 1}{4} \times 100$; skor domain = rerata 6 fasetnya.
- **Validity Guard (`validity-guard.ts`) & `confidenceScore`:**
  - `speedingRatio`: proporsi seluruh jawaban dengan `responseTimeMs < 1200` (peringatan jika `> 0.20`).
  - `extremeRatio`: proporsi jawaban Likert (`MBTI_LIKERT_6`, `MBTI_BIPOLAR_6`, `IPIP_LIKERT_5`) pada titik ujung (`1`/`6` atau `1`/`5`), di luar `MBTI_FORCED_CHOICE` (peringatan jika `> 0.70`).
  - `acquiescenceRatio`: proporsi jawaban Likert searah (`MBTI_LIKERT_6`, `IPIP_LIKERT_5`) sebelum *reverse scoring* bernilai tinggi ($\ge 5$ pada 6-poin atau $\ge 4$ pada 5-poin), di luar item bipolar/*forced-choice* (peringatan jika `> 0.75`).
  - `dependsOnContextRatio`: jumlah `DEPENDS_ON_CONTEXT` dibagi total item **MBTI/Jungian saja** (peringatan jika `> 0.25`).
  - `ipipNeutralRatio`: proporsi nilai `3` pada `IPIP_LIKERT_5` (`null` jika belum ada jawaban IPIP; peringatan jika `> 0.45`).
  - `contradictionPairs`: pasangan `contrastPairId` berlawanan `polarity` di mana kedua item memiliki $|v_A - (7 - v_B)| \ge 4$ pada skala `1..6` (peringatan jika $\ge 2$ pasang).
  - **`confidenceScore` (`[5..100]`):** $\text{clamp}\big(100 - \overline{\text{SE}} \cdot 65 - \text{penalti}, 5, 100\big)$, dengan penalti: `speeding > 0.20` (`-15`), `dependsOnContext > 0.25` (`-15`), `extreme > 0.70` (`-8`), `acquiescence > 0.75` (`-8`), `contradictionPairs >= 2` (`-12`), `HIGH_STRESS` (`-8`), `WORK_MASKED` (`-6`).
- **Evidence Trace (`evidence-trace.ts`):** Mengurutkan item berdasarkan $\Delta\text{info} = |\text{skorTerarah} - 0.5| \cdot a_i \cdot (1 + w_{\text{fn}})$ dan mengambil 2–4 bukti (minimal 1 item kontras bila tersedia); target `'stress:grip'` memakai item bertag `'STRESS'` atau indikator inferior/kontras tertinggi, dan `'practical:profile'` menggabungkan bukti terkuat lintas faset dominan.

### 5.2 Kontrak Tipe Publik (`src/domain/scoring-engine/types.ts`)

```typescript
import type {
  BigFiveDomainCode,
  CognitiveFunctionCode,
  DichotomyCode,
  PoleCode,
  QuestionItem,
} from '../question-bank/types';

export type MoodContext = 'NORMAL' | 'PRESSURED' | 'HIGH_STRESS';
export type RoleMaskingContext = 'NATURAL' | 'WORK_MASKED';
export type PreferenceClarity = 'SLIGHT' | 'MODERATE' | 'CLEAR' | 'VERY_CLEAR';
export type StressStage = 'NORMAL' | 'DOMINANT_OVERDONE' | 'IN_THE_GRIP';

export type AnswerRecord =
  | { kind: 'VALUE'; itemId: string; value: number; responseTimeMs: number; answeredAt: number }
  | { kind: 'DEPENDS_ON_CONTEXT'; itemId: string; responseTimeMs: number; answeredAt: number };

export type BestFitOverride =
  | { dichotomy: 'EI'; chosenPole: 'E' | 'I'; chosenAt: number }
  | { dichotomy: 'SN'; chosenPole: 'S' | 'N'; chosenAt: number }
  | { dichotomy: 'TF'; chosenPole: 'T' | 'F'; chosenAt: number }
  | { dichotomy: 'JP'; chosenPole: 'J' | 'P'; chosenAt: number };

export interface ScoringInput {
  answers: readonly AnswerRecord[];
  moodContext: MoodContext;
  roleMasking: RoleMaskingContext;
  bestFitOverrides: readonly BestFitOverride[];
  itemsById: ReadonlyMap<string, QuestionItem>;
}

export interface DichotomyScore {
  code: DichotomyCode;
  theta: number;                    // Kontinu [-4, +4]
  se: number;                       // Standard Error posterior
  rightProbability: number;         // P(kutub kanan) dalam [0, 1]
  dominantPole: PoleCode;
  clarity: PreferenceClarity;
  answeredCount: number;
  dependsOnContextCount: number;
}

export interface EvidenceEntry {
  itemId: string;
  promptPreview: string;
  userResponseLabel: string;
  directionPole: PoleCode | 'CONTEXTUAL';
  contributionWeight: number;       // Besar pengaruh terhadap skor
  isContrasting: boolean;
}

export interface ValidityReport {
  speedingRatio: number;
  extremeRatio: number;
  /** Rasio menyetujui (nilai tinggi sebelum reverse scoring) lintas pasangan/item plus-minus; waspadai jika > 0.75 (krusial untuk kunci asimetris IPIP A/E). */
  acquiescenceRatio: number;
  dependsOnContextRatio: number;    // Peringatan jika > 0.25
  ipipNeutralRatio: number | null;  // Peringatan jika > 0.45
  roleMaskingActive: boolean;
  contradictionPairs: readonly [string, string][];
  warnings: readonly string[];
}

export type EvidenceTargetKey =
  | 'summary:overview'
  | `dichotomy:${DichotomyCode}`
  | 'facets:overview'
  | 'temperament:keirsey'
  | 'functions:hybrid'
  | 'stress:grip'
  | 'practical:profile'
  | 'bigfive:summary';

export interface AssessmentResult {
  reportedType: string;             // Mis. "INTP" (selalu === typeProbabilities[0].type)
  activeType: string;               // Tipe Best-Fit jika ada override; selain itu = reportedType
  hasBestFitConflict: boolean;
  moodContext: MoodContext;
  roleMasking: RoleMaskingContext;
  workSocialDivergence: boolean;    // True bila ada dikotomi dgn selisih WORK vs SOCIAL/GENERAL >= 0.30
  typeProbabilities: readonly { type: string; probability: number }[]; // 16 tipe terurut menurun
  dichotomies: Record<DichotomyCode, DichotomyScore>;
  facets: readonly {
    facetId: string;
    dichotomy: DichotomyCode;
    answeredCount: number;
    isUndetermined: boolean;
    scoreRight0To100: number;
    contrastStrength: 'NONE' | 'MODERATE' | 'STRONG';
    isContrastingWithDichotomy: boolean;
  }[];
  cognitiveFunctions: {
    directScores0To100: Record<CognitiveFunctionCode, number>;
    activeStack: readonly { role: string; fn: CognitiveFunctionCode }[];
    notableDivergences: readonly string[];
    stressGripRisk: 'LOW' | 'MODERATE' | 'ELEVATED';
    stressStage: StressStage;       // Normal vs Dominan Overdone vs In-the-Grip
    burnoutReversalRisk: boolean;   // Sinyal risiko kelelahan tipe terbalik (Garden) bila IPIP N tinggi + stres/kontras
    tertiaryAttitudeNote: string;   // Catatan epistemik: sikap E/I fungsi tersier masih terbuka secara empiris
  };
  bigFive: {
    domains: Record<BigFiveDomainCode, { score0To100: number; facets: Record<number, number> }>;
    mbtiAlignmentNotes: readonly string[];
  } | null;
  validity: ValidityReport;
  confidenceScore: number;          // 0–100
  evidenceByTarget: Partial<Record<EvidenceTargetKey, readonly EvidenceEntry[]>>;
}
```

---

## 6. Testing Strategy

- **Determinisme:** Input identik menghasilkan `JSON.stringify(result)` identik byte-per-byte.
- **Properti Bayesian:** Menambah item konsisten pada 1 dikotomi **wajib** memperkecil $\text{SE}(\hat{\theta})$; jawaban `DEPENDS_ON_CONTEXT` tidak mengubah $\hat{\theta}$; jumlah 16 probabilitas tipe selalu berada dalam `1.0 ± 1e-6`.
- **Skoring Polaritas & Big Five:** Membalik seluruh jawaban (`v → 7 - v` pada Likert/Bipolar 6-poin; `v → 3 - v` pada `MBTI_FORCED_CHOICE`; `v → 6 - v` pada IPIP) membalik tanda $\hat{\theta}$ (simetris bila ambang simetris) dan mencerminkan skor Big Five di sekitar 50; serta verifikasi `reportedType === typeProbabilities[0].type` pada seluruh kasus termasuk $\text{rightProbability} = 0.5$.
- **Konflik *Best-Fit*:** Jika `bestFitOverrides` mengubah 1 huruf (*upsert* per dikotomi), `activeType` berubah dan `hasBestFitConflict === true`, sedangkan `reportedType` dan `dichotomies` tetap tidak berubah.
- **Validity Guard:** Skenario simulasi *speeding* (< 1.200 ms), > 25% `DEPENDS_ON_CONTEXT`, > 45% netral IPIP, *acquiescence* tinggi (`> 0.75`), dan kontradiksi `contrastPairId` memicu `warnings` spesifik dan menurunkan `confidenceScore`.
- **Tie-Breaking & Stres:** Uji posisi persis $\hat{\theta}=0$ menghasilkan `I, N, F, P` dengan `clarity === 'SLIGHT'`, serta uji perbedaan `stressStage === 'DOMINANT_OVERDONE'` vs `'IN_THE_GRIP'`.
- **Performa:** `scoreAssessment()` dengan 204 jawaban harus selesai dalam **< 25 ms** (rata-rata dari 20 eksekusi).

---

## 7. Boundaries

- **Always Do:** Jaga seluruh modul 100% murni (tanpa akses `window`, `localStorage`, `Date.now()`, atau I/O); validasi angka agar bebas `NaN`/`Infinity`.
- **Ask First:** Mengubah formula ambang *Preference Clarity* atau menambah dependensi library matematika eksternal.
- **Never Do:** Meng-hardcode bobot soal di dalam kode logika (semua parameter wajib dibaca dari `question-bank`); menimpa `reportedType` saat terjadi override *Best-Fit*.

---

## 8. Success Criteria

- [ ] Seluruh 5 file uji di `tests/scoring-engine/` lulus 100% dengan *line coverage* ≥ 90%.
- [ ] Total probabilitas 16 tipe selalu tepat 100% (`1.0 ± 1e-6`).
- [ ] `computeItemInformation(item, theta)` akurat dan siap dipakai oleh `adaptive-flow`.
- [ ] Benchmark 204 jawaban berjalan < 25 ms di Node/browser lokal.

---

## 9. Open Questions

- Tidak ada; kalibrasi numerik awal untuk `expert-initialized priors` (rentang default `a` dan `b[]`) akan diturunkan bersama `SPEC-question-bank.md` setelah `knowledge-base` selesai.
