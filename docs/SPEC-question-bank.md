# SPEC — Modul `question-bank`

- **Module ID:** `question-bank`
- **Referensi PRD:** [`PRD.md`](PRD.md) (`v1.3`)
- **Bergantung Pada:** `knowledge-base`
- **Dikonsumsi Oleh:** `scoring-engine`, `adaptive-flow`
- **Status:** Revisi `v1.3` (*Implementation-Ready*) — Terkunci Standar Industri & Literatur

---

## 1. Objective

Menyediakan bank soal **100% orisinal berbahasa Indonesia** beserta metadata psikometri terpisah (*calibration-ready*) untuk ketiga mode tes (`QUICK`, `ADAPTIVE_STANDARD`, `DEEP_HYBRID`), kartu verifikasi *Best-Fit*, dan integrasi utuh **IPIP-NEO-120 Bahasa Indonesia** (aset *public domain* dari [`../references/ipip-neo/ipip-neo-120-id-questions.json`](../references/ipip-neo/ipip-neo-120-id-questions.json)).

Seluruh parameter item (`a`, `b[]`, bobot faset, indikator fungsi kognitif) dipisahkan dari kode logika sebagai berkas data JSON agar mudah diaudit, direvisi, dan dikalibrasi ulang secara empiris di masa depan tanpa mengubah mesin skoring.

---

## 2. Tech Stack & Format Data

- **Bahasa Kontrak Tipe:** TypeScript (`strict: true`) di `src/domain/question-bank/`.
- **Format Data:** JSON statis lokal (`src/data/questions/*.json`) yang di-bundle langsung oleh Vite agar berjalan **100% offline**.
- **Atribusi Lisensi:** Menyertakan catatan atribusi MIT (`Alheimsins/b5-johnson-120-ipip-neo-pi-r`) dan *public domain* IPIP pada berkas metadata IPIP-NEO-120.

---

## 3. Commands

```powershell
# Validasi skema, keseimbangan polaritas, cakupan 20 faset & 8 fungsi, serta integritas parameter IRT
npm run validate:bank

# Jalankan unit test kontrak question-bank
npx vitest run tests/question-bank/
```

---

## 4. Project Structure

```text
src/
├── domain/question-bank/
│   ├── types.ts                  # Kontrak tipe Discriminated Union item, skala, & kartu Best-Fit
│   ├── loader.ts                 # Akses tervalidasi ke bank soal & indeks cepat per dikotomi/faset
│   └── validator.ts              # Validasi integritas skema, keseimbangan plus/minus, & range parameter
└── data/questions/
    ├── mbti-core-48.json         # 48 soal inti (12/dikotomi) — mencakup 20 faset + sinyal 8 fungsi
    ├── mbti-adaptive-pool.json   # 64–80 soal pendalaman skenario trade-off & bipolar (θ ≈ 0)
    ├── mbti-quick-subset.json    # Daftar 36 ID soal terpilih dari mbti-core-48 untuk Mode Ringkas
    ├── best-fit-cards.json       # Kartu kontras verifikasi Best-Fit per dikotomi & pasangan fungsi
    └── ipip-neo-120-id.json      # 120 item Big Five Bahasa Indonesia (5 domain × 6 faset × 4 item)
tests/question-bank/
└── bank-integrity.test.ts        # Uji kelengkapan kuota, polaritas, parameter GRM/2PL, & duplikasi ID
```

---

## 5. Code Style & Kontrak Tipe

