# Ringkasan Sumber: Dataset Terbuka Psikometri (OEJTS & IPIP-NEO)

> **Target Output:** `docs/knowledge-base/sources/11-open-datasets-notes.md`  
> **Sumber Ekstraksi:**
> - `references/oejts-jungian/oejts-development.html` (`L1–L120`, `L2225–L2241`) & ekstrak lengkap `oejts_full.txt` (`L1–L303`)
> - `ipip_neo_120_id_en.txt` (`L1–L120`, kompilasi `references/ipip-neo/ipip-neo-120-id-questions.json` & `ipip-neo-120-en-questions.json`)
> - `references/ipip-neo/ipip-neo-120-id-choices.js`, `ipip-neo-120-en-choices.js`, `ipip-neo-120-en-result-template.json`
> - `ipip_neo_300_en.txt` (`L1–L300`, dari `references/ipip-neo/ipip-neo-300-en-questions.json`)
> - `references/ipip-neo/LICENSE-alheimsins.txt`, `references/ipip-neo/LICENSE-five-factor-e.txt`, `references/README.md`

---

## 1. Gambaran Umum Koleksi & Status Lisensi

| Koleksi | Pembuat / Repositori Sumber | Ukuran Item | Status Lisensi | Implikasi Penggunaan Aplikasi |
|---|---|---|---|---|
| **OEJTS** (*Open Extended Jungian Type Scales*) | Open-Source Psychometrics Project (`openpsychometrics.org`) | 278 item awal (298 baris *screening* di Appendix A) → 48 item final | **CC BY-NC-SA 4.0** (*Attribution-NonCommercial-ShareAlike*) `(@oejts-development.html L2229-L2234; @oejts_full.txt L302-L303)` | **Hanya rujukan riset/analisis non-komersial.** Klausa *NonCommercial (NC)* dan *ShareAlike (SA)* melarang pemakaian langsung item OEJTS pada produk komersial; item aplikasi harus ditulis ulang secara independen dengan mengacu pada pelajaran empirisnya. |
| **IPIP-NEO-120 (ID & EN)** | Item IPIP (Johnson, 2014); repositori `Alheimsins/b5-johnson-120-ipip-neo-pi-r` | 120 item (5 domain × 6 faset × 4 item) | Item IPIP: **Public Domain**; kode & skoring JSON: **MIT License** (© 2017 Geir Gåsodden) `(@LICENSE-alheimsins.txt L1-L21)` | **Aman untuk penggunaan komersial maupun terbuka** dengan menyertakan pemberitahuan lisensi MIT. Namun versi terjemahan Indonesia wajib direvisi terlebih dahulu (lihat Bagian 4). |
| **IPIP-NEO-300 (EN)** | Item IPIP; repositori `NeuroQuestAi/five-factor-e` | 300 item EN (tanpa file kunci pemetaan lokal) + template output JSON | Item IPIP: **Public Domain**; struktur JSON repositori: **MIT License** (© 2022–2025 NeuroQuest AI) `(@LICENSE-five-factor-e.txt L1-L21)` | **Aman untuk penggunaan komersial**, tetapi belum dapat diskor langsung dari berkas lokal karena atribut `domain`, `facet`, dan `keyed` (`plus`/`minus`) tidak disertakan di `ipip-neo-300-en-questions.json`. |

---

## 2. Metodologi & Analisis Empiris OEJTS (*Open Extended Jungian Type Scales*)

### 2.1 Metodologi Pengembangan & Penyaringan Item (`oejts-development.html L46-L115`)
1. **Latar Belakang & Kritik atas Tes MBTI Lain:** Pengembang OEJTS menyoroti bahwa mayoritas tes tipologi di internet tidak mendokumentasikan cara pengembangannya, sementara meniru MBTI secara langsung terkendala biaya administrasi MBTI yang mahal dan berisiko mewarisi kelemahan reliabilitas tes ulang (*test-retest reliability*) MBTI `(@L92-L93)`.
2. **Kegagalan *Crowdsourcing* Awal (`n = 2.230`):** Pada tahap awal, survei dipasang di akhir situs tes untuk meminta responden berpengalaman menyumbangkan masing-masing 4 item (`crowdsourced-items.txt`). Upaya ini dinilai **tidak membuahkan hasil** (*not a fruitful endeavour*) karena item sumbangan peserta cenderung terlalu gamblang (*extremely obvious*) atau keliru secara konsep—terutama pada dikotomi **S–N** dan **J–P** yang paling sering disalahpahami publik `(@L50, L99)`.
3. **Konstruksi Pool Item oleh Direktur Proyek:** Berdasarkan tinjauan literatur tipe psikologis, disusun kumpulan awal **278 item** `(@L50, L99)`. Dalam tabel Appendix A (`oejts_full.txt L4-L301`), tercatat **298 baris item** yang disaring karena sebagian pasangan item diuji dalam dua varian redaksi/pembalikan kutub (mis. `L52` vs `L258`, `L60` vs `L99`, `L72` vs `L293`) serta terdapat 1 entri cacat pemformatan HTML di `L120` (`notices a person' / s physical appearance first` akibat tag `<br/>` yang salah tempat di `oejts-development.html L948`).
4. **Format Item Bipolar 5 Poin:** Setiap item berbentuk **skala bipolar 5 poin** yang mempertentangkan dua pernyataan berlawanan di kedua kutub (contoh: `humble / arrogant`). Sasaran perancangannya adalah menghasilkan diferensiasi skor sebesar mungkin pada **satu dikotomi target saja** (*minimal cross-loading*) `(@L77, L86, L94)`.
5. **Protokol Pengumpulan Data & Kriteria Seleksi (`n = 25.568`):**
   - Versi interaktif menyajikan **40 item skor terbaik** ditambah **20 item eksperimental** `(@L101)`.
   - Total **25.568 partisipan** berpengalaman dilibatkan untuk mereduksi pool 278 item menjadi **48 item final** (**12 item per dikotomi**) `(@L50)`. *(Catatan: tautan `OEJTS1.2.pdf` pada dokumentasi asal mengembalikan HTTP 404 per `references/README.md`.)*
   - Dari seluruh responden, **57%** melaporkan tipe MBTI mereka, dan **49%** dari kelompok tersebut lolos saringan kualitas akhir karena memenuhi dua syarat: (a) mengaku **"confident"** atau **"very confident"** atas tipe yang dipilih sendiri (*self-typing*), dan (b) telah mempelajari tipe Myers-Briggs **minimal 2 jam** `(@L101, L113)`.
   - Setiap set item diuji hingga ukuran sampel minimum per kelompok mencapai sekitar **200 partisipan**, dan perbedaan rata-rata (*mean level difference*) dilaporkan pada skala 5 poin beserta interval kepercayaan 95% (`±`) pada atribut `title="n=..."` di HTML `(@L113)`.
