# Indeks Referensi Markdown (Hasil Konversi MinerU)

Seluruh **10 buku PDF** (total **4.660 halaman**) di direktori [`../references/`](../references/README.md) telah selesai dikonversi menjadi format Markdown menggunakan **MinerU 3.4.5** (`-b pipeline -l ch -f true -t true`).

Total waktu proses batch: **5.684,9 detik** (~94,7 menit), dieksekusi secara berurutan pada GPU lokal dengan proteksi memori (`MINERU_PROCESSING_WINDOW_SIZE=16`, `MINERU_VIRTUAL_VRAM_SIZE=3`).

---

## 1. Daftar 10 Buku Hasil Konversi Markdown

| # | Judul Buku | Penulis | Halaman PDF | Metode MinerU | File Markdown | Ukuran (.md) | Jumlah Baris |
|---|---|---|---:|---|---|---:|---:|
| 1 | ***Gifts Differing: Understanding Personality Type*** | Isabel Briggs Myers & Peter B. Myers | 257 | `ocr` | [`01-gifts-differing/ocr/01-gifts-differing.md`](01-gifts-differing/ocr/01-gifts-differing.md) | 479.321 byte | 2.631 |
| 2 | ***MBTI Manual: A Guide to the Development and Use of the Myers-Briggs Type Indicator*** (Ed. 3, 1998) | Isabel Briggs Myers, Mary H. McCaulley, Naomi L. Quenk, Allen L. Hammer | 444 | `auto` | [`02-mbti-manual-ed3/auto/02-mbti-manual-ed3.md`](02-mbti-manual-ed3/auto/02-mbti-manual-ed3.md) | 2.085.573 byte | 13.075 |
| 3 | ***Psychological Types: Or, the Psychology of Individuation*** (1923) | Carl Gustav Jung (terj. H.G. Baynes) | 686 | `auto` | [`03-jung-psychological-types-1923/auto/03-jung-psychological-types-1923.md`](03-jung-psychological-types-1923/auto/03-jung-psychological-types-1923.md) | 1.279.167 byte | 6.985 |
| 4 | ***Was That Really Me?: How Everyday Stress Brings Out Our Hidden Personality*** | Naomi L. Quenk | 369 | `auto` | [`04-quenk-was-that-really-me/auto/04-quenk-was-that-really-me.md`](04-quenk-was-that-really-me/auto/04-quenk-was-that-really-me.md) | 771.200 byte | 4.566 |
| 5 | ***Energies and Patterns in Psychological Type*** | John Beebe | 310 | `auto` | [`05-beebe-energies-and-patterns/auto/05-beebe-energies-and-patterns.md`](05-beebe-energies-and-patterns/auto/05-beebe-energies-and-patterns.md) | 678.528 byte | 3.697 |
| 6 | ***Please Understand Me II*** | David Keirsey | 358 | `auto` | [`06-keirsey-please-understand-me-ii/auto/06-keirsey-please-understand-me-ii.md`](06-keirsey-please-understand-me-ii/auto/06-keirsey-please-understand-me-ii.md) | 1.006.050 byte | 4.564 |
| 7 | ***Type Talk: The 16 Personality Types That Determine How We Live, Love, and Work*** | Otto Kroeger & Janet M. Thuesen | 316 | `auto` | [`07-kroeger-type-talk/auto/07-kroeger-type-talk.md`](07-kroeger-type-talk/auto/07-kroeger-type-talk.md) | 573.352 byte | 3.663 |
| 8 | ***Personality Psychology: Domains of Knowledge About Human Nature*** (Ed. 8) | Randy J. Larsen & David M. Buss | 769 | `auto` | [`08-larsen-buss-personality-psychology-ed8/auto/08-larsen-buss-personality-psychology-ed8.md`](08-larsen-buss-personality-psychology-ed8/auto/08-larsen-buss-personality-psychology-ed8.md) | 2.913.423 byte | 25.383 |
| 9 | ***Personality: What Makes You the Way You Are*** | Daniel Nettle | 396 | `auto` | [`09-nettle-personality/auto/09-nettle-personality.md`](09-nettle-personality/auto/09-nettle-personality.md) | 448.187 byte | 4.164 |
| 10 | ***Psychology 2e*** (OpenStax) | OpenStax (Rice University) | 755 | `auto` | [`10-openstax-psychology-2e/auto/10-openstax-psychology-2e.md`](10-openstax-psychology-2e/auto/10-openstax-psychology-2e.md) | 2.344.086 byte | 18.755 |

> Setiap subfolder buku di atas juga menyimpan gambar ekstrak (`images/`), daftar konten terstruktur (`*_content_list.json`), dan PDF pratinjau layout bawaan MinerU. Folder [`_inputs/`](_inputs/) berisi NTFS *hardlink* (0 byte ruang ekstra) menuju berkas PDF asli di `../references/`.

---

## 2. Referensi Non-PDF (Sudah Terstruktur — Tidak Perlu Dikonversi MinerU)

- **IPIP-NEO-120 & IPIP-NEO-300 (Big Five *Public Domain* Items, Bahasa Indonesia & Inggris):**
  - [`../references/ipip-neo/ipip-neo-120-id-questions.json`](../references/ipip-neo/ipip-neo-120-id-questions.json) (120 soal Bahasa Indonesia dengan `domain`, `facet`, dan `keyed`)
  - [`../references/ipip-neo/ipip-neo-120-id-choices.js`](../references/ipip-neo/ipip-neo-120-id-choices.js) (skala Likert 5 poin Bahasa Indonesia)
  - [`../references/ipip-neo/ipip-neo-120-en-questions.json`](../references/ipip-neo/ipip-neo-120-en-questions.json) & [`../references/ipip-neo/ipip-neo-120-en-choices.js`](../references/ipip-neo/ipip-neo-120-en-choices.js)
  - [`../references/ipip-neo/ipip-neo-300-en-questions.json`](../references/ipip-neo/ipip-neo-300-en-questions.json) (300 soal Bahasa Inggris; belum disertai file kunci pemetaan domain/faset)
  - [`../references/ipip-neo/ipip-neo-120-en-result-template.json`](../references/ipip-neo/ipip-neo-120-en-result-template.json) (contoh struktur hasil berjenjang domain & faset)
- **OEJTS (*Open Extended Jungian Type Scales*, CC BY-NC-SA 4.0):**
  - [`../references/oejts-jungian/oejts-development.html`](../references/oejts-jungian/oejts-development.html) (dokumentasi metodologi empiris 25.568 partisipan + tabel Appendix A item bipolar 4 dikotomi)