```typescript
export type DichotomyCode = 'EI' | 'SN' | 'TF' | 'JP';
export type PoleCode = 'E' | 'I' | 'S' | 'N' | 'T' | 'F' | 'J' | 'P';
export type CognitiveFunctionCode = 'Ni' | 'Ne' | 'Si' | 'Se' | 'Ti' | 'Te' | 'Fi' | 'Fe';
export type BigFiveDomainCode = 'N' | 'E' | 'O' | 'A' | 'C';
export type ContextTag = 'GENERAL' | 'WORK' | 'SOCIAL' | 'DECISION' | 'STRESS';

export const EVEN_SCALE_6_LABELS: readonly string[] = [
  'Sangat Tidak Sesuai',
  'Tidak Sesuai',
  'Agak Tidak Sesuai',
  'Agak Sesuai',
  'Sesuai',
  'Sangat Sesuai',
] as const;

export const IPIP_SCALE_5_LABELS: readonly string[] = [
  'Sangat Tidak Akurat',
  'Tidak Akurat',
  'Netral',
  'Akurat',
  'Sangat Akurat',
] as const;

export interface BaseMbtiItem {
  id: string;                     // Format stabil: "EI_CORE_01", "TF_ADP_04"
  dichotomy: DichotomyCode;
  facetId: string;                // Merujuk facets-20.json, mis. "EI_F1"
  tier: 'CORE' | 'ADAPTIVE';
  contextTag: ContextTag;
  /** Arah +1 berarti nilai tinggi mengarah ke kutub kanan (I/N/F/P); -1 mengarah ke kutub kiri (E/S/T/J). */
  polarity: 1 | -1;
  /** ID pasangan item berlawanan untuk cek konsistensi Validity Guard (opsional). */
  contrastPairId?: string;
}

export interface MbtiLikert6Item extends BaseMbtiItem {
  kind: 'MBTI_LIKERT_6';
  prompt: string;                 // Pernyataan perilaku konkret, framing netral
  /** Bobot indikator langsung ke 8 fungsi kognitif (0..1); selalu mengikuti endorsement mentah kalimat prompt (v-1)/5. */
  functionWeights: Partial<Record<CognitiveFunctionCode, number>>;
  /** Parameter GRM (expert-initialized prior): diskriminasi a > 0 & 5 ambang naik b[0..4]. */
  irt: { a: number; b: [number, number, number, number, number] };
}

export interface MbtiBipolar6Item extends BaseMbtiItem {
  kind: 'MBTI_BIPOLAR_6';
  scenario: string;
  /** Dikunci polarity: 1 agar leftOption selalu kutub kiri (E/S/T/J) & rightOption selalu kutub kanan (I/N/F/P). */
  polarity: 1;
  leftOption: string;             // Kutub kiri (E/S/T/J) — setara daya tariknya
  rightOption: string;            // Kutub kanan (I/N/F/P) — setara daya tariknya
  /** Bobot indikator fungsi kognitif per kutub (0..1): kiri aktif saat memilih 1..3, kanan saat 4..6. */
  leftFunctionWeights: Partial<Record<CognitiveFunctionCode, number>>;
  rightFunctionWeights: Partial<Record<CognitiveFunctionCode, number>>;
  irt: { a: number; b: [number, number, number, number, number] };
}

export interface MbtiForcedChoiceItem extends BaseMbtiItem {
  kind: 'MBTI_FORCED_CHOICE';
  scenario: string;               // Skenario trade-off konkret di titik tengah θ ≈ 0
  /** Dikunci polarity: 1 agar leftOption (A) selalu kutub kiri & rightOption (B) selalu kutub kanan. */
  polarity: 1;
  leftOption: string;             // Pilihan A (kutub kiri E/S/T/J)
  rightOption: string;            // Pilihan B (kutub kanan I/N/F/P)
  leftFunctionWeights: Partial<Record<CognitiveFunctionCode, number>>;
  rightFunctionWeights: Partial<Record<CognitiveFunctionCode, number>>;
  irt: { a: number; b: number };  // Parameter 2PL dengan b dekat 0
}

export interface IpipLikert5Item {
  kind: 'IPIP_LIKERT_5';
  id: string;                     // ID asli dari ipip-neo-120-id-questions.json
  text: string;
  domain: BigFiveDomainCode;
  facet: 1 | 2 | 3 | 4 | 5 | 6;
  keyed: 'plus' | 'minus';
}

export type QuestionItem =
  | MbtiLikert6Item
  | MbtiBipolar6Item
  | MbtiForcedChoiceItem
  | IpipLikert5Item;

export interface BestFitCard {
  id: string;
  dichotomy: DichotomyCode;
  leftPole: PoleCode;
  rightPole: PoleCode;
  title: string;
  leftDescription: string;
  rightDescription: string;
  functionContrastHint: string;   // Mis. "Te–Ni vs Ti–Ne dalam memecahkan masalah"
  stressContrastHint: string;     // Kontras perilaku saat tertekan/lelah (Quenk) vs topeng kerja
}

export interface QuestionBank {
  core48: readonly MbtiLikert6Item[] | readonly (MbtiLikert6Item | MbtiBipolar6Item)[];
  adaptivePool: readonly (MbtiBipolar6Item | MbtiForcedChoiceItem)[];
  quickSubsetIds: readonly string[];
  bestFitCards: readonly BestFitCard[];
  ipip120: readonly IpipLikert5Item[];
  itemsById: ReadonlyMap<string, QuestionItem>;
  mbtiItemsByDichotomy: Record<DichotomyCode, readonly (MbtiLikert6Item | MbtiBipolar6Item | MbtiForcedChoiceItem)[]>;
}

export declare function loadQuestionBank(): QuestionBank;
```