6. **Ambang Klasifikasi Kekuatan Diskriminasi (`@L114`):**
   - **Sangat Kuat (`> 1.05`, arsir oranye):** pembeda utama kelas atas.
   - **Kuat (`> 0.70`, arsir salmon):** pembeda solid.
   - **Sedang (`> 0.35`, arsir merah muda / *pink*):** pembeda moderat.

### 2.2 Distribusi Empiris & Item Terkuat OEJTS per Dikotomi (`oejts_full.txt`)

Hasil kalkulasi terhadap 298 baris item di `oejts_full.txt` memperlihatkan ketimpangan daya diskriminasi yang tajam antar-dikotomi:

| Dikotomi | Maksimum *Mean Diff* | Item `> 1.05` (Oranye) | Item `> 0.70` (Salmon) | Item `> 0.35` (Pink) | Karakteristik Psikometrik Utama |
|---|---:|---:|---:|---:|---|
| **I–E** | `1.77E` | 18 | 49 | 132 | Paling mudah dibedakan; berfokus pada energi pesta/keramaian, kebutuhan waktu sendiri, bicara vs mendengar, dan ekspresivitas. |
| **F–T** | `1.67T` | 14 | 34 | 112 | Sangat kuat pada dikotomi emosi/empati vs logika/objektivitas/keadilan, namun cukup sering beririsan (*cross-load*) dengan I–E atau S–N. |
| **J–P** | `1.43P` | 5 | 28 | 90 | Jelas pada dimensi persiapan, ketepatan rencana, keteraturan fisik, dan menunda pekerjaan; terkadang berkorelasi dengan I–E/F–T. |
| **S–N** | `0.75N` | **0** | **6** *(7 jika `>= 0.70`)* | 61 | **Paling sulit diukur secara empiris**—tidak satu pun item menembus `1.05`. Item yang tampak "khas N" kerap ikut memuat tinggi pada **F–T** atau **J–P**. |

> **Catatan Pembacaan Notasi:** Huruf di belakang angka (mis. `1.77E` atau `1.41I`) menunjukkan arah tipe yang memperoleh skor rata-rata lebih tinggi ke arah kutub kanan skala 5 poin. Sebagai contoh, pada `gets worn out by parties; / gets fired up by parties -> 1.77E`, kelompok **E** bergeser `+1.77` poin menuju kutub kanan (`gets fired up by parties`).

#### A. Dikotomi I–E (*Introversion vs. Extraversion*) — Top Item

| Baris (`oejts_full.txt`) | Item Bipolar (Kutub Kiri / Kutub Kanan) | Skor I–E | S–N | F–T | J–P | Catatan Kemurnian (*Cross-Loading*) |
|---|---|---:|---:|---:|---:|---|
| `L157` | `gets worn out by parties; / gets fired up by parties` | **`1.77E`** | `0.20S` | `0.21F` | `0.35P` | **Terkuat & sangat bersih**; perbedaan tertinggi dari seluruh 298 baris. |
| `L187` | `needs time alone; / bored by time alone` | **`1.44E`** | `0.18S` | `0.18F` | `0.22P` | **Sangat bersih**; langsung mengukur kebutuhan *solitude* vs stimulasi sosial. |
| `L195` | `stays at home; / goes out on the town` | **`1.43E`** | `0.05S` | `0.18F` | `0.26P` | **Sangat bersih**; preferensi aktivitas domestik vs luar rumah. |
| `L191` | `likes to perform in front of other people; / avoids public speaking` | **`1.41I`** | `0.10S` | `0.04T` | `0.05J` | **Paling murni** (maksimum *cross-loading* hanya `0.10`). |
| `L264` | `open; / guarded` | **`1.41I`** | `0.04N` | `0.67T` | `0.33J` | Kuat di I–E, tetapi *cross-load* cukup tinggi ke T (`0.67T`). |
| `L175` | `finds it difficult to yell very loudly; / yelling to others when they are far away comes naturally` | **`1.40E`** | `0.11S` | `0.05F` | `0.18P` | **Sangat bersih**; indikator perilaku ekspresivitas vokal fisik. |
| `L98` | `listens more; / talks more` | **`1.37E`** | `0.06S` | `0.09F` | `0.23P` | **Sangat bersih**; indikator percakapan yang mudah diterjemahkan. |
| `L293` | `mellow; / energetic` *(juga `L72` terbalik: `1.24I`)* | **`1.37E`** | `0.05S` | `0.12F` | `0.14P` | **Sangat bersih**; tempo energi personal. |
| `L48` | `somber; / enthusiastic` | **`1.33E`** | `0.02S` | `0.54F` | `0.31P` | *Cross-load* moderat ke F (`0.54F`). |
| `L207` | `bounces around the room; / remains calm` | **`1.31I`** | `0.03N` | `0.44T` | `0.50J` | *Cross-load* moderat ke T (`0.44T`) dan J (`0.50J`). |
| `L77` | `friendly; / distant` | **`1.26I`** | `0.27N` | `0.74T` | `0.13J` | *Cross-load* tinggi ke F–T (`0.74T`). |
| `L108` | `people-oriented; / task-oriented` | **`1.23I`** | `0.07S` | `1.10T` | `0.57J` | **Peringatan:** item ini hampir sama kuatnya di I–E (`1.23I`) dan F–T (`1.10T`), tidak ideal sebagai item tunggal I–E. |

#### B. Dikotomi S–N (*Sensing vs. Intuition*) — Top Item

