# SPEC — Modul `profile-synthesis`

- **Module ID:** `profile-synthesis`
- **Referensi PRD:** [`PRD.md`](PRD.md) (`v1.4`)
- **Bergantung Pada:** `scoring-engine`, `knowledge-base`
- **Dikonsumsi Oleh:** `web-app-offline`
- **Status:** Revisi `v1.4` (*Implementation-Ready*) — Terkunci Standar Industri, Literatur, & UI Editorial Terbuka Penuh

---

## 1. Objective

Membangun mesin perakit narasi **100% algoritmik offline dan komposisional** (tanpa LLM/API eksternal dan **tanpa *template* statis 1 dari 16 tipe**) yang mengubah `AssessmentResult` menjadi laporan personal 4 lapisan yang benar-benar fleksibel mengikuti seluruh kombinasi jawaban pengguna, lengkap dengan:
- Narasi keunikan kombinasi faset & kontradiksi antar-faset (dua orang bertipe sama mendapat narasi berbeda jika fasetnya berbeda).
- Narasi **hybrid 8 fungsi kognitif** & dinamika **Saat Normal vs Saat Stres (*In the Grip*)**.
- Pemaketan ***Evidence Trace*** (2–4 bukti jawaban nyata pengguna per kesimpulan kunci).
- Mesin respons ***Living Profile Calibration*** yang menjelaskan penyebab algoritmik secara spesifik ketika pengguna menandai suatu bagian sebagai **`Kurang pas`** atau **`Sebagian`**.

---

## 2. Tech Stack & Sumber Konten

- **Bahasa:** TypeScript (`strict: true`), fungsi murni (*pure functions*), 0 dependensi runtime eksternal.
- **Sumber Fragmen Narasi & Taksonomi Runtime:** Berkas JSON lokal orisinal berbahasa Indonesia (`src/data/narratives/*.json`) serta cerminan runtime dari 5 berkas JSON `knowledge-base` di `src/data/taxonomy/*.json` (dijamin identik oleh unit test terhadap `docs/knowledge-base/taxonomy/*.json`).

---

## 3. Commands

```powershell
# Jalankan unit test komposisi narasi, diferensiasi faset, Evidence Trace, & kalibrasi Kurang Pas
npx vitest run tests/profile-synthesis/
```

---

## 4. Project Structure

```text
src/
├── domain/profile-synthesis/
│   ├── types.ts                  # SynthesizedProfile, ProfileSection, CalibrationInsight
│   ├── summary-composer.ts       # Lapisan 1: ringkasan tipe aktif, runner-up, konflik Best-Fit, confidence
│   ├── facets-composer.ts        # Lapisan 2: narasi 4 dikotomi, 20 faset kontras, 12 indeks perilaku tambahan, & jembatan Big Five
│   ├── functions-stress-composer.ts # Lapisan 3: hybrid 8 fungsi, anomali stack, & peta In the Grip
│   ├── practical-composer.ts     # Lapisan 4: 3 pilar kehidupan (karier, pertumbuhan & energi, hubungan & risiko), Zig-Zag, Spin, + Evidence Trace
│   ├── calibration-engine.ts     # Analisis penyebab algoritmik untuk feedback "Kurang pas" / "Sebagian"
│   └── index.ts                  # Public API: synthesizeProfile() & explainCalibrationFeedback()
└── data/narratives/
    ├── facet-fragments.json      # Fragmen narasi orisinal per 20 faset (kiri, kanan, seimbang, kontras)
    ├── function-stress-fragments.json # Fragmen 8 fungsi kognitif, peran arketipe, & pemicu/pemulihan stres
    └── practical-fragments.json  # Fragmen ciri-ciri, kelebihan, kelemahan + mitigasi, klaster karier & lingkungan kerja, serta rekomendasi terarah
tests/profile-synthesis/
├── composition-uniqueness.test.ts # Uji 2 profil sama-sama INTJ beda faset menghasilkan narasi berbeda
├── evidence-trace.test.ts        # Uji setiap blok utama punya ≥ 2 bukti nyata pengguna
└── calibration-engine.test.ts    # Uji hipotesis algoritmik untuk feedback "Kurang pas" & Runner-Up
```

---

## 5. Kontrak Tipe & Mekanisme Komposisi