### Kuota & Keseimbangan Minimum Bank Soal
- **Inti (`mbti-core-48.json`):** Tepat **48 item** (12/dikotomi), setiap dari 20 sub-faset diwakili minimal **2 item** dengan polaritas berlawanan (`+1` dan `-1` seimbang 50/50 per dikotomi), setiap dari 8 fungsi kognitif memiliki minimal **6 indikator langsung** tersebar di soal inti, dan minimal **6 pasang** `contrastPairId` lintas 4 dikotomi (minimal 2 pasang di `SN`, 2 di `TF`, 1 di `EI`, 1 di `JP`) untuk deteksi kontradiksi & *acquiescence*.
- **Aturan Kritis Soal `SN` (*OEJTS* $n=25{,}568$):** Seluruh item `SN` wajib lolos kaidah [`item-writing-rubric.md`](knowledge-base/taxonomy/item-writing-rubric.md) anti-*cross-loading* (berbasis pengamatan konkret-historis vs pola-konseptual, dilarang memakai kata elitis seperti *kreatif, imajinatif, visioner, membosankan*).
- **Pool Adaptif (`mbti-adaptive-pool.json`):** Minimal **64 item** (16/dikotomi) berfokus pada skenario *trade-off* (`MBTI_FORCED_CHOICE` & `MBTI_BIPOLAR_6`) dengan daya pembeda tinggi di titik tengah (`a >= 1.2`, `|b| <= 0.6`), mencakup semua 20 faset dan konteks `WORK` / `SOCIAL` / `STRESS`.
- **Mode Ringkas (`mbti-quick-subset.json`):** **36 item** (9/dikotomi) dipilih dari item inti (`mbti-core-48.json`) berdaya pembeda tertinggi dengan cakupan seluruh 20 faset (minimal 1–2/faset).
- **Big Five (`ipip-neo-120-id.json`):** Utuh **120 item** (5 domain × 6 faset × 4 item) tanpa pemotongan. **Wajib menerapkan seluruh hasil audit [`11-open-datasets-notes.md`](knowledge-base/sources/11-open-datasets-notes.md) dan [`mbti-bigfive-bridge.json`](knowledge-base/taxonomy/mbti-bigfive-bridge.json)**: memperbaiki **10 salah terjemahan kritis** (`#012, #013, #019, #021, #044, #047, #103, #109, #114, #118`), **4 bias budaya/politik AS** (`#021, #028, #088, #098`), typo/tata bahasa serta konsistensi pronomina (`-ku`/`saya`), tanpa mengubah konstruksi asli atau kunci `plus`/`minus`. Label pilihan nilai tengah `3` wajib diperbaiki menjadi `"Netral"` (menggantikan `"Antara Akurat Ataupun Tidak Akurat"`).

---