| Baris (`oejts_full.txt`) | Item Bipolar (Kutub Kiri / Kutub Kanan) | I–E | Skor S–N | F–T | J–P | Catatan Kemurnian (*Cross-Loading*) |
|---|---|---:|---:|---:|---:|---|
| `L24` | `interested in realities; / interested in possibilities` | `0.14E` | **`0.75N`** | `0.36F` | `0.42P` | **Skor S–N tertinggi**, namun memuat moderat di P (`0.42P`) dan F (`0.36F`). |
| `L70` | `when describing an event, will tell people what happened; / ...what it meant` | `0.03I` | **`0.74N`** | `0.26F` | `0.15P` | **Kombinasi kekuatan & kemurnian terbaik** untuk S–N. |
| `L156` | `judges a painting on how realistic it is; / judges a painting by deeper criteria` | `0.02I` | **`0.74N`** | `0.51F` | `0.38P` | Kuat di S–N, tetapi *cross-load* moderat ke F (`0.51F`) dan P (`0.38P`). |
| `L35` | `likes to know "who?", "what?", "when?"; / likes to know "why?"` | `0.18I` | **`0.73N`** | `0.04T` | `0.19P` | **Sangat bersih**; membedakan fokus fakta konkret vs makna/sebab. |
| `L26` | `focused on the present; / focused on the future` | `0.04I` | **`0.72N`** | `0.10T` | `0.23J` | **Sangat bersih**; orientasi temporal S (kini) vs N (masa depan). |
| `L236` | `empirical; / theoretical` | `0.16I` | **`0.71N`** | `0.11T` | `0.22P` | **Sangat bersih**; preferensi epistemik observasi empiris vs teori. |
| `L242` | `practical; / dreamy` | `0.01I` | **`0.70N`** | `0.88F` | `0.76P` | **Peringatan *cross-loading*:** lebih kuat membedakan F–T (`0.88F`) dan J–P (`0.76P`) daripada S–N (`0.70N`). |
| `L89` | `literal; / poetic` | `0.05I` | **`0.64N`** | `1.02F` | `0.44P` | **Peringatan:** jauh lebih dominan pada F–T (`1.02F`) dibanding S–N (`0.64N`). |
| `L56` | `will say "these are the things I have made"; / "...designed"` | `0.05I` | **`0.63N`** | `0.39T` | `0.08P` | Cukup bersih (*cross-load* ringan `0.39T`). |
| `L123` | `wants the big picture; / wants the details` *(juga `L27`: `0.61S`; terbalik `L188`: `0.57N`)* | `0.28I` | **`0.63S`** | `0.03T` | `0.18J` | **Temuan empiris unik:** dalam sampel OEJTS, tipe **S** konsisten bergeser ke kutub *details* sementara tipe **N** ke *big picture*. |
| `L265` | `tries a sensible solution; / tries a clever solution` | `0.32E` | **`0.63N`** | `0.34T` | `0.36P` | Cukup seimbang, *cross-load* ringan di ketiga skala lain (~`0.32–0.36`). |

#### C. Dikotomi F–T (*Feeling vs. Thinking*) — Top Item

| Baris (`oejts_full.txt`) | Item Bipolar (Kutub Kiri / Kutub Kanan) | I–E | S–N | Skor F–T | J–P | Catatan Kemurnian (*Cross-Loading*) |
|---|---|---:|---:|---:|---:|---|
| `L197` | `values emotions; / uncomfortable with emotions` | `0.55I` | `0.03N` | **`1.67T`** | `0.22J` | **Skor F–T tertinggi**, tetapi agak beririsan dengan Introversion (`0.55I`). |
| `L288` | `follows the heart; / follows the head` | `0.36I` | `0.01N` | **`1.60T`** | `0.45J` | Sangat kuat, *cross-load* moderat ke I (`0.36I`) dan J (`0.45J`). |
| `L298` | `bases morality on compassion; / bases morality on justice` | `0.16I` | `0.02S` | **`1.32T`** | `0.39J` | Kuat & relatif bersih (hanya `0.39J`). |
| `L262` | `wants to be good at fixing things; / wants to be good at fixing people` | `0.40E` | `0.04S` | **`1.28F`** | `0.10P` | Sangat kuat, *cross-load* moderat ke E (`0.40E`). |
| `L278` | `thinks "robotic" is an insult; / strives to have a mechanical mind` | `0.45I` | `0.02S` | **`1.21T`** | `0.41J` | Kuat, *cross-load* moderat ke I (`0.45I`) dan J (`0.41J`). |
| `L32` | `wants people's respect; / wants their love` | `0.22E` | `0.37S` | **`1.18F`** | `0.40P` | Kuat, *cross-load* ringan-moderat ke S (`0.37S`) dan P (`0.40P`). |
| `L16` | `uses reason; / uses instinct` | `0.37E` | `0.33N` | **`1.17F`** | `0.45P` | *Cross-load* moderat ke P (`0.45P`). |
| `L60` | `sceptical; / wants to believe` *(juga `L99` terbalik: `1.10T`)* | `0.46E` | `0.18S` | **`1.17F`** | `0.18P` | *Cross-load* moderat ke E (`0.46E`). |
| `L43` | `cares if something is good or bad; / cares if something is true or false` | `0.19I` | `0.14N` | **`1.12T`** | `0.12J` | **Kombinasi kekuatan & kemurnian terbaik** untuk F–T (maks *cross-loading* `0.19`). |
| `L233` | `easily hurt; / thick-skinned` | `0.22E` | `0.08N` | **`1.10T`** | `0.08J` | **Sangat bersih**; kepekaan emosional terhadap kritik/konflik. |
| `L104` | `artistic; / scientific` | `0.21I` | `0.13S` | **`1.08T`** | `0.42J` | Kuat, *cross-load* moderat ke J (`0.42J`). |
| `L78` | `seeks clarity; / seeks harmony` | `0.16E` | `0.17S` | **`1.05F`** | `0.34P` | Bersih & langsung menyentuh kriteria keputusan T vs F. |

#### D. Dikotomi J–P (*Judging vs. Perceiving*) — Top Item