```typescript
import type { AssessmentResult, EvidenceEntry, EvidenceTargetKey } from '../scoring-engine/types';

export type ValidationStatus = 'EXACT_MATCH' | 'PARTIAL_CONTEXTUAL' | 'NOT_FITTING';

export interface SectionCalibration {
  sectionId: EvidenceTargetKey;   // Selaras persis dgn key evidenceByTarget di AssessmentResult
  status: ValidationStatus;
  userNote?: string;
  updatedAt: number;
}

export type EpistemicLevel = 'EMPIRICAL_MEASURED' | 'THEORETICAL_REFLECTIVE';

export interface ProfileBlock {
  sectionId: EvidenceTargetKey;
  layer: 1 | 2 | 3 | 4;
  epistemicLevel: EpistemicLevel;
  epistemicNote: string;          // Memisahkan kekuatan bukti spektrum empiris vs kerangka reflektif
  title: string;
  summary: string;                // Tampil pertama (progressive disclosure)
  details: readonly string[];     // Paragraf komposisional tambahan
  highlights: readonly string[];  // Poin kontras / keunikan pola jawaban user
  evidence: readonly EvidenceEntry[]; // 2–4 jawaban nyata pendorong kesimpulan
}

export interface CalibrationInsight {
  sectionId: EvidenceTargetKey;
  hypotheses: readonly string[];  // Mis. "Faset TF_F2 & TF_F4 seimbang (52%/48%)"
  suggestedRunnerUpType: string | null;
  runnerUpComparisonHint: string | null;
}

export interface WeaknessMitigation {
  weakness: string;               // Pola kelemahan / titik buta spesifik profil user
  whyItHappens: string;           // Kaitan dengan fungsi kurang terlatih / faset / stres
  howToOvercome: readonly string[]; // Langkah konkret & realistis untuk mengatasinya
}

export interface CareerFitItem {
  field: string;                  // Klaster bidang/peran, mis. "Arsitektur Sistem & Riset Strategis"
  exampleRoles: readonly string[];
  fitRationale: string;           // Alasan kecocokan berdasarkan fungsi & faset user
  thrivingEnvironment: string;    // Lingkungan kerja yang mendukung
  drainingEnvironment: string;    // Lingkungan kerja yang menguras energi
}

export interface RecommendationGroup {
  category: 'SELF_GROWTH' | 'COMMUNICATION_RELATIONS' | 'WORK_LEARNING' | 'STRESS_RECOVERY';
  title: string;
  actions: readonly string[];
}

export interface TemperamentLens {
  code: 'SP' | 'SJ' | 'NF' | 'NT';
  label: string;                  // Mis. "Rational (NT) — Arsitek Strategis"
  summary: string;
  separationNote: string;         // Penegasan Keirsey: lensa perilaku terpisah dari stack fungsi Jung/Myers
}

export interface StressDynamicsDetail {
  stageLabel: string;
  dominantOverdonePattern: string; // Stres tahap moderat: fungsi dominan terlalu dipaksakan
  inTheGripTriggers: readonly string[];
  inTheGripManifestations: readonly string[];
  universalGripSigns: readonly string[]; // 3 tanda Quenk: tunnel vision, loss of humor, all-or-none
  burnoutWarning: string | null;   // Sinyal risiko Garden burnout reversal
  recoveryPathSteps: readonly string[]; // Tertiary -> Auxiliary -> Dominant
  stressDos: readonly string[];
  stressDonts: readonly string[];
}

export type TraitDerivationBasis = 'EMPIRICAL_IPIP_DERIVED' | 'INDICATIVE_MBTI_ESTIMATE';

export interface DerivedBehavioralTrait {
  id: string;                     // Mis. "perfectionism", "ambition", "resilience", "empathy_altruism"
  label: string;                  // 12 sifat perilaku praktis berbahasa Indonesia
  score0To100: number;            // Indeks pribadi 0–100 (jujur tanpa klaim norma populasi fiktif)
  basis: TraitDerivationBasis;    // Mode Mendalam (faset IPIP-NEO) vs estimasi faset MBTI/fungsi
  sourceExplanation: string;      // Penjelasan faset penyusun skor ini
  practicalNote: string;          // Implikasi keseharian singkat bagi profil pengguna
}

export interface CareerPillar {
  workStrengths: readonly string[];
  workWeaknessesWithMitigation: readonly WeaknessMitigation[];
  preferredWorkStyles: readonly string[]; // 4–6 gaya kerja yang memaksimalkan potensi alami
}

export interface GrowthEnergyPillar {
  growthStrengths: readonly string[];
  growthWeaknessesWithMitigation: readonly WeaknessMitigation[];
  energyGivers: readonly string[];      // Pendorong energi (apa yang mengisi ulang daya diri)
  energyDrainers: readonly string[];    // Penguras energi (pola yang perlu diwaspadai)
}

export interface RelationshipPillar {
  relationStrengths: readonly string[];
  relationWeaknessesWithMitigation: readonly WeaknessMitigation[];
  relationshipSuperpowers: readonly string[]; // Kekuatan khas saat terhubung secara tulus
  relationshipRisks: readonly WeaknessMitigation[]; // Risiko kebiasaan relasi + langkah mengatasinya
}

export interface PracticalProfileDetails {
  characteristics: readonly string[];
  strengths: readonly string[];
  weaknessesWithMitigation: readonly WeaknessMitigation[];
  suitableCareers: readonly CareerFitItem[];
  careerNonLimitingNote: string;  // Penegasan setiap tipe bisa sukses lintas bidang dengan adaptasi
  workEnergizersVsStressors: { energizers: readonly string[]; stressors: readonly string[] };
  zigZagDecisionSteps: readonly { step: 'S' | 'N' | 'T' | 'F'; prompt: string }[];
  spinDevelopment: { withTheSpin: string; againstTheSpin: string; nicheSuggestion: string };
  recommendations: readonly RecommendationGroup[];
  lifePillars: {
    career: CareerPillar;
    growth: GrowthEnergyPillar;
    relationships: RelationshipPillar;
  };
}

export interface SynthesizedProfile {
  activeType: string;
  reportedType: string;
  runnerUpType: string | null;
  hasBestFitConflict: boolean;
  headline: string;               // Dirakit dinamis dari tipe aktif + faset paling khas
  reflectiveQuote: { text: string; attribution: string } | null; // Kutipan pembuka opsional bernada reflektif
  moodContextNotice: string | null;
  validityNotices: readonly string[];
  temperamentLens: TemperamentLens;
  behavioralTraits: readonly DerivedBehavioralTrait[]; // 12 indeks perilaku tambahan (100% terbuka)
  stressDynamics: StressDynamicsDetail;
  blocks: readonly ProfileBlock[];
  practical: PracticalProfileDetails;
}
```

