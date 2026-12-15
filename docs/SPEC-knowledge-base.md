# SPEC — Modul `knowledge-base`

- **Module ID:** `knowledge-base`
- **Referensi PRD:** [`PRD.md`](PRD.md) (`v1.3`)
- **Bergantung Pada:** `—` *(Modul Fondasi — Tahap 1 Urutan Pembangunan)*
- **Dikonsumsi Oleh:** `question-bank`, `profile-synthesis`
- **Status:** Selesai & Terverifikasi (Basis `v1.3`) — Siap Dipakai Modul Hilir

---

## 1. Objective

Membangun korpus pengetahuan psikologi dan psikometri yang terstruktur, terverifikasi sitasinya, dan **100% bebas pelanggaran hak cipta** dari seluruh 10 buku Markdown di [`../references-md/INDEX.md`](../references-md/INDEX.md) ditambah dataset terbuka [`../references/ipip-neo/`](../references/ipip-neo/) dan [`../references/oejts-jungian/oejts-development.html`](../references/oejts-jungian/oejts-development.html).

Modul ini memastikan seluruh konstruk aplikasi (4 dikotomi, 20 sub-faset, 8 fungsi kognitif + arketipe, pola stres *in the grip*, 4 temperamen, skenario perilaku, dan korelasi Big Five) diturunkan secara faktual dari literatur rujukan—bukan dari hafalan umum atau stereotip internet.

---

## 2. Format & Konvensi Sumber

- **Format Dokumen Sintesis:** Markdown terstruktur (`.md`) untuk rujukan manusia dan JSON tervalidasi (`.json`) untuk taksonomi mesin yang dibaca oleh modul hilir.
- **Bahasa:** Bahasa Indonesia untuk penjelasan & definisi operasional, dengan mempertahankan istilah psikologi baku dalam tanda kurung (mis. *Extraverted Intuition (Ne)*, *Preference Clarity Index*).
- **Sitasi Wajib:** Setiap definisi konstruk, tabel faset, atau aturan psikometri mencantumkan sumber file dan rentang baris (`<slug>.md#Lxxx-Lyyy`).

---

## 3. Commands

Validasi kelengkapan berkas, validitas JSON, dan audit kepatuhan hak cipta dijalankan dari root proyek (`e:\Project\MBTI`):

```powershell
# Validasi seluruh berkas JSON taksonomi di docs/knowledge-base/
python -c "import glob, json; [json.load(open(p, encoding='utf-8')) for p in sorted(glob.glob('docs/knowledge-base/**/*.json', recursive=True))]; print('ALL KB JSON VALID')"

# Verifikasi seluruh 10 buku rujukan tercantum dalam ringkasan sumber
Get-ChildItem docs\knowledge-base\sources -Filter '*.md' | Measure-Object | Select-Object Count
```

---

## 4. Project Structure

```text
docs/knowledge-base/
├── INDEX.md                           # Peta lintas-topik & status cakupan 10 buku + OEJTS + IPIP
├── sources/                           # Ringkasan ekstraksi per buku (1 file per sumber utama)
│   ├── 01-gifts-differing.md          # Myers & Myers: 4 dikotomi, dinamika tipe, perkembangan
│   ├── 02-mbti-manual-ed3.md          # Myers dkk.: 20 faset Step II, IRT, PCI, Best-Fit, DIF
│   ├── 03-jung-psychological-types.md # C.G. Jung: definisi asli 8 fungsi & sikap E/I
│   ├── 04-quenk-was-that-really-me.md # Quenk: fungsi inferior, pemicu stres, "in the grip"
│   ├── 05-beebe-energies-patterns.md  # Beebe: model 8 fungsi & 8 posisi arketipe (+ shadow)
│   ├── 06-keirsey-temperaments.md     # Keirsey: 4 temperamen & indikator perilaku teramati
│   ├── 07-kroeger-type-talk.md        # Kroeger & Thuesen: skenario kerja, komunikasi, relasi
│   ├── 08-larsen-buss-psychometrics.md# Larsen & Buss: reliabilitas, response sets, agregasi, Fleeson
│   ├── 09-nettle-big-five.md          # Nettle: spektrum OCEAN & trade-off evolusioner trait
│   ├── 10-openstax-personality.md     # OpenStax: ringkasan bab kepribadian & asesmen ilmiah
│   └── 11-open-datasets-notes.md      # Analisis struktur IPIP-NEO-120/300 & Appendix A OEJTS
└── taxonomy/                          # Taksonomi siap-pakai bagi question-bank & profile-synthesis
    ├── facets-20.json                 # Definisi operasional 4 dikotomi × 5 sub-faset = 20 faset
    ├── cognitive-functions-8.json     # 8 fungsi kognitif, 8 posisi arketipe, & stack 16 tipe
    ├── stress-grip-map.json           # Pemicu stres, gejala in-the-grip, & pola pemulihan per inferior
    ├── career-growth-map.json         # Peta ciri khas, kelebihan, kelemahan + mitigasi, bidang karier & lingkungan kerja, & rekomendasi (dari MBTI Manual, Gifts Differing, Keirsey, Type Talk)
    ├── mbti-bigfive-bridge.json       # Peta korelasi empiris 4 dikotomi ↔ 5 domain & 30 faset OCEAN
    └── item-writing-rubric.md         # Kaidah penulisan soal orisinal anti-bias & anti-plagiasi
```