| Baris (`oejts_full.txt`) | Item Bipolar (Kutub Kiri / Kutub Kanan) | I–E | S–N | F–T | Skor J–P | Catatan Kemurnian (*Cross-Loading*) |
|---|---|---:|---:|---:|---:|---|
| `L19` | `prepares; / improvises` | `0.43E` | `0.28N` | `0.15F` | **`1.43P`** | **Skor J–P tertinggi**; *cross-load* moderat ke E (`0.43E`). |
| `L146` | `plans far ahead; / plans at the last minute` | `0.30E` | `0.04S` | `0.29F` | **`1.26P`** | **Sangat kuat & bersih** (maks *cross-loading* `0.30`). |
| `L251` | `scheduled; / spontaneous` | `0.57E` | `0.34N` | `0.35F` | **`1.17P`** | Kuat, tetapi *cross-load* ke E (`0.57E`). |
| `L22` | `organized; / chaotic` | `0.16E` | `0.21N` | `0.25F` | **`1.15P`** | **Sangat bersih & kuat** (maks *cross-loading* `0.25`). |
| `L102` | `sticks to the plan; / adapts the plan on the fly` | `0.49E` | `0.40N` | `0.12F` | **`1.07P`** | Kuat, *cross-load* moderat ke E (`0.49E`) dan N (`0.40N`). |
| `L59` | `decides; / guesses` | `0.02I` | `0.04S` | `0.56F` | **`0.94P`** | *Cross-load* cukup tinggi ke F (`0.56F`). |
| `L41` | `gets work done right away; / procrastinates` | `0.10I` | `0.11N` | `0.29F` | **`0.93P`** | **Sangat bersih**; perilaku prokrastinasi kerja. |
| `L239` | `keeps a clean room; / just puts stuff where ever` | `0.05E` | `0.15N` | `0.19F` | **`0.93P`** | **Paling murni** di atas `0.90` (maks *cross-loading* hanya `0.19`). |
| `L34` | `commits; / keeps options open` | `0.04E` | `0.25N` | `0.14T` | **`0.87P`** | **Sangat bersih**; inti konsep J vs P (penutupan vs keterbukaan opsi). |
| `L270` | `reckless; / solid` | `0.40I` | `0.10S` | `0.21T` | **`0.87J`** | *Cross-load* moderat ke I (`0.40I`). |
| `L88` | `makes rules; / breaks rules` | `0.44E` | `0.45N` | `0.06T` | **`0.86P`** | *Cross-load* moderat ke E (`0.44E`) dan N (`0.45N`). |

### 2.3 Implikasi Desain Tes dari OEJTS
1. **Kehati-hatian terhadap *Cross-Loading*:** Banyak deskriptor populer MBTI ternyata bercampur antar-dikotomi (mis. `people-oriented / task-oriented` memuat hampir setara di I–E `1.23I` dan F–T `1.10T`; `practical / dreamy` memuat lebih tinggi di F–T `0.88F` dan J–P `0.76P` dibanding S–N `0.70N`). Penulisan butir tes modern harus menghindari sifat campuran seperti ini.
2. **Tantangan Khusus Skala S–N:** Karena S–N memiliki jarak rata-rata paling sempit (maks `0.75`), pengukuran S–N membutuhkan pembeda kognitif spesifik: fakta kronologis vs makna interpretatif (`L70`), *who/what/when* vs *why* (`L35`), masa kini vs masa depan (`L26`), dan empiris vs teoretis (`L236`), serta tidak terlalu bergantung pada item seni/imajinasi yang mudah bocor ke dimensi Feeling (`L89`, `L242`).

---

## 3. Struktur IPIP-NEO-120 & IPIP-NEO-300

### 3.1 Struktur IPIP-NEO-120 (`Alheimsins/b5-johnson-120-ipip-neo-pi-r`)
- **Arsitektur Hirarkis:** **5 domain Big Five** × **6 faset per domain** = **30 faset**, masing-masing diukur oleh **4 item** (total **120 item**). Urutan item dalam JSON (`001–120`) disusun siklis berulang per 30 item (`N1, E1, O1, A1, C1, N2, ..., C6` × 4 siklus).
- **Keseimbangan Skoring (*Keying*):** Dari 120 item, terdapat **65 item `plus`** (skor langsung 1–5) dan **55 item `minus`** (*reverse-scored* 5–1). Distribusi per domain tidak simetris sempurna—terutama pada **A** yang didominasi item negatif (`7 plus`, `17 minus`) dan **E** yang didominasi item positif (`18 plus`, `6 minus`):

| Domain | Kode | Item `plus` | Item `minus` | Daftar 6 Faset (dari `ipip-neo-120-en-result-template.json`) |
|---|---|---:|---:|---|
| **Neuroticism** | `N` | 17 | 7 | `N1` *Anxiety*, `N2` *Anger*, `N3` *Depression*, `N4` *Self-Consciousness*, `N5` *Immoderation*, `N6` *Vulnerability* |
| **Extraversion** | `E` | 18 | 6 | `E1` *Friendliness*, `E2` *Gregariousness*, `E3` *Assertiveness*, `E4` *Activity Level*, `E5` *Excitement-Seeking*, `E6` *Cheerfulness* |
| **Openness to Experience** | `O` | 12 | 12 | `O1` *Imagination*, `O2` *Artistic Interests*, `O3` *Emotionality*, `O4` *Adventurousness*, `O5` *Intellect*, `O6` *Liberalism* |
| **Agreeableness** | `A` | 7 | 17 | `A1` *Trust*, `A2` *Morality*, `A3` *Altruism*, `A4` *Cooperation*, `A5` *Modesty*, `A6` *Sympathy* |
| **Conscientiousness** | `C` | 11 | 13 | `C1` *Self-Efficacy*, `C2` *Orderliness*, `C3` *Dutifulness*, `C4` *Achievement-Striving*, `C5` *Self-Discipline*, `C6` *Cautiousness* |

- **Skala Respons (`ipip-neo-120-en-choices.js` & `ipip-neo-120-id-choices.js`):** Menggunakan Likert 5 poin:
  - `plus`: `1` (*Very Inaccurate* / `Sangat Tidak Akurat`), `2` (*Moderately Inaccurate* / `Cukup Tidak Akurat`), `3` (*Neither Accurate Nor Inaccurate* / `Antara Akurat Ataupun Tidak Akurat`), `4` (*Moderately Accurate* / `Cukup Akurat`), `5` (*Very Accurate* / `Sangat Akurat`).
  - `minus`: nilai dibalik (`5, 4, 3, 2, 1`).
  - *Catatan skala ID:* Opsi tengah `"Antara Akurat Ataupun Tidak Akurat"` kurang alami/baku; disarankan `"Netral"` atau `"Tidak Akurat Maupun Akurat"`.