## 6. Testing & Verification Strategy

Pengujian otomatis melalui `tests/question-bank/bank-integrity.test.ts` (Vitest):
1. **Unik & Referensial:** Semua `id` unik; seluruh `facetId` cocok dengan `facets-20.json`; seluruh `contrastPairId` saling menunjuk balik secara simetris (minimal 6 pasang lintas 4 dikotomi) dan memiliki `contextTag` yang sama serta `polarity` berlawanan; semua `BestFitCard` memiliki `leftPole`/`rightPole` cocok dengan `dichotomy`-nya; seluruh `mbti-quick-subset` adalah ID valid dari `mbti-core-48`.
2. **Validitas Parameter IRT & Bobot Fungsi:** Seluruh `a > 0`; pada `MBTI_LIKERT_6` & `MBTI_BIPOLAR_6`, array `b` selalu terurut naik ketat (`b[0] < b[1] < b[2] < b[3] < b[4]`); semua bobot `functionWeights` / `leftFunctionWeights` / `rightFunctionWeights` bernilai `0 < w <= 1` dan minimal ada 1 bobot per item; seluruh item bipolar/*forced-choice* ber-`polarity === 1`.
3. **Keseimbangan Psikometri:** Setiap dikotomi pada `mbti-core-48` memiliki rasio polaritas `+1/-1` tepat `6:6`, cakupan semua 5 faset, dan minimal 6 indikator untuk setiap fungsi kognitif (`Ni..Fe`).
4. **Integritas & Audit IPIP-NEO-120:** Tepat 120 item, 24 item per domain (`N, E, O, A, C`), 4 item per faset (`1..6`), distribusi `plus`/`minus` cocok dengan sumber asli (`A: 7+/17-`, `E: 18+/6-`, dst.), serta bebas dari 10 salah terjemahan kritis dan frasa bias pemilu AS yang telah dicatat di KB.
5. **Audit Skala:** 0 item MBTI yang memakai skala ganjil (5/7 poin); 0 item IPIP yang memakai skala genap.

---

## 7. Boundaries

- **Always Do:** Gunakan redaksi Bahasa Indonesia yang alami, setara daya tariknya di kedua kutub (*comparable attractiveness*), dan berbasis perilaku konkret (*anti-remembering-self*); simpan parameter `irt` sebagai data terpisah yang siap dikalibrasi ulang.
- **Ask First:** Mengubah ID item yang sudah dirilis (dapat memutus penyimpanan lokal pengguna); menambah atau mengurangi jumlah faset dari 20.
- **Never Do:** Menyalin kalimat item resmi MBTI® maupun item *crowdsourced* mentah yang melanggar lisensi; mencantumkan nilai moral superior/inferior pada salah satu kutub jawaban.

---

## 8. Success Criteria

- [ ] Seluruh 5 berkas JSON bank soal terisi lengkap dan lolos `npm run validate:bank` dengan 0 error.
- [ ] Seluruh uji di `tests/question-bank/bank-integrity.test.ts` lulus 100%.
- [ ] Tersedia minimal 8 kartu verifikasi `best-fit-cards.json` (2 kartu per dikotomi dengan kontras skenario nyata, `functionContrastHint`, dan `stressContrastHint`).
- [ ] Setiap item di `mbti-core-48.json` dan `mbti-adaptive-pool.json` dapat dilacak keterkaitannya ke konstruk pada `docs/knowledge-base/taxonomy/` dan lolos checklist 10 butir [`item-writing-rubric.md`](knowledge-base/taxonomy/item-writing-rubric.md).

---

## 9. Open Questions

- Tidak ada; daftar eksak 10 salah terjemahan kritis, 4 bias budaya, dan typo `ipip-neo-120-id-questions.json` yang harus diperbaiki sudah terdokumentasi rinci di [`11-open-datasets-notes.md`](knowledge-base/sources/11-open-datasets-notes.md) dan [`mbti-bigfive-bridge.json`](knowledge-base/taxonomy/mbti-bigfive-bridge.json).