### Alur Komposisi & Siklus Kalibrasi 7 Sinyal
```mermaid
flowchart TD
    Res["AssessmentResult + Taxonomy KB + Narratives JSON"] --> L1["summary-composer.ts: Lapisan 1 (Active vs Reported, Runner-Up, Quote, Confidence)"]
    Res --> L2["facets-composer.ts: Lapisan 2 (Spektrum, 20 Faset Kontras, 12 Indeks Perilaku, Lensa Keirsey, Big Five)"]
    Res --> L3["functions-stress-composer.ts: Lapisan 3 (8 Fungsi Badge Teoritis + Stres 2-Tahap & Burnout)"]
    Res --> L4["practical-composer.ts: Lapisan 4 (3 Pilar Kehidupan + Mitigasi, 8-10 Karier, Zig-Zag S-N-T-F, Spin)"]

    L1 --> Bundle["SynthesizedProfile (Setiap Blok Wajib >= 2 EvidenceTrace & epistemicLevel)"]
    L2 --> Bundle
    L3 --> Bundle
    L4 --> Bundle

    Bundle --> Feedback{"Validasi User per sectionId"}
    Feedback -- "Kurang Pas / Sebagian" --> Eval["calibration-engine.ts: Cek 7 Sinyal (SLIGHT/SE, Faset Kontras, workSocialDivergence, WORK_MASKED, Mood Stres, Acquiescence, Runner-Up)"]
    Eval --> Insight["CalibrationInsight (Hipotesis Spesifik + Perbandingan Runner-Up)"]
```