### 3.2 Struktur IPIP-NEO-300 (`NeuroQuestAi/five-factor-e`)
- **Isi Berkas Lokal (`ipip-neo-300-en-questions.json` / `ipip_neo_300_en.txt`):** Berisi dua kunci utama JSON: `questions` (array 300 objek `{id, text}` berbahasa Inggris) dan `select` (array 5 opsi Likert `1–5`).
- **Ketiadaan Kunci Pemetaan Lokal:** Berkas lokal **tidak menyertakan** atribut `domain`, `facet`, maupun `keyed` (`plus`/`minus`), dan tidak ada berkas kunci terpisah di `references/ipip-neo/`.
- **Hasil Verifikasi Silang terhadap IPIP-NEO-120:**
  - **119 dari 120 item** pada `IPIP-NEO-120` ditemukan secara persis di dalam `IPIP-NEO-300`. Satu-satunya perbedaan redaksi adalah item `#058` (`O6`): `"Believe that there is no absolute right and wrong."` (120) vs `"Believe that there is no absolute right or wrong."` (300).
  - Seluruh 119 item yang beririsan tersebut menempati indeks siklis **modulo 30 (`(id - 1) % 30`)** yang **100% cocok** dengan urutan 30 faset `IPIP-NEO-120` (`N1, E1, O1, A1, C1, N2, ..., C6`). Artinya, ke-300 item dalam `ipip_neo_300_en.txt` disusun secara siklis 10 putaran penuh (10 item per faset × 30 faset = 300 item).
  - Meskipun keanggotaan faset dapat dipetakan dari pola siklis tersebut, **arah skoring (`plus`/`minus`) untuk 180 item tambahan belum tersedia di berkas lokal** dan wajib dirujuk ke kunci resmi IPIP-NEO-300 (Goldberg/Johnson, IPIP) sebelum dipakai untuk perhitungan skor produksi.

---

## 4. Audit Terjemahan IPIP-NEO-120 Bahasa Indonesia vs Inggris

Audit dilakukan terhadap seluruh **120 item** dalam `ipip_neo_120_id_en.txt` dengan mengevaluasi kesetiaan semantik terhadap versi Inggris (`EN`), kesesuaian terhadap faset konstruk (`N1–C6`) dan arah skoring (`plus`/`minus`), kebakuan EYD/KBBI, konsistensi pronomina, serta bias budaya/sosial-politik di Indonesia.

### 4.1 Ringkasan Temuan Audit (120 Item)

| Kategori Temuan | Jumlah | Item Terdampak |
|---|---:|---|
| **A. Salah Arti Kritis / Pergeseran Konstruk** *(wajib diperbaiki sebelum rilis)* | **10** | `#012`, `#013`, `#019`, `#021`, `#044`, `#047`, `#103`, `#109`, `#114`, `#118` |
| **B. Bias Budaya / Konteks Sosio-Politik AS** | **4** | `#021` *(juga di A)*, `#028`, `#088`, `#098` *(catatan akses budaya)* |
| **C. Typo Ejaan & Kesalahan Tata Bahasa / Preposisi** | **9** *(+ opsi `choices.js`)* | `#020`, `#035`, `#041`, `#047` *(juga di A)*, `#050`, `#064`, `#097`, `#114` *(juga di A)*, `#119` *(ditambah opsi tengah di `choices.js`)* |
| **D. Inkonsistensi Pronomina (`-ku` vs `saya`)** | **3** | `#085`, `#100` *(juga di E)*, `#114` *(juga di A & C)* |
| **E. Terjemahan Janggal / Terlalu Harfiah / Pergeseran Nuansa Ringan–Sedang** | **39** *(+ `#100`)* | `#001`, `#003`, `#015`, `#022`, `#025`, `#030`, `#036`, `#037`, `#038`, `#039`, `#043`, `#048`, `#049`, `#051`, `#054`, `#056`, `#057`, `#058`, `#066`, `#070`, `#072`, `#073`, `#080`, `#082`, `#083`, `#084`, `#086`, `#087`, `#091`, `#094`, `#100` *(juga di D)*, `#102`, `#104`, `#106`, `#108`, `#110`, `#111`, `#112`, `#115`, `#117` *(total 40 entri di daftar, 39 unik di luar A–D)* |
| **F. Akurat & Layak Pakai Langsung** | **59** | Item selain daftar di atas (`#002`, `#004–#011`, `#014`, `#016–#018`, `#023–#024`, `#026–#027`, `#029`, `#031–#034`, `#040`, `#042`, `#045–#046`, `#052–#053`, `#055`, `#059–#063`, `#065`, `#067–#069`, `#071`, `#074–#079`, `#081`, `#089–#090`, `#092–#093`, `#095–#096`, `#099`, `#101`, `#105`, `#107`, `#113`, `#116`, `#120`) |

---

### 4.2 Daftar Lengkap Item Bermasalah & Usulan Perbaikan

#### Kategori A: Salah Arti Kritis / Pergeseran Konstruk (10 Item)

| No | Faset & Key | Versi Inggris (`EN`) | Terjemahan Lokal (`ID`) | Diagnosis Masalah | Usulan Perbaikan (`ID`) |
|---|---|---|---|---|---|
| **`012`** | `E3` (`plus`) *Assertiveness* | `Take charge` | `Bertanggung jawab` | **Salah konstruk antar-domain.** *Take charge* berarti mengambil alih kendali/inisiatif memimpin (Extraversion), bukan *responsible* / bertanggung jawab (Conscientiousness). | `Mengambil alih kendali (memimpin situasi)` |
| **`013`** | `O3` (`plus`) *Emotionality* | `Experience my emotions intensely` | `Melampiaskan perasaan secara intens` | **Pergeseran konstruk.** *Experience* = menghayati/merasakan di dalam diri (O3), sedangkan *melampiaskan* berkonotasi meledakkan emosi ke luar (N2/N5). | `Menghayati emosi saya secara mendalam` |
| **`019`** | `A4` (`minus`) *Cooperation* | `Love a good fight` | `Suka perkelahian yang seru` | **Salah idiom.** Idiom *a good fight* berarti adu argumen/konfrontasi/pertengkaran sengit, bukan perkelahian fisik yang "seru". | `Menyukai perdebatan atau konfrontasi yang sengit` |
| **`021`** | `N5` (`plus`) *Immoderation* | `Go on binges` | `Pergi minum-minum` | **Salah arti & bias budaya/agama.** *Go on binges* merujuk perilaku kalap/berlebihan tanpa kendali (makan, belanja, dsb.), bukan khusus minum alkohol; di Indonesia memicu *floor effect* ekstrem. | `Sering melakukan sesuatu secara berlebihan/kalap (mis. makan atau belanja berlebihan)` |
| **`044`** | `A3` (`plus`) *Altruism* | `Am concerned about others` | `Mengkhawatirkan orang lain` | **Pergeseran konstruk ke N1.** *Concerned about* di A3 bermakna peduli/menaruh perhatian pada kesejahteraan orang lain, bukan cemas/khawatir. | `Peduli terhadap keadaan orang lain` |
| **`047`** | `E4` (`plus`) *Activity Level* | `Am always on the go` | `Selalu berpergian` | **Salah arti idiom + typo.** *On the go* = selalu aktif bergerak/beraktivitas tanpa henti, bukan *traveling* atau jalan-jalan; "berpergian" juga tidak baku. | `Selalu aktif bergerak dan beraktivitas` |
| **`103`** | `O3` (`minus`) *Emotionality* | `Don't understand people who get emotional` | `Tidak mengerti orang yang berperasaan` | **Salah arti total.** "Orang yang berperasaan" bermakna orang berhati nurani, sedangkan *get emotional* berarti terbawa emosi/mudah emosional. | `Tidak memahami orang-orang yang mudah terbawa emosi` |
| **`109`** | `A4` (`minus`) *Cooperation* | `Get back at others` | `Kembali ke orang lain` | **Salah arti fatal.** Tertukar dengan *get back to*. Idiom *get back at* berarti **membalas dendam**; terjemahan saat ini kehilangan makna agresivitas A4. | `Membalas dendam kepada orang lain` |
| **`114`** | `A5` (`minus`) *Modesty* | `Boast about my virtues` | `Membanggakan tentang kebijaksanaanku` | **Salah arti + tata bahasa + pronomina.** *Virtues* = kebaikan/keutamaan moral/kelebihan diri (bukan semata *wisdom*/kebijaksanaan); "Membanggakan tentang..." tidak baku; memakai `-ku`. | `Menyombongkan kebaikan atau kelebihan diri saya` |
| **`118`** | `O6` (`minus`) *Liberalism* | `Believe that we should be tough on crime` | `Percaya bahwa kita harus tangguh menghadapi kejahatan` | **Salah konotasi idiom politik.** *Tough on crime* berarti negara/hukum harus **bertindak tegas/keras menghukum pelaku kejahatan**, bukan warga yang tabah/tangguh. | `Percaya bahwa hukum harus bertindak tegas terhadap pelaku kejahatan` |