---

## 5. Data Style & Kontrak Taksonomi

Contoh kontrak pada `docs/knowledge-base/taxonomy/facets-20.json`:

```json
{
  "schemaVersion": 1,
  "dichotomies": [
    {
      "code": "EI",
      "leftPole": { "code": "E", "label": "Extraversion" },
      "rightPole": { "code": "I", "label": "Introversion" },
      "facets": [
        {
          "id": "EI_F1",
          "leftLabel": "Inisiatif Sosial",
          "rightLabel": "Reseptif Sosial",
          "operationalContrast": "Cenderung membuka percakapan dengan orang baru vs nyaman menunggu interaksi terbuka lebih dulu.",
          "behavioralIndicators": {
            "left": ["Memulai obrolan di forum baru tanpa menunggu diperkenalkan"],
            "right": ["Mengamati suasana ruangan dulu sebelum bergabung ke percakapan"]
          },
          "citations": [
            "02-mbti-manual-ed3.md#L4197-L4203",
            "01-gifts-differing.md#L120-L165"
          ]
        }
      ]
    }
  ]
}
```

Konvensi tanda sumbu (terkunci untuk seluruh modul hilir):
- `EI`: `E` (kiri, $\theta < 0$) ↔ `I` (kanan, $\theta > 0$)
- `SN`: `S` (kiri, $\theta < 0$) ↔ `N` (kanan, $\theta > 0$)
- `TF`: `T` (kiri, $\theta < 0$) ↔ `F` (kanan, $\theta > 0$)
- `JP`: `J` (kiri, $\theta < 0$) ↔ `P` (kanan, $\theta > 0$)

---

## 6. Verification Strategy

1. **Audit Cakupan Sumber:** Seluruh 10 buku Markdown + catatan IPIP-NEO & OEJTS memiliki file ringkasan di `docs/knowledge-base/sources/` (total 11 file) dengan sitasi baris aktual yang dapat dibuka langsung.
2. **Audit Kelengkapan Taksonomi:**
   - `facets-20.json` tepat memuat **4 dikotomi × 5 faset = 20 faset** unik dengan `id` `EI_F1..EI_F5`, `SN_F1..SN_F5`, `TF_F1..TF_F5`, `JP_F1..JP_F5`.
   - `cognitive-functions-8.json` tepat memuat **8 fungsi** (`Ni, Ne, Si, Se, Ti, Te, Fi, Fe`), **8 posisi arketipe Beebe**, dan **pemetaan *stack* 16 tipe**.
   - `stress-grip-map.json` mencakup seluruh **8 fungsi inferior** beserta pemicu, gejala perilaku saat tertekan, dan pola kontras terhadap kondisi normal.
   - `career-growth-map.json` mencakup pemetaan berbasis fungsi kognitif, temperamen, dan faset untuk **ciri-ciri khas, kelebihan, kelemahan + langkah mengatasinya, klaster pekerjaan & lingkungan kerja yang selaras (non-deterministik), serta rekomendasi pengembangan diri**.
3. **Audit Hak Cipta & Orisinalitas:** Tidak ada satu pun butir soal resmi MBTI® atau paragraf panjang yang disalin mentah dari buku berhak cipta—seluruh teks berupa sintesis konseptual & definisi operasional orisinal berbahasa Indonesia.

---

## 7. Boundaries

- **Always Do:** Verifikasi setiap sitasi terhadap file aktual di `references-md/`; pertahankan konvensi tanda sumbu `E(-)/I(+)`, `S(-)/N(+)`, `T(-)/F(+)`, `J(-)/P(+)`; pisahkan fakta empiris (mis. korelasi Big Five & IRT) dari kerangka konseptual (mis. arketipe Beebe).
- **Ask First:** Menambah kerangka teori baru di luar 10 buku + OEJTS + IPIP-NEO (mis. Enneagram atau HEXACO).
- **Never Do:** Menyalin mentah butir pertanyaan berhak cipta MBTI®; mengutip nomor baris atau angka statistik tanpa membaca berkas sumbernya; mengubah/menghapus berkas di `references/` atau `references-md/`.

---

## 8. Success Criteria

- [x] 11 berkas ringkasan sumber di `docs/knowledge-base/sources/` selesai dibuat dan seluruh sitasi baris valid (`INDEX.md` terhubung).
- [x] 5 berkas JSON taksonomi valid saat di-parse dan memenuhi jumlah entitas (20 faset, 8 fungsi + 16 *stack*, 8 profil *in-the-grip*, peta karier/kelebihan/kelemahan + mitigasi & rekomendasi, serta jembatan 4 dikotomi ↔ 5 domain OCEAN).
- [x] `item-writing-rubric.md` menetapkan aturan konkret anti-*framing*, anti-*social desirability*, anti-*acquiescence*, anti-*cross-loading* S–N, dan pembeda titik tengah ($\theta \approx 0$).
- [x] 0 kutipan butir soal resmi MBTI® ditemukan pada seluruh direktori `docs/knowledge-base/`.

---

## 9. Open Questions

- Tidak ada keputusan produk terbuka; seluruh korpus 10 buku + OEJTS + IPIP-NEO telah selesai diekstrak dan diverifikasi ke `docs/knowledge-base/` sebagai dasar implementasi Modul 2 (`question-bank`) dan modul-modul berikutnya.