### Aturan Komposisi Dinamis (Anti-Template Kaku)
1. **Diferensiasi Berbasis Faset:** Untuk setiap dikotomi, narasi menggabungkan: (a) kekuatan preferensi (`SLIGHT` s.d. `VERY_CLEAR` beserta pita $\pm\text{SE}$), (b) 2 faset terkuat pendukung kutub utama, dan (c) seluruh faset yang `isContrastingWithDichotomy` sebagai sorotan **keunikan personal**.
2. **Penanganan Konflik *Best-Fit*:** Jika `hasBestFitConflict === true`, blok ringkasan secara eksplisit memisahkan *"Tipe Pilihan Best-Fit (`activeType`)"* dan *"Kecenderungan Jawaban Kuesioner (`reportedType`)"*, serta menjelaskan dimensi mana yang memicu perbedaan.
3. **Konteks Stres (*In the Grip*) & Mode Ringkas (`QUICK`):** Jika `moodContext === 'HIGH_STRESS'` atau `stressGripRisk === 'ELEVATED'`, `moodContextNotice` muncul di Lapisan 1 dan Lapisan 3 menyoroti fungsi inferior yang berpotensi memengaruhi pola jawaban. Pada Mode `QUICK` (`bigFive === null` dan jumlah jawaban 36), `synthesizeProfile()` tetap merakit 4 lapisan lengkap dengan lencana keterbatasan presisi pada faset `isUndetermined` dan `spinDevelopment` diturunkan dari profil MBTI + faset + fungsi kognitif (diperkaya OCEAN hanya saat Mode Mendalam).
4. **Penurunan 12 Indeks Perilaku Tambahan (`DerivedBehavioralTrait`):** `facets-composer.ts` menghitung tepat **12 indeks perilaku praktis** (*Perfeksionisme, Ambisi & Dorongan Capaian, Ketahanan Stres, Kepercayaan Diri, Kegigihan, Rasa Kendali, Motivasi Diri, Keinginan Memimpin, Keaslian Diri, Kesetiaan, Empati & Altruisme, Kecerdasan Emosional*). Pada Mode `DEEP_HYBRID` (`bigFive !== null`), skor diturunkan langsung dari faset IPIP-NEO-120 terkait (`basis: 'EMPIRICAL_IPIP_DERIVED'`); pada Mode `QUICK` / `ADAPTIVE_STANDARD`, diturunkan dari kombinasi 20 faset MBTI & fungsi kognitif (`basis: 'INDICATIVE_MBTI_ESTIMATE'`) tanpa mengklaim norma/kurva populasi eksternal yang belum tervalidasi.
5. **Pengorganisasian 3 Pilar Kehidupan Terstruktur (`lifePillars`):** `practical-composer.ts` menata keluaran Lapisan 4 secara terbuka penuh (tanpa satu pun bagian terkunci) ke dalam pilar **Karier & Gaya Kerja** (`suitableCareers` hingga 8–10 klaster relevan + `preferredWorkStyles`), **Pertumbuhan Pribadi & Energi** (`energyGivers` vs `energyDrainers`, *Zig-Zag*, *With/Against the Spin*), dan **Hubungan & Komunikasi** (`relationshipSuperpowers` + `relationshipRisks` yang selalu dipasangkan dengan langkah mitigasinya).
6. **Mesin Penjelasan Kalibrasi (`explainCalibrationFeedback`):** Saat `status === 'NOT_FITTING'` atau `'PARTIAL_CONTEXTUAL'`, mesin memetakan `sectionId` (`'dichotomy:*'` memakai dikotomi terkait; `'functions:hybrid'` / `'stress:grip'` memakai dominan+inferior & fungsi kontras; `'summary:overview'` / `'facets:overview'` / `'temperament:keirsey'` / `'practical:profile'` memakai dikotomi ber-`SE` tertinggi; `'bigfive:summary'` memakai domain IPIP + bridge) dan mengevaluasi **7 sinyal objektif** langsung dari `AssessmentResult` secara berurutan:
   - Apakah dimensi terkait berstatus `SLIGHT` atau $\text{SE}(\hat{\theta}) > 0.40$?
   - Apakah terdapat faset kontras (`contrastStrength !== 'NONE'`) atau faset di rentang `40–60` pada bagian tersebut?
   - Apakah `result.workSocialDivergence === true` (kontras jawaban konteks `WORK` vs `SOCIAL`/`GENERAL`)?
   - Apakah `result.roleMasking === 'WORK_MASKED'` (*falsification of type*)?
   - Apakah `result.moodContext !== 'NORMAL'`?
   - Apakah `result.validity.acquiescenceRatio > 0.75` atau *Validity Guard* lain menyala (memengaruhi IPIP A/E atau skala 6-poin)?
   - Apakah `runnerUpType` memiliki kecocokan lebih tinggi pada aspek yang ditandai (sertakan ringkasan perbandingannya)?