---

#### Kategori B: Bias Budaya & Konteks Sosio-Politik AS (3 Item Tambahan selain `#021`)

| No | Faset & Key | Versi Inggris (`EN`) | Terjemahan Lokal (`ID`) | Diagnosis Bias Budaya / Konteks | Usulan Adaptasi / Catatan Penggunaan |
|---|---|---|---|---|---|
| **`028`** | `O6` (`plus`) *Liberalism* | `Tend to vote for liberal political candidates` | `Cenderung memilih kandidat politik liberal` | Dikotomi politik AS (*liberal* vs *conservative*) tidak ekuivalen di Indonesia; kata "liberal" kerap bermakna negatif (sekuler/kapitalisme bebas). | `Cenderung mendukung kandidat politik yang berpandangan progresif dan terbuka pada perubahan` *(atau adaptasi ulang faset O6)* |
| **`088`** | `O6` (`minus`) *Liberalism* | `Tend to vote for conservative political candidates` | `Cenderung memilih kandidat politik konservatif` | Pasangan terbalik `#028`. Label partai/kandidat "konservatif" di Indonesia tidak memetakan spektrum politik yang sama dengan pemilih AS. | `Cenderung mendukung kandidat politik yang mempertahankan nilai-nilai tradisional` *(atau adaptasi ulang faset O6)* |
| **`098`** | `O2` (`minus`) *Artistic Interests* | `Do not enjoy going to art museums` | `Tidak menikmati pergi ke museum seni` | Terjemahan akurat secara bahasa, tetapi akses terhadap museum seni di banyak wilayah Indonesia sangat terbatas sehingga skor bisa bias oleh faktor geografis/ekonomi, bukan minat artistik. | Pertahankan dengan catatan validasi, atau lengkapi padanan kontekstual (*museum/pameran seni*). |

---

#### Kategori C & D: Typo, Kesalahan Tata Bahasa, & Inkonsistensi Pronomina (9 Item Tambahan selain `#047`, `#114`)

| No | Faset & Key | Versi Inggris (`EN`) | Terjemahan Lokal (`ID`) | Jenis Masalah | Usulan Perbaikan (`ID`) |
|---|---|---|---|---|---|
| **`020`** | `C4` (`plus`) | `Work hard` | `Berkerja keras` | **Typo** (peluruhan imbuhan *ber-* + *kerja* tidak baku). | `Bekerja keras` |
| **`035`** | `C1` (`plus`) | `Excel in what I do` | `Unggul untuk apa yang saya kerjakan` | **Preposisi tidak baku** (*unggul untuk* → *unggul dalam*). | `Unggul dalam apa yang saya kerjakan` |
| **`041`** | `N3` (`plus`) | `Dislike myself` | `Tidak suka diri sendiri` | **Tata bahasa / verba kurang lengkap** (*suka* butuh kata depan/imbuhan). | `Tidak menyukai diri sendiri` |
| **`050`** | `C4` (`plus`) | `Do more than what's expected of me` | `Melakukan lebih dari apa yang diharapkan kepada saya` | **Preposisi kurang tepat** (*expected of* → *diharapkan dari*). | `Melakukan lebih dari yang diharapkan dari saya` |
| **`064`** | `A1` (`plus`) | `Trust what people say` | `Percaya apa yang orang katakan` | **Redaksi kurang lengkap/baku** (hilang partikel *pada* / imbuhan *meN-i*). | `Memercayai apa yang dikatakan orang lain` |
| **`085`** | `C5` (`minus`) | `Waste my time` | `Menyia-nyiakan waktuku` | **Inkonsistensi pronomina** (`-ku` di tengah dominasi `saya`). | `Menyia-nyiakan waktu saya` |
| **`097`** | `E2` (`minus`) | `Avoid crowds` | `Mengindari keramaian` | **Typo** (hilang huruf `h` pada *menghindari*). | `Menghindari keramaian` |
| **`100`** | `C2` (`minus`) | `Leave my belongings around` | `Meninggalkan barang-barangku di sekitar` | **Inkonsistensi pronomina** (`-ku`) + **terjemahan harfiah** (*around* → *di sekitar* terpotong). | `Membiarkan barang-barang saya berserakan` |
| **`119`** | `A6` (`minus`) | `Try not to think about the needy` | `Mencoba tidak memikirkan tentang orang yang membutuhkan` | **Kesalahan tata bahasa** (verba transitif *memikirkan* diikuti *tentang*). | `Berusaha tidak memikirkan orang-orang yang membutuhkan` |

*(Catatan tambahan dari `ipip-neo-120-id-choices.js`: label pilihan skala poin 3 `"Antara Akurat Ataupun Tidak Akurat"` melanggar pasangan korelatif bahasa Indonesia "antara ... dan ..." / "baik ... maupun ..."; disarankan diganti menjadi `"Netral"` atau `"Tidak Akurat Maupun Akurat"`.)*

---

#### Kategori E: Terjemahan Janggal, Terlalu Harfiah, atau Pergeseran Nuansa Ringan–Sedang (39 Item Unik di Luar A–D + `#100`)

| No | Faset & Key | Versi Inggris (`EN`) | Terjemahan Lokal (`ID`) | Catatan Kejanggalan / Pergeseran Nuansa | Usulan Perbaikan (`ID`) |
|---|---|---|---|---|---|
| **`001`** | `N1` (`plus`) | `Worry about things` | `Khawatir tentang suatu hal` | *Things* (jamak/umum) disempitkan menjadi "suatu hal" (tunggal). | `Mengkhawatirkan berbagai hal` |
| **`003`** | `O1` (`plus`) | `Have a vivid imagination` | `Memiliki khayalan yang menyala jelas` | Terjemahan harfiah *vivid* → "menyala jelas" tidak idiomatis. | `Memiliki imajinasi yang hidup dan kaya` |
| **`015`** | `C3` (`plus`) | `Keep my promises` | `Menepati janji-janji` | Pengulangan jamak agak kaku dan kehilangan pronomina *my*. | `Menepati janji saya` |
| **`022`** | `E5` (`plus`) | `Love excitement` | `Suka rasa bersemangat` | Frasa "rasa bersemangat" janggal; *excitement* di E5 adalah sensasi kegembiraan/pacuan adrenalin. | `Menyukai hal-hal yang seru dan menggairahkan` |
| **`025`** | `C5` (`plus`) | `Am always prepared` | `Selalu merasa siap` | Menggeser perilaku kesiapan nyata menjadi sekadar perasaan subjektif ("merasa"). | `Selalu siap sedia (mempersiapkan diri dengan baik)` |
| **`030`** | `C6` (`minus`) | `Jump into things without thinking` | `Mencoba suatu hal tanpa berpikir` | Melunakkan makna *jump into* (langsung terjun/bertindak gegabah). | `Langsung bertindak dalam berbagai hal tanpa berpikir panjang` |
| **`036`** | `N2` (`plus`) | `Get irritated easily` | `Mudah tersinggung` | *Irritated* = mudah jengkel/kesal (faset N2 Anger), bukan hanya tersinggung harga diri. | `Mudah merasa kesal atau jengkel` |
| **`037`** | `E2` (`plus`) | `Talk to a lot of different people at parties` | `Bicara dengan banyak orang saat di pesta` | Menghilangkan kata *different* (keragaman orang yang diajak bicara). | `Berbicara dengan banyak orang yang berbeda saat di pesta` |
| **`038`** | `O2` (`plus`) | `See beauty in things that others might not notice` | `Melihat keindahan di suatu hal yang mungkin orang lain tidak lihat` | Bentuk tunggal "suatu hal" dan struktur kalimat kaku. | `Melihat keindahan pada hal-hal yang mungkin tidak disadari orang lain` |
| **`039`** | `A2` (`minus`) | `Cheat to get ahead` | `Curang untuk menuju kemajuan` | Frasa mesin/kaku ("menuju kemajuan"); *get ahead* = unggul/maju secara pribadi. | `Berbuat curang agar bisa lebih unggul` |
| **`043`** | `O3` (`plus`) | `Feel others' emotions` | `Merasakan perasaan/emosi orang lain` | Redundan ("Merasakan perasaan/emosi"). | `Merasakan emosi orang lain` |
| **`048`** | `O4` (`minus`) | `Prefer to stick with things that I know` | `Lebih memilih tetap dengan hal yang sudah saya ketahui` | Terjemahan harfiah "tetap dengan hal". | `Lebih memilih bertahan pada hal-hal yang sudah saya ketahui` |
| **`049`** | `A4` (`minus`) | `Yell at people` | `Berteriak pada orang` | Kurang jelas apakah memanggil keras atau memarahi. | `Membentak atau meneriaki orang lain` |
| **`051`** | `N5` (`minus`) | `Rarely overindulge` | `Jarang terlalu berlebihan` | Terlalu abstrak tanpa kata kerja objeknya (*memanjakan diri/nafsu*). | `Jarang memanjakan diri secara berlebihan` |
| **`054`** | `A5` (`minus`) | `Think highly of myself` | `Berpikiran tinggi tentang diri sendiri` | Terjemahan harfiah *think highly*; artinya menganggap diri hebat/unggul. | `Menilai diri sendiri sangat tinggi` |
| **`056`** | `N6` (`plus`) | `Become overwhelmed by events` | `Menjadi kewalahan karena banyak peristiwa` | Kaku ("Menjadi kewalahan"). | `Merasa kewalahan menghadapi berbagai kejadian` |
| **`057`** | `E6` (`plus`) | `Have a lot of fun` | `Memiliki banyak rasa senang` | Terjemahan kata demi kata yang tidak alami di Bahasa Indonesia. | `Sangat menikmati hidup dan sering bersenang-senang` |
| **`058`** | `O6` (`plus`) | `Believe that there is no absolute right and wrong` | `Percaya bahwa tidak ada kebenaran dan kesalahan yang absolut` | *Right and wrong* di sini bermakna moral ("benar dan salah"), bukan fakta epistemologis ("kebenaran dan kesalahan"). | `Percaya bahwa tidak ada benar dan salah yang mutlak` |
| **`066`** | `N2` (`plus`) | `Lose my temper` | `Kehilangan kesabaran` | Agak melunak dibanding *lose my temper* (hilang kendali amarah/meledak). | `Mudah kehilangan kendali amarah` |
| **`070`** | `C2` (`minus`) | `Leave a mess in my room` | `Meninggalkan kamar berantakan` | Terdengar seperti pergi meninggalkan kamar, bukan kebiasaan membiarkannya berantakan. | `Membiarkan kamar saya berantakan` |
| **`072`** | `E3` (`plus`) | `Take control of things` | `Mengendalikan hal-hal` | Terlalu literal ("hal-hal" tanpa konteks situasi). | `Mengambil kendali atas berbagai situasi` |
| **`073`** | `O3` (`minus`) | `Rarely notice my emotional reactions` | `Jarang memperhatikan perasaan saya sendiri` | Kata *reactions* hilang; *emotional reactions* lebih spesifik pada respons emosi. | `Jarang menyadari reaksi emosional saya sendiri` |
| **`080`** | `C4` (`minus`) | `Do just enough work to get by` | `Melakukan pekerjaan yang cukup hanya agar selesai` | Pergeseran makna: *to get by* berarti bekerja minimal/seadanya asal lolos, bukan sekadar "agar selesai". | `Mengerjakan tugas seadanya, sekadar cukup untuk lolos` |
| **`082`** | `E5` (`plus`) | `Enjoy being reckless` | `Suka ugal-ugalan/sembrono` | "Ugal-ugalan" di Indonesia sangat terikat pada konteks lalu lintas/berkendara. | `Menikmati bersikap nekat dan sembrono` |
| **`083`** | `O5` (`minus`) | `Have difficulty understanding abstract ideas` | `Memiliki kesulitan memahami ide-ide abstrak` | Terjemahan harfiah *have difficulty* ("Memiliki kesulitan"). | `Kesulitan memahami gagasan-gagasan abstrak` |
| **`084`** | `A5` (`minus`) | `Have a high opinion of myself` | `Punya pandangan yang tinggi tentang diri sendiri` | Kaku/harfiah (serupa dengan `#054`). | `Menganggap diri saya sangat hebat/unggul` |
| **`086`** | `N6` (`plus`) | `Feel that I'm unable to deal with things` | `Merasa bahwa saya tidak bisa menangani hal-hal` | Kaku ("menangani hal-hal"). | `Merasa tidak mampu menghadapi berbagai persoalan` |
| **`087`** | `E6` (`plus`) | `Love life` | `Mencintai hidup` | Agak kaku/puitis; maksudnya sangat menyukai/menikmati hidup. | `Sangat menikmati hidup` |
| **`091`** | `N1` (`plus`) | `Get stressed out easily` | `Dapat stres dengan mudah` | Terjemahan harfiah *get* → "Dapat". | `Mudah mengalami stres` |
| **`094`** | `A1` (`minus`) | `Distrust people` | `Tidak percaya orang lain` | Cukup dekat, tetapi *distrust* lebih aktif (curiga/menaruh ketidakpercayaan). | `Tidak memercayai / menaruh curiga terhadap orang lain` |
| **`102`** | `E3` (`minus`) | `Wait for others to lead the way` | `Menunggu orang lain memimpin jalan` | Terjemahan harfiah *lead the way* ("memimpin jalan"). | `Menunggu orang lain mengambil inisiatif/memimpin lebih dulu` |
| **`104`** | `A3` (`minus`) | `Take no time for others` | `Tidak ada waktu untuk orang lain` | Menggeser sikap sengaja tidak meluangkan waktu menjadi sekadar sibuk/kekurangan waktu. | `Tidak mau meluangkan waktu untuk orang lain` |
| **`106`** | `N4` (`minus`) | `Am not bothered by difficult social situations` | `Tidak terganggu oleh situasi sosial yang menyusahkan` | Kata "menyusahkan" kurang tepat untuk *difficult social situations* (situasi sosial yang canggung/sulit). | `Tidak merasa terganggu oleh situasi sosial yang canggung atau sulit` |
| **`108`** | `O4` (`minus`) | `Am attached to conventional ways` | `Terikat dengan cara pandang konvensional` | Menyempitkan *conventional ways* (cara/kebiasaan bertindak) hanya menjadi "cara pandang". | `Terikat pada cara-cara yang konvensional` |
| **`110`** | `C4` (`minus`) | `Put little time and effort into my work` | `Meluangkan sedikit waktu dan usaha dalam pekerjaan` | "Meluangkan sedikit waktu" bisa bernada positif ("menyempatkan"), padahal maksudnya bekerja setengah hati/minimal. | `Hanya mencurahkan sedikit waktu dan usaha dalam pekerjaan saya` |
| **`111`** | `N5` (`minus`) | `Am able to control my cravings` | `Mampu mengendalikan hasrat` | Kata "hasrat" dalam bahasa Indonesia kerap berkonotasi seksual/ambisi, padahal *cravings* di N5 merujuk dorongan/keinginan sesaat (makanan, belanja, dsb.). | `Mampu mengendalikan keinginan/dorongan sesaat saya` |
| **`112`** | `E5` (`plus`) | `Act wild and crazy` | `Bertingkah liar dan gila` | Kata "gila" secara harfiah dapat disalahartikan sebagai tidak waras; maksudnya bebas/seru tanpa kekangan. | `Bertingkah liar dan gila-gilaan demi kesenangan` |
| **`115`** | `C5` (`minus`) | `Have difficulty starting tasks` | `Memiliki kesulitan untuk memulai suatu tugas` | Terjemahan harfiah ("Memiliki kesulitan"). | `Kesulitan memulai suatu tugas` |
| **`117`** | `E6` (`plus`) | `Look at the bright side of life` | `Melihat sisi kehidupan yang cerah` | Terlalu harfiah; *bright side* bermakna sisi baik/positif/optimistis. | `Melihat sisi positif dari kehidupan` |