---

## 6. Testing Strategy

1. **Uji Keunikan Komposisi (`composition-uniqueness.test.ts`):** Buat 2 objek `AssessmentResult` dengan `activeType === 'INTJ'` identik, tetapi berbeda pada 2 sub-faset (`EI_F2`, `JP_F4`) dan skor fungsi langsung; pastikan narasi Lapisan 2, `behavioralTraits` (12 indeks perilaku), Lapisan 3, `practical` (termasuk ke-3 pilar `lifePillars`, kelemahan + mitigasi, kecocokan karier, *Zig-Zag*, *With/Against the Spin*, rekomendasi), dan `headline` berbeda secara substantif, serta `temperamentLens` memiliki `separationNote` eksplisit.
2. **Uji *Evidence Trace* & Epistemik (`evidence-trace.test.ts`):** Setiap `ProfileBlock` utama (4 dikotomi, fungsi kognitif, profil praktis) wajib menyertakan minimal **2 entri `evidence`** yang berasal dari jawaban aktual pengguna dan `epistemicLevel` yang valid (`'THEORETICAL_REFLECTIVE'` untuk blok fungsi/arketipe, `'EMPIRICAL_MEASURED'` untuk dikotomi/faset/IPIP); setiap entri `weaknessesWithMitigation` maupun `relationshipRisks` wajib memiliki ≥ 1 langkah `howToOvercome`, `suitableCareers` wajib menyertakan `fitRationale` + `careerNonLimitingNote`, `behavioralTraits` tepat berjumlah 12 dengan `basis` jujur sesuai ada-tidaknya `bigFive`, dan `zigZagDecisionSteps` tepat berurutan `S → N → T → F`.
3. **Uji Mesin Kalibrasi (`calibration-engine.test.ts`):** Menandai bagian berstatus `SLIGHT` / `HIGH_STRESS` / `WORK_MASKED` / `acquiescence` tinggi / faset kontras sebagai `NOT_FITTING` menghasilkan `hypotheses.length >= 1` yang relevan dan menyertakan `suggestedRunnerUpType` bila tersedia.
4. **Uji Performa:** `synthesizeProfile()` selesai dalam **< 15 ms** (sehingga total `scoring-engine` + `profile-synthesis` nyaman di bawah batas PRD **< 50 ms**).

---

## 7. Boundaries

- **Always Do:** Gunakan bahasa Bahasa Indonesia yang empatik, objektif, dan non-deterministik (*"cenderung"*, *"berdasarkan jawabanmu"*—bukan ramalan mutlak); jaga 100% murni tanpa panggilan jaringan.
- **Ask First:** Menambah layer laporan baru di luar 4 lapisan PRD atau mengintegrasikan teks berbasis LLM.
- **Never Do:** Menggunakan teks blok statis 16 tipe yang mengabaikan faset dan *evidence*; menyalin narasi berhak cipta dari buku rujukan; menghakimi suatu tipe lebih baik/buruk dari tipe lain.

---

## 8. Success Criteria

- [ ] Seluruh 3 suite uji di `tests/profile-synthesis/` lulus 100%.
- [ ] Seluruh 3 file `src/data/narratives/*.json` valid, orisinal, dan mencakup seluruh 20 faset, 8 fungsi kognitif, 8 pola *in the grip*, serta pemetaan ciri-ciri, kelebihan, kelemahan + cara mengatasi, klaster karier, dan rekomendasi terarah.
- [ ] `synthesizeProfile()` + `explainCalibrationFeedback()` bebas error untuk semua 3 mode tes (`QUICK`, `ADAPTIVE_STANDARD`, `DEEP_HYBRID`), termasuk saat `bigFive === null`.
- [ ] Waktu eksekusi gabungan `scoreAssessment()` + `synthesizeProfile()` < 50 ms.

---

## 9. Open Questions

- Tidak ada; nada bahasa narasi ditetapkan **hangat, jernih, reflektif, dan langsung ke poin** (bukan bahasa akademis kaku maupun gaya horoskop).