---

## 5. Poin Tindak Lanjut untuk Pengembangan Aplikasi

1. **Strategi Lisensi:** Jangan menyalin item teks OEJTS secara langsung ke aplikasi komersial (terikat **CC BY-NC-SA 4.0**). Gunakan OEJTS murni sebagai **referensi desain psikometri** (khususnya pelajaran tentang *cross-loading* dan keharusan memperkuat dimensi S–N lewat item kognitif-temporal-epistemik). Sebaliknya, item **IPIP-NEO** berstatus **Public Domain** (dengan kode JSON berlisensi **MIT**) sehingga aman diadaptasi secara komersial.
2. **Wajib Revisi IPIP-NEO-120 Indonesia:** Versi `ipip-neo-120-id-questions.json` dari repositori `Alheimsins` **tidak layak pakai langsung tanpa penyuntingan**. Minimal seluruh **10 item salah arti kritis** (`#012, #013, #019, #021, #044, #047, #103, #109, #114, #118`), **item typo/inkonsistensi pronomina**, serta **2 item bias politik AS** (`#028, #088`) dan opsi skala poin 3 harus direvisi dan diuji validitas/reliabilitasnya ulang pada sampel Indonesia.
3. **Pemanfaatan IPIP-NEO-300:** Apabila membutuhkan bank soal lebih besar (10 item per faset dibanding 4 item), gunakan pola siklis `mod 30` sebagai panduan pemetaan faset awal, lalu lengkapi berkas kunci resmi (`keyed` `plus`/`minus`) dari dokumentasi resmi IPIP sebelum mengaktifkannya di mesin skoring.
