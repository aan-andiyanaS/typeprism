# Rubrik Penulisan Soal Orisinal Anti-Bias & Anti-Plagiasi (`item-writing-rubric.md`)

> **Target Berkas:** `docs/knowledge-base/taxonomy/item-writing-rubric.md`  
> **Modul Terkait:** `knowledge-base` → `question-bank`, `scoring-engine`, `adaptive-flow`  
> **Konvensi Sumbu Terkunci:** `EI` (`E: θ < 0` ↔ `I: θ > 0`), `SN` (`S: θ < 0` ↔ `N: θ > 0`), `TF` (`T: θ < 0` ↔ `F: θ > 0`), `JP` (`J: θ < 0` ↔ `P: θ > 0`)  
> **Sumber Rujukan Utama:** `02-mbti-manual-ed3.md`, `08-larsen-buss-psychometrics.md`, `10-openstax-personality.md`, `11-open-datasets-notes.md`

---

## 1. Tujuan & Ruang Lingkup Operasional

Dokumen ini menetapkan standar operasional wajib bagi penulis soal, penyunting bahasa, dan validator otomatis untuk seluruh butir soal orisinal berbahasa Indonesia pada `src/data/questions/` (`mbti-core-48.json`, `mbti-adaptive-pool.json`, `mbti-quick-subset.json`, `best-fit-cards.json`) serta audit penyuntingan `ipip-neo-120-id.json`.

Rubrik ini dirancang untuk menyelesaikan kelemahan psikometrik instrumen kepribadian klasik—yaitu bias persetujuan (*acquiescence*), bias kepantasan sosial (*social desirability*), bias ingatan diri abstrak (*remembering-self*), pencemaran silang antar-dimensi (*cross-loading*), bias gender/usia/budaya (*Differential Item Functioning / DIF*), kebocoran hak cipta, dan kebingungan antara kondisi sesaat (*state*) dengan kecenderungan dasar (*trait*) (`02-mbti-manual-ed3.md#L129-L133`, `08-larsen-buss-psychometrics.md#L154-L163`, `10-openstax-personality.md#L164-L169`, `11-open-datasets-notes.md#L120-L121`).

---

## 2. Sembilan Pilar Aturan Penulisan Soal

### Pilar 1: Orisinalitas, Anti-Plagiasi, & Kepatuhan Lisensi

#### Landasan Sumber
- Instrumen resmi **MBTI®** (Form G/M/K/J) dilindungi hak cipta ketat dan dilarang disalin atau diterjemahkan mentah (`02-mbti-manual-ed3.md#L10-L13`; `SPEC-knowledge-base.md#L118-L126`).
- Koleksi **OEJTS** (*Open Extended Jungian Type Scales*) berlisensi **CC BY-NC-SA 4.0** (*NonCommercial-ShareAlike*), sehingga terlarang menyalin teks item OEJTS ke dalam bank soal aplikasi komersial maupun produk non-NC-SA; OEJTS hanya boleh dijadikan rujukan pola psikometrik (*cross-loading* & daya diskriminasi) (`11-open-datasets-notes.md#L17`, `11-open-datasets-notes.md#L266`).
- Koleksi **IPIP-NEO-120** berstatus **Public Domain** dengan struktur JSON berlisensi **MIT**, namun terjemahan Indonesia mentah dari repositori sumber mengandung **10 salah arti kritis**, bias sosio-politik AS, typo, dan inkonsistensi pronomina sehingga wajib diaudit sebelum rilis (`11-open-datasets-notes.md#L18`, `11-open-datasets-notes.md#L158-L186`, `11-open-datasets-notes.md#L267`).
- Item sumbangan publik (*crowdsourcing*, $n = 2.230$ di OEJTS) terbukti gagal karena terlalu gamblang (*extremely obvious*) dan keliru membedakan konsep S–N serta J–P (`11-open-datasets-notes.md#L27`).

#### Aturan Operasional
1. **WAJIB** menulis setiap soal MBTI, faset, fungsi kognitif, dan kartu *Best-Fit* secara **100% orisinal dari definisi operasional konstruk** (bukan menerjemahkan atau memarafrasakan kalimat soal MBTI® maupun pasangan kata OEJTS).
2. **DILARANG** menyalin langsung teks item OEJTS (mis. *"gets worn out by parties / gets fired up by parties"*) ke dalam berkas JSON bank soal.
3. **WAJIB** mencantumkan atribusi lisensi MIT (`Alheimsins/b5-johnson-120-ipip-neo-pi-r`) dan IPIP *Public Domain* pada metadata `ipip-neo-120-id.json`, sambil memperbaiki 10 item salah arti kritis (`#012, #013, #019, #021, #044, #047, #103, #109, #114, #118`), typo/pronomina, serta menyesuaikan konteks budaya item `#028` dan `#088` tanpa mengubah faset (`11-open-datasets-notes.md#L173-L214`, `11-open-datasets-notes.md#L267`).
4. **WAJIB** mengaudit setiap item baru terhadap seluruh item di `references/` dan `references-md/` untuk memastikan nol kemiripan frasa identik.

---

### Pilar 2: Kesetaraan Daya Tarik (*Comparable Attractiveness*)

#### Landasan Sumber
- Konstruksi MBTI Form M menggunakan pilihan paksa (*forced-choice*) yang memasangkan dua kutub dengan daya tarik sosial yang seimbang (*comparable attractiveness*) dan nilai netral agar responden memilih berdasarkan preferensi alami, bukan karena salah satu opsi terdengar lebih terpuji (`02-mbti-manual-ed3.md#L43`, `02-mbti-manual-ed3.md#L130`).
- Pada item bipolar maupun skenario *trade-off*, ketidakseimbangan daya tarik memicu distorsi respons *impression management* dan menggeser *difficulty/threshold* ($b$) menjauh dari titik tengah (`08-larsen-buss-psychometrics.md#L155`).

#### Aturan Operasional
1. **WAJIB** memastikan kedua kutub opsi pada `MBTI_BIPOLAR_6`, `MBTI_FORCED_CHOICE`, dan `BestFitCard` mempresentasikan **kompetensi, niat baik, dan nilai adaptif yang setara**.
2. **DILARANG** memasangkan sifat positif pada satu kutub dengan sifat negatif/*strawman* pada kutub lain (mis. *"terencana dan dapat diandalkan"* vs *"berantakan dan ceroboh"* — perhatikan pelajaran OEJTS di mana pasangan ekstrem seperti `organized / chaotic` atau `reckless / solid` memicu penilaian moral).
3. **WAJIB** menyetarakan **biaya peluang (*trade-off cost*)** di kedua sisi skenario adaptif: kedua opsi harus memiliki konsekuensi masuk akal di dunia nyata sehingga seseorang yang tidak punya preferensi kuat merasa kedua pilihan sama-sama masuk akal.
4. **DILARANG** memakai kata bermuatan emosional positif eksklusif di satu sisi saja (mis. *"kreatif, visioner, mendalam"* di N vs *"rutin, kaku, dangkal"* di S).

| Status | Contoh Kutub Kiri (`leftOption`) | Contoh Kutub Kanan (`rightOption`) | Alasan Evaluasi |
|---|---|---|---|
| **Ditolak** | *Menyusun rencana matang agar pekerjaan tidak kacau* | *Menunda keputusan dan membiarkan semuanya mengalir tanpa arah* | Tidak setara (*strawman* pada kutub P). |
| **Lolos** | *Menetapkan jadwal kerja sejak awal agar langkah terasa pasti dan terukur* | *Menjaga alur kerja tetap luwes agar mudah menyesuaikan perubahan informasi baru* | Kedua kutub bernilai fungsional dan positif (kepastian vs keluwesan). |

---

### Pilar 3: Netral Nilai & Anti-*Social Desirability*

#### Landasan Sumber
- Preferensi MBTI bersifat **non-evaluatif** dan netral secara adaptasi maupun kesehatan mental (*Clarity Does Not Imply Excellence*) (`02-mbti-manual-ed3.md#L13`, `02-mbti-manual-ed3.md#L43`, `02-mbti-manual-ed3.md#L133`).
- Bias *social desirability* terbagi menjadi **Self-Deceptive Enhancement** (keyakinan berlebih secara jujur namun bias terhadap citra diri positif) dan **Impression Management** (rekayasa sadar agar tampak baik di mata orang lain / *fake good*) (`08-larsen-buss-psychometrics.md#L155`, `08-larsen-buss-psychometrics.md#L193`).
- Instrumen standar mengendalikan *fake good* dengan item netral, model IRT 3-parameter, atau skala validitas (ala *Lie Scale 'L'* MMPI-2 dan BIDR) (`02-mbti-manual-ed3.md#L72`, `08-larsen-buss-psychometrics.md#L155`, `10-openstax-personality.md#L138`, `10-openstax-personality.md#L168`).
- Istilah awam seperti *Introvert* (sering disalahpahami sebagai pemalu/anti-sosial) dan *Judging* (disalahpahami sebagai suka menghakimi) memicu bias nilai jika muncul dalam soal (`02-mbti-manual-ed3.md#L172`).

#### Aturan Operasional
1. **DILARANG** menulis pernyataan yang mengukur **kecerdasan, integritas moral, etos kerja, atau kesehatan klinis** dalam item MBTI (mis. *"Saya selalu menepati janji"*, *"Saya sering berbohong"*, *"Saya mudah cemas hingga tak bisa beraktivitas"*). Pengukuran kestabilan emosi/kompetensi dipisahkan ke Big Five (`IPIP-NEO-120`), bukan dicampur ke dikotomi E–I, S–N, T–F, atau J–P (`02-mbti-manual-ed3.md#L13`, `10-openstax-personality.md#L228`).
2. **DILARANG** menyebut label tipe atau istilah teknis psikologi yang mengandung stigma awam di dalam teks soal (dilarang memakai kata *"introvert"*, *"ekstrovert"*, *"menghakimi"*, *"perfeksionis"*, *"dingin"*, *"baper"*, *"kaku"*, *"impulsif"*).
3. **WAJIB** membingkai preferensi pada nilai sosial yang diterima setara di masyarakat Indonesia:
   - Pada **T–F**, hindari membingkai T sebagai *"tidak punya perasaan/kejam"* atau F sebagai *"mudah dimanipulasi/lemah"*; bingkai sebagai **keadilan prinsip objektif vs keselarasan dampak personal**.
   - Pada **E–I**, hindari membingkai I sebagai *"kesepian/takut orang"* atau E sebagai *"dangkal/berisik"*; bingkai sebagai **pemulihan energi lewat ketenangan privat vs stimulasi interaksi**.
   - Pada **S–N**, hindari membingkai S sebagai *"kurang imajinatif"* atau N sebagai *"tidak membumi/mengawang"*; bingkai sebagai **pijakan fakta terverifikasi vs eksplorasi pola kemungkinan**.
   - Pada **J–P**, hindari membingkai J sebagai *"otoriter"* atau P sebagai *"pemalas/penunda"*; bingkai sebagai **kenyamanan pada kepastian tuntas vs keterbukaan opsi**.
4. **WAJIB** menghindari kata absolut superlatif yang memicu *Self-Deceptive Enhancement* atau *Lie Scale* (*"selalu sempurna"*, *"tidak pernah salah"*, *"selalu peduli pada semua orang"*).

---

### Pilar 4: Keseimbangan Polaritas & Anti-*Acquiescence*

#### Landasan Sumber
- Bias *acquiescence* (*yea-saying*—kecenderungan menyetujui pernyataan apa pun tanpa menimbang isi) dan *extreme responding* merupakan sumber distorsi sistematis pada data laporan mandiri (*S-Data*) (`08-larsen-buss-psychometrics.md#L155`, `08-larsen-buss-psychometrics.md#L193`).
- Analisis `IPIP-NEO-120` menunjukkan distribusi item `plus`/`minus` yang tidak simetris pada domain tertentu (mis. Agreeableness `7 plus / 17 minus`, Extraversion `18 plus / 6 minus`) sehingga rentan terdistorsi oleh *acquiescence* jika diadopsi mentah sebagai pola penulisan soal MBTI (`11-open-datasets-notes.md#L129-L137`).
- Penggunaan skala genap tanpa titik tengah untuk item MBTI, disertai tombol *"Tergantung Situasi"* di luar garis skala, mencegah *survey satisficing* (klik angka tengah sebagai pelarian aman) sekaligus memisahkan ambiguitas kontekstual dari skor netral mati (`SPEC-question-bank.md#L187`, `SPEC-scoring-engine.md#L96`, `PRD.md#L94-L97`).

#### Aturan Operasional
1. **Keseimbangan Polaritas Ketat 50:50:**
   - Pada `mbti-core-48.json` (12 item per dikotomi), **WAJIB** membagi tepat **6 item `polarity: +1`** (skor tinggi mengarah ke kutub kanan: `I / N / F / P`) dan **6 item `polarity: -1`** (skor tinggi mengarah ke kutub kiri: `E / S / T / J`) (`SPEC-question-bank.md#L91-L92`, `SPEC-question-bank.md#L172`, `SPEC-question-bank.md#L185`).
   - Setiap sub-faset (`EI_F1..JP_F5`, minimal 2 item di bank inti) **WAJIB** memiliki minimal **1 item `polarity: +1`** dan **1 item `polarity: -1`**.
   - Pada `mbti-adaptive-pool.json`, `MBTI_BIPOLAR_6` dan `MBTI_FORCED_CHOICE` **WAJIB mengunci `polarity: 1`** dengan `leftOption` = kutub kiri (`E/S/T/J`), `rightOption` = kutub kanan (`I/N/F/P`), serta memisahkan bobot fungsi menjadi `leftFunctionWeights` dan `rightFunctionWeights` (`SPEC-question-bank.md#L106-L129`).
2. **Larangan Negasi Ganda & Pembalikan Mekanis:**
   - **DILARANG** membuat item polaritas berlawanan hanya dengan menempelkan kata *"tidak"* atau *"jarang"* di depan item yang sudah ada (mis. *"Saya tidak jarang menghindari..."*), karena kalimat negatif ganda memicu salah baca dan *measurement error*.
   - **WAJIB** merumuskan kutub berlawanan dengan **perilaku afirmatif positif yang mendeskripsikan kutub lawan** secara langsung (mis. kutub E: *"Saya langsung melontarkan gagasan sambil berdiskusi"* vs kutub I: *"Saya mematangkan gagasan dalam pikiran sebelum mengucapkannya"*).
3. **Disiplin Skala:**
   - Seluruh item MBTI (`MBTI_LIKERT_6`, `MBTI_BIPOLAR_6`, `MBTI_FORCED_CHOICE`) **DILARANG** memakai skala ganjil (5 atau 7 poin); opsi *"Tergantung Situasi"* tidak boleh ditulis sebagai pilihan teks di dalam `prompt`/`options`, melainkan ditangani oleh antarmuka di luar garis skala (`SPEC-question-bank.md#L187`).
   - Item `IPIP_LIKERT_5` **WAJIB** mempertahankan skala 5 poin baku dan kunci `plus`/`minus` asli IPIP-NEO-120, dengan perbaikan redaksi opsi poin 3 dari *"Antara Akurat Ataupun Tidak Akurat"* menjadi **`"Netral"`** sesuai `IPIP_SCALE_5_LABELS` (`SPEC-question-bank.md#L73-L79`, `11-open-datasets-notes.md#L142`, `11-open-datasets-notes.md#L214`).

---

### Pilar 5: Pembeda di Titik Tengah ($\text{IRT } \theta = 0$) & Anti-*Cross-Loading*

#### Landasan Sumber
- Dalam MBTI Form M berbasis *Item Response Theory (IRT)*, *Test Information Function (TIF)* dan *Test Standard Error (TSE)* membuktikan bahwa **presisi penentuan tipe tertinggi justru berada di sekitar titik potong $\theta = 0$** tempat batas kedua kutub dikotomi berada (`02-mbti-manual-ed3.md#L94`, `02-mbti-manual-ed3.md#L132`).
- Kritik utama psikometri terhadap MBTI adalah bahwa sifat kepribadian berdistribusi mendekati kurva normal (bukan bimodal), sehingga individu di sekitar median paling rentan berpindah kategori saat uji ulang (*test-retest*) dan memerlukan item berdaya pembeda tinggi di zona tengah (`08-larsen-buss-psychometrics.md#L162`, `08-larsen-buss-psychometrics.md#L198`).
- Data empiris **OEJTS** ($n = 25.568$) memperlihatkan dua pelajaran krusial (`11-open-datasets-notes.md#L42-L121`):
  1. Banyak deskriptor MBTI populer mengalami ***cross-loading* parah** antar-dikotomi: misalnya *people-oriented / task-oriented* memuat hampir setara di I–E (`1.23I`) dan F–T (`1.10T`); *practical / dreamy* memuat lebih tinggi di F–T (`0.88F`) dan J–P (`0.76P`) daripada targetnya S–N (`0.70N`); *literal / poetic* jauh lebih dominan di F–T (`1.02F`) dibanding S–N (`0.64N`).
  2. Dikotomi **S–N adalah dimensi paling sulit dibedakan secara empiris** (maksimum selisih rata-rata OEJTS hanya `0.75N`, nol item menembus `1.05`). Indikator S–N paling murni berfokus pada **perhatian terhadap detail fakta/kronologi vs makna interpretatif**, **pertanyaan *apa/siapa/kapan* vs *mengapa***, **orientasi masa kini vs masa depan**, serta **observasi empiris vs kerangka teoretis** (`11-open-datasets-notes.md#L49`, `11-open-datasets-notes.md#L72-L85`, `11-open-datasets-notes.md#L121`).

#### Aturan Operasional
1. **Target Kalibrasi Parameter Awal (*Expert-Initialized Priors*):**
   - Untuk `mbti-adaptive-pool.json` (`MBTI_FORCED_CHOICE` & `MBTI_BIPOLAR_6` pendalaman zona *borderline*), wajib menargetkan daya pembeda tinggi **$a \ge 1.2$** dan lokasi ambang dekat titik tengah **$|b| \le 0.6$** (untuk `2PL`) atau rata-rata ambang $b[0..4]$ terpusat di sekitar $0$ dengan urutan naik ketat $b_0 < b_1 < b_2 < b_3 < b_4$ (untuk `GRM`) (`SPEC-question-bank.md#L103`, `SPEC-question-bank.md#L128`, `SPEC-question-bank.md#L174`, `SPEC-question-bank.md#L184`).
   - Untuk `mbti-core-48.json`, rentang kesulitan item disebar seimbang (mencakup $|b| \le 1.2$) namun minimal **50% item inti per dikotomi** harus memiliki fokus informasi kuat di dekat $\theta \in [-0.7, +0.7]$.
2. **Desain Dilema Titik Tengah ($\theta \approx 0$):**
   - Hindari item "mudah" yang hanya memisahkan tipe ekstrem (mis. *"Saya suka pesta besar setiap malam"* hanya memisahkan E sangat tinggi; orang moderat akan bingung).
   - Gunakan **situasi dilema *trade-off* sumber daya terbatas** (waktu, perhatian, energi, kriteria keputusan) yang memaksa responden memilih prioritas ketika kedua opsi sama-sama menarik: *ketika waktu mepet, apakah Anda memprioritaskan ketepatan logika atau dampak ke perasaan tim?*
3. **Larangan Keras *Cross-Loading* Antar-Dikotomi:**
   - **Setiap item hanya boleh menargetkan 1 dikotomi primer (`dichotomy`) dan 1 sub-faset (`facetId`).** Penulis wajib menguji secara mental: *"Jika seseorang bertipe `INFP` vs `INTP` (berbeda di T–F) atau `ENFJ` vs `INFJ` (berbeda di E–I) menjawab item ini, apakah jawaban mereka bisa bias oleh dikotomi non-target?"*
   - Daftar jebakan *cross-loading* yang **WAJIB DIHINDARI**:

| Jebakan Item Campuran | Bocor ke Dikotomi Lain | Pengganti Fokus Tunggal yang Bersih |
|---|---|---|
| *"Berorientasi orang vs berorientasi tugas"* (target E–I) | Bocor keras ke **F–T** (`1.10T`) | Fokus E–I murni pada **sumber pengisian energi & tempo bicara vs menyimak** saat berinteraksi. |
| *"Praktis vs suka berkhayal/puitis"* (target S–N) | Bocor keras ke **F–T** (`0.88–1.02F`) dan **J–P** (`0.76P`) | Fokus S–N murni pada **pengolahan informasi**: urutan fakta konkret (*apa/kapan*) vs pencarian pola makna (*mengapa*). |
| *"Nyaman dengan emosi vs tidak nyaman dengan emosi"* (target F–T) | Beririsan moderat dengan **I–E** (`0.55I`) | Fokus F–T murni pada **kriteria penimbangan keputusan**: konsistensi prinsip objektif vs pertimbangan nilai & dampak relasional. |
| *"Spontan vs terjadwal"* dengan nada pesta/luar rumah (target J–P) | Bocor ke **I–E** (`0.57E`) | Fokus J–P murni pada **sikap terhadap penutupan keputusan & kelenturan rencana** (bisa dijalani baik oleh Introvert maupun Extravert). |

4. **Aturan Khusus Penulisan Skala S–N:**
   - Karena rentang pembeda S–N paling sempit, **WAJIB** memfokuskan minimal 80% item S–N pada empat pembeda kognitif bersih: (a) menceritakan *kronologi kejadian nyata* vs *makna/pola di balik kejadian*; (b) kebutuhan informasi *siapa/apa/kapan/di mana* vs *mengapa/bagaimana polanya*; (c) fokus *realitas saat ini* vs *proyeksi kemungkinan masa depan*; (d) belajar lewat *contoh empiris langsung* vs *kerangka teori/konsep* (`11-open-datasets-notes.md#L74-L79`, `11-open-datasets-notes.md#L121`).
   - **DILARANG** mengukur N semata lewat kata *"menyukai seni/puisi"* karena item artistik sering tertukar ke domain F (`11-open-datasets-notes.md#L81`).

---

### Pilar 6: Perilaku Konkret & Anti-*Remembering-Self*

#### Landasan Sumber
- Pendekatan psikologi disposisional (*Act Frequency Approach*) dan prinsip agregasi menuntut pengukuran berdasarkan **tindakan nyata yang teramati dan berulang**, bukan label sifat abstrak (*"Saya orang yang analitis"*) yang rentan terhadap ilusi diri (*remembering-self*) dan efek *framing* (`08-larsen-buss-psychometrics.md#L60`, `08-larsen-buss-psychometrics.md#L153`, `10-openstax-personality.md#L169`, `PRD.md#L125`).
- Pernyataan samar yang berlaku umum (*Barnum statements*) tidak memiliki nilai diagnostik dan mengaburkan perbedaan antar-individu (`08-larsen-buss-psychometrics.md#L157`, `08-larsen-buss-psychometrics.md#L194`).
- Manual MBTI mewajibkan tingkat keterbacaan setara kelas 7 (*Fry readability*) dan melarang idiom atau kosakata sulit yang menyulitkan pembaca umum atau penutur lintas latar belakang (`02-mbti-manual-ed3.md#L130`, `02-mbti-manual-ed3.md#L174`). Audit `IPIP-NEO-120` menunjukkan kerusakan makna akibat penerjemahan idiom literal (mis. *take charge*, *a good fight*, *on the go*, *get back at*) serta inkonsistensi pronomina `-ku` vs `saya` (`11-open-datasets-notes.md#L165`, `11-open-datasets-notes.md#L177-L185`).

#### Aturan Operasional
1. **Gunakan Struktur *Jika–Maka* / Perilaku Teramati (*Act-Based*), Bukan Klaim Sifat:**
   - **DILARANG** menulis item berformat kata sifat generik: *"Saya adalah orang yang teratur / kreatif / logis / empatik"*.
   - **WAJIB** menggunakan rumus **Situasi Spesifik + Respons Perilaku Teramati** (terinspirasi tanda tangan perilaku CAPS *"if... then..."* Mischel dan *Act Frequency*): *apa yang dilakukan, dikatakan, atau diprioritaskan responden ketika menghadapi kejadian konkret?* (`08-larsen-buss-psychometrics.md#L60`, `08-larsen-buss-psychometrics.md#L123`).
2. **Bebas *Barnum Statements*:**
   - **DILARANG** menulis kalimat yang disetujui hampir semua orang (mis. *"Kadang saya butuh waktu sendiri, tetapi di lain waktu saya juga senang bersama teman"*). Setiap item harus membedakan arah preferensi secara tajam.
3. **Standar Bahasa Indonesia Baku, Ringkas, & Konsisten:**
   - **Pronomina konsisten:** Seluruh item orang pertama (`MBTI_LIKERT_6`, `IPIP_LIKERT_5`) wajib memakai **`"saya"`** (dilarang mencampur `-ku` atau `aku`). Pada skenario `MBTI_BIPOLAR_6` / `MBTI_FORCED_CHOICE`, gunakan sapaan netral atau konstruksi infinitif yang konsisten dalam satu item (`11-open-datasets-notes.md#L165`).
   - **Panjang kalimat & keterbacaan:** Maksimal **18–25 kata** per `prompt` atau `scenario`, dan **8–16 kata** per opsi kutub (`leftOption`/`rightOption`). Gunakan kalimat aktif langsung (hindari anak kalimat bertumpuk).
   - **Bebas idiom terjemahan:** Dilarang menggunakan terjemahan harfiah idiom asing atau kata serapan teknis yang ambigu; gunakan Bahasa Indonesia alami sesuai EYD/KBBI (`11-open-datasets-notes.md#L175-L260`).

| Status | Contoh Pernyataan | Diagnosis |
|---|---|---|
| **Ditolak** | *Saya adalah pemikir mendalam yang lebih menyukai ide-ide besar daripada hal-hal remeh.* | Abstrak (*remembering-self*), tidak setara (*"mendalam"* vs *"remeh"*), bias nilai. |
| **Lolos** | *Saat membaca buku panduan alat baru, saya langsung memeriksa pola kerja umumnya dulu sebelum melihat daftar langkah teknis per tombol.* | Perilaku konkret, situasi jelas, netral nilai, menguji N vs S tanpa jargon. |

---

### Pilar 7: Pencegahan *Differential Item Functioning* (DIF) Gender, Usia, & Budaya

#### Landasan Sumber
- Dalam pengembangan **MBTI Form M**, analisis **DIF** (*Mantel-Haenszel delta* dan *TCC*) memastikan setiap butir item berfungsi setara lintas gender dan usia sehingga **bobot gender terpisah pada skala T–F resmi dihapus** (`02-mbti-manual-ed3.md#L77`, `02-mbti-manual-ed3.md#L131`).
- Literatur empiris mencatat perbedaan rata-rata gender pada dimensi tertentu seperti minat *People–Things* ($d = 0.93\text{–}1.35$), *Empathizing–Systemizing*, dan *tender-mindedness* ($d = -0.97$) (`08-larsen-buss-psychometrics.md#L133`, `08-larsen-buss-psychometrics.md#L181`), serta aturan hukum ketenagakerjaan melarang *gender/race norming* (`08-larsen-buss-psychometrics.md#L167`, `08-larsen-buss-psychometrics.md#L233`). Oleh sebab itu, item T–F tidak boleh menunggangi stereotip peran gender (mis. mengaitkan T dengan mesin/olahraga keras dan F dengan pengasuhan/tangisan) yang memicu bias DIF.
- Dari sisi usia, MBTI standar ditujukan untuk usia $\ge 14$ tahun hingga dewasa/lansia (`02-mbti-manual-ed3.md#L26`, `02-mbti-manual-ed3.md#L174`), sementara riset perkembangan menunjukkan kenaikan normatif *Agreeableness* dan *Conscientiousness* serta penurunan *Neuroticism* seiring kedewasaan (*maturity principle*) (`08-larsen-buss-psychometrics.md#L170`, `10-openstax-personality.md#L134`). Item tidak boleh mengacaukan kematangan usia atau fase hidup dengan preferensi dasar.
- Dari sisi budaya Indonesia, item harus menghindari referensi sosio-politik AS (*liberal/conservative*), perilaku sensitif norma agama/hukum lokal (*minum alkohol*), serta fasilitas geografis/ekonomi terbatas (mis. *museum seni*, *pesta koktail*, *kapal pesiar*) (`10-openstax-personality.md#L95-L96`, `11-open-datasets-notes.md#L180`, `11-open-datasets-notes.md#L190-L196`).

#### Aturan Operasional
1. **Anti-DIF Gender (Khususnya Skala T–F & E–I):**
   - **DILARANG** memakai konteks maskulin/feminin stereotipikal sebagai proksi preferensi (mis. *"memperbaiki mesin motor vs merawat teman yang sakit"*, *"mudah menangis saat menonton film"*, *"membentak rekan di lapangan"*).
   - **WAJIB** menggunakan situasi universal lintas gender: rapat keputusan, pembagian tugas proyek, menanggapi kritik kerja/tugas, memilih prioritas aturan vs pengecualian kasus pribadi.
   - **DILARANG** menerapkan skoring atau bobot berbeda berdasarkan gender (`02-mbti-manual-ed3.md#L131`).
2. **Anti-DIF Usia (Rentang $\ge 14$ Tahun hingga Lansia):**
   - **DILARANG** memakai konteks khusus satu kelompok umur saja tanpa padanan umum (mis. *"saat rapat direksi"*, *"ketika mengasuh cucu"*, *"saat ujian skripsi"*). Gunakan kata payung inklusif seperti *"tugas kelompok/kerja"*, *"rencana akhir pekan"*, *"proyek bersama"*, atau *"keputusan sehari-hari"*.
   - **DILARANG** mengaitkan **J** dengan *"kepatuhan pada aturan orang tua/atasan"* atau **P** dengan *"memberontak/bermain-main"*, agar perbedaan kedewasaan usia (*maturity principle*) tidak terbaca sebagai pergeseran J–P atau T–F.
   - **DILARANG** memakai slang generasi tertentu yang cepat usang (*"FOMO"*, *"healing"*, *"gabut"*, *"skena"*).
3. **Anti-DIF Budaya, Ekonomi, & Sosial Indonesia:**
   - Gunakan situasi yang mudah dibayangkan oleh pelajar SMA, mahasiswa, pekerja kantoran, pekerja lapangan, maupun wirausaha di berbagai kota/daerah Indonesia (hindari referensi *"pesta koktail"*, *"galeri seni mewah"*, *"liburan ke luar negeri"*, *"partai liberal/konservatif"*, atau *"minum-minum"*).
   - Pada budaya kolektivis seperti Indonesia (`10-openstax-personality.md#L95`, `10-openstax-personality.md#L179`), berhati-hatilah dalam menulis item **E–I** dan **T–F** agar **kesopanan sosial normatif** (*menjaga tata krama di forum*) tidak salah terukur sebagai preferensi **F** atau **E**. Pancinglah preferensi internal atau alasan di balik keputusan ketika tata krama tidak memaksa.

---

### Pilar 8: Konstruksi Pasangan Kontras (`contrastPairId`)

#### Landasan Sumber
- Deteksi *careless responding* (pengisian asal-asalan) dan inkonsistensi respons pada asesmen *self-report* dilakukan menggunakan item kontrol/duplikat berpasangan maupun skala infrekuensi (`08-larsen-buss-psychometrics.md#L156`, `08-larsen-buss-psychometrics.md#L193`).
- Dalam `SPEC-question-bank.md` dan `SPEC-scoring-engine.md`, mekanisme *Validity Guard* menggunakan field `contrastPairId` yang saling menunjuk balik secara simetris untuk mendeteksi kontradiksi tajam antar-pasangan item berlawanan (`SPEC-question-bank.md#L94`, `SPEC-question-bank.md#L172`, `SPEC-question-bank.md#L183`, `SPEC-scoring-engine.md#L195`, `SPEC-scoring-engine.md#L249`).

#### Aturan Operasional
1. **Kuota & Simetri Referensial:**
   - `mbti-core-48.json` **WAJIB** memiliki minimal **6 pasang `contrastPairId`** lintas 4 dikotomi (minimal `2` pasang `SN`, `2` pasang `TF`, `1` pasang `EI`, `1` pasang `JP` = 12 item) (`SPEC-question-bank.md#L172`).
   - Tautan **WAJIB simetris**: jika item `A` memiliki `contrastPairId: "B"`, maka item `B` wajib memiliki `contrastPairId: "A"`, berada pada **`dichotomy` yang sama**, idealnya pada **`facetId` dan `contextTag` yang sama**, serta memiliki **`polarity` berlawanan** (`+1` vs `-1`).
2. **Prinsip Semantik Anti-Duplikasi Mekanis:**
   - Kedua item dalam pasangan kontras **TIDAK BOLEH** hanya menjadi negasi tata bahasa satu sama lain (karena mudah disadari dan menjengkelkan responden, sekaligus membocorkan pola cek validitas).
   - Sebaliknya, keduanya harus memotret **dua sisi koin perilaku dari faset yang sama dalam situasi paralel yang setara**.
3. **Ambang Kontradiksi yang Adil:**
   - Karena manusia dapat berubah di konteks berbeda (*situational specificity*), pasangan kontras wajib berbagi `contextTag` yang sama (mis. sama-sama `WORK` atau sama-sama `DECISION`) agar selisih ekstrem (mis. skor `6` pada item `+1` dan skor `6` pula pada item `-1` setelah skala mentah) benar-benar menandakan ketidakkonsistenan respons atau pengisian acak, bukan sekadar perbedaan konteks kerja vs santai.

| Item A (`polarity: -1`, `EI_F2`, `SOCIAL`) | Item B (`polarity: +1`, `EI_F2`, `SOCIAL`) | Mengapa Pasangan Ini Valid? |
|---|---|---|
| *"Setelah menghadiri acara kumpul bersama banyak orang selama berjam-jam, energi saya justru terasa terisi ulang dan bersemangat."* (`EI_CORE_03`, `contrastPairId: "EI_CORE_09"`) | *"Sesudah berada di tengah keramaian cukup lama, saya perlu menyisihkan waktu tenang sendirian agar tenaga mental saya pulih kembali."* (`EI_CORE_09`, `contrastPairId: "EI_CORE_03"`) | Konteks identik (`SOCIAL`, acara ramai), polaritas berlawanan (`-1` vs `+1`), redaksi alami tanpa negasi mekanis, setara daya tariknya. |

---

### Pilar 9: Pemisahan Item *State* vs *Trait*

#### Landasan Sumber
- Psikologi kepribadian modern menegaskan bahwa perilaku ($B$) adalah fungsi interaksi sifat dan situasi ($B = f(P \times S)$), dan sifat memanifestasikan diri sebagai **distribusi kepadatan keadaan (*density distributions of states*)** dari waktu ke waktu; pengukuran pada satu momen tunggal (*occasion noise*) rentan bias jika tidak diagregasi atau dipisahkan konteksnya (`08-larsen-buss-psychometrics.md#L69-L70`, `08-larsen-buss-psychometrics.md#L153`, `08-larsen-buss-psychometrics.md#L195`, `PRD.md#L126`).
- Bukti empiris MBTI Manual menunjukkan bahwa **29%** sampel pelatih memverifikasi tipe berbeda dari skor kuesioner; penyebab utamanya adalah **penguasaan tugas pekerjaan yang tidak sesuai preferensi alami (32,5%)** dan **tekanan budaya organisasi (22,7%)** (`02-mbti-manual-ed3.md#L119`, `02-mbti-manual-ed3.md#L158`, `02-mbti-manual-ed3.md#L172`).
- Di bawah **stres berat/kronis**, individu mengalami erupsi fungsi inferior (*in the grip* / *out-of-character*), misalnya tipe logis tiba-tiba meledak secara emosional atau tipe visioner terobsesi detail sensorik negatif (`02-mbti-manual-ed3.md#L54`, `02-mbti-manual-ed3.md#L144-L147`). Selain itu, kondisi depresi/kecemasan akut atau krisis hidup sementara mendistorsi hasil inventori (`02-mbti-manual-ed3.md#L163`, `02-mbti-manual-ed3.md#L173`).

#### Aturan Operasional
1. **Penanda Waktu & Pembingkaian Kebiasaan Jangka Panjang (*Trait Framing*):**
   - Item pengukuran preferensi dasar (`GENERAL`, `SOCIAL`, `DECISION`) **DILARANG** memakai penanda waktu sesaat (*"hari ini"*, *"minggu ini"*, *"belakangan ini"*, *"saat ini saya merasa..."*).
   - **WAJIB** menggunakan pembingkaian kecenderungan berulang dan bebas paksaan peran: frasa seperti *"secara alami cenderung..."*, *"dalam situasi bebas aturan ketat..."*, *"pola yang paling terasa seperti diri saya sendiri adalah..."*, *"biasanya ketika punya keleluasaan memilih..."*.
2. **Isolasi Konteks Kerja (`WORK`) vs Pilihan Pribadi (`GENERAL`/`SOCIAL`):**
   - Mengingat 55,2% kesalahan ketik awal berasal dari tuntutan kerja (32,5%) dan budaya kantor (22,7%), item bertag `WORK` harus menanyakan **cara bekerja yang paling nyaman/alami jika diberi kebebasan mengatur metode sendiri**, bukan sekadar *"apa yang harus Anda lakukan demi memenuhi SOP atasan"*.
   - **Larangan Situasi Kuat (*Strong Situation*):** Jangan menulis skenario di mana aturan hukum, sopan santun ketat, atau prosedur darurat memaksa semua orang bertindak sama (mis. *"Ketika alarm kebakaran berbunyi, saya mengikuti jalur evakuasi"* → tidak mengukur J–P). Pilih **situasi lemah/ambigu (*weak situation*)** di mana variasi preferensi individu bebas muncul (`08-larsen-buss-psychometrics.md#L69`).
3. **Pemisahan Ketat Item Konteks Stres (`STRESS`):**
   - Item dengan `contextTag: 'STRESS'` digunakan secara terarah untuk mendeteksi pola respons tekanan dan memberi sinyal bobot ke fungsi kognitif / risiko *in the grip*, dan **proporsinya dalam bank inti dibatasi (maksimal 2 item per dikotomi / ≤ 20% bank inti)** agar skor *trait* utama tidak terdistorsi oleh *state* kelelahan sesaat.
   - Item `STRESS` wajib secara eksplisit memisahkan kondisi tertekan (*"Ketika beban tenggat menumpuk dan energi saya hampir habis..."*) agar tidak bercampur dengan item kondisi normal (`GENERAL`/`DECISION`).
   - Pada `IPIP_LIKERT_5`, tidak dilakukan modifikasi konstruk *state/trait*, namun integrasi aplikasi tetap membaca `MoodContext` dan `RoleMaskingContext` awal untuk menandai kemungkinan bias afek negatif (*Neuroticism* / *in the grip* / *falsification of type*) saat menafsirkan hasil (`PRD.md#L87-L90`, `SPEC-scoring-engine.md#L139-L140`).

---

## 3. Matriks Kepatuhan per Tipe Item (`question-bank`)

Setiap format item dalam `SPEC-question-bank.md#L85-L156` wajib memenuhi kombinasi aturan spesifik berikut:

| Tipe Item | Fokus Desain Utama | Aturan Wajib Spesifik | Batasan Teknis & Skala |
|---|---|---|---|
| **`MBTI_LIKERT_6`** *(Mayoritas `mbti-core-48`)* | Mengukur 1 sub-faset (`facetId`) melalui perilaku berulang sehari-hari | Bebas negasi ganda; pronomina `"saya"`; bebas *Barnum*; 50:50 `polarity: +1/-1` per dikotomi | Skala **genap 6 poin** (`EVEN_SCALE_6_LABELS`); `functionWeights` (0..1) ikut kalimat `prompt`; parameter GRM $a > 0$, $b_0 < b_1 < b_2 < b_3 < b_4$ |
| **`MBTI_BIPOLAR_6`** *(Inti & Adaptif)* | Mempertentangkan dua kutub faset dalam 1 `scenario` netral | Kedua kutub (`leftOption`, `rightOption`) wajib setara daya tariknya, panjang kata seimbang ($\pm 3$ kata), tanpa label moral | Skala **genap 6 poin**; wajib **`polarity: 1`** (`left` = kiri `E/S/T/J`, `right` = kanan `I/N/F/P`); bobot dipisah ke `leftFunctionWeights` & `rightFunctionWeights` |
| **`MBTI_FORCED_CHOICE`** *(Mayoritas `mbti-adaptive-pool`)* | Memecah kebuntuan di titik tengah ($\theta \approx 0$) saat skor *Slight* / $\text{SE}$ tinggi | Skenario *trade-off* sumber daya terbatas (situasi lemah/ambigu); kedua opsi bernilai positif dengan biaya peluang seimbang | Pilihan biner `A` vs `B` (ditambah tombol eksternal *Tergantung Situasi*); wajib **`polarity: 1`** & pisah `leftFunctionWeights`/`rightFunctionWeights`; $a \ge 1.2$, $|b| \le 0.6$ |
| **`BestFitCard`** *(`best-fit-cards.json`)* | Verifikasi pasca-tes antara *Reported Type* dan *Best-Fit Type* (minimal 2 kartu per dikotomi) | Mendeskripsikan kontras nyata cara kerja dua kutub + `functionContrastHint` + `stressContrastHint` secara non-patologis & netral nilai | Bahasa deskriptif setara di `leftDescription` dan `rightDescription`; dilarang menyalin profil buku berhak cipta |
| **`IPIP_LIKERT_5`** *(`ipip-neo-120-id.json`)* | Pengukuran Big Five (5 domain × 30 faset utuh) pada Mode Mendalam | Pertahankan keutuhan 120 item & arah `keyed`; wajib perbaiki **10 salah arti kritis**, 4 bias budaya/politik AS, typo, pronomina `-ku`→`saya` | Skala **ganjil 5 poin** baku (`IPIP_SCALE_5_LABELS`); label poin 3 wajib `"Netral"` |

---

## 4. Checklist Audit Pra-Rilis (Gerbang Lolos / Revisi / Tolak)

Sebelum butir soal dimasukkan ke `mbti-core-48.json`, `mbti-adaptive-pool.json`, atau `best-fit-cards.json`, editor wajib menjalankan audit 10 butir berikut. **Satu saja jawaban "Tidak" pada butir kritis (`#1`, `#2`, `#4`, `#6`, `#8`) memaksa item berstatus DITOLAK/REVISI WAJIB:**

| No | Kriteria Audit Operasional | Pertanyaan Verifikasi | Target Lulus |
|---|---|---|---|
| **1** | **Anti-Plagiasi** | Apakah kalimat ditulis 100% baru dari definisi konstruk tanpa menyalin/menerjemahkan langsung MBTI® maupun OEJTS? | **Ya (Wajib 100%)** |
| **2** | **Kemurnian Konstruk (*Anti-Cross-Loading*)** | Apakah item hanya mengukur 1 `dichotomy` dan 1 `facetId` target tanpa bocor ke dikotomi lain (terutama S–N bebas bias F/P dan E–I bebas bias T–F)? | **Ya (Wajib)** |
| **3** | **Comparable Attractiveness** | Pada item bipolar/*forced-choice*, apakah kedua kutub sama-sama menarik, fungsional, dan bebas opsi *strawman*? | **Ya (Wajib)** |
| **4** | **Netral Nilai (*Anti-Social Desirability*)** | Apakah item bebas dari konotasi kompetensi/moral/patologi klinis, bebas jargon berstigma (*introvert/judging*), dan tidak memicu *fake good*? | **Ya (Wajib)** |
| **5** | **Keseimbangan Polaritas (*Anti-Acquiescence*)** | Apakah item ditulis secara afirmatif (tanpa negasi ganda) dan menjaga kuota bank inti tepat 50:50 (`+1` vs `-1`) per dikotomi & per faset? | **Ya (Wajib)** |
| **6** | **Pembeda Titik Tengah ($\theta \approx 0$)** | Apakah item menguji dilema realistis di zona abu-abu (bukan hanya tipe ekstrem), dengan prior $a \ge 1.2$ dan $|b| \le 0.6$ untuk pool adaptif? | **Ya (Wajib untuk Adaptif)** |
| **7** | **Perilaku Konkret (*Anti-Remembering-Self*)** | Apakah item menggambarkan perilaku/keputusan teramati (*siapa berbuat apa dalam situasi apa*) alih-alih klaim sifat abstrak atau *Barnum statement*? | **Ya (Wajib)** |
| **8** | **Bebas DIF Gender, Usia, & Budaya** | Apakah skenario berlaku netral bagi pria/wanita, usia $\ge 14$ tahun s.d. lansia, beragam profesi, dan relevan dengan konteks budaya Indonesia? | **Ya (Wajib)** |
| **9** | **Pemisahan *State* vs *Trait*** | Apakah item menghindari situasi kuat (*strong situation*) dan kata waktu sesaat, serta memisahkan konteks kerja (`WORK`) atau tekanan (`STRESS`) secara eksplisit? | **Ya (Wajib)** |
| **10** | **Pasangan Kontras & Bahasa** | Jika ber-`contrastPairId`, apakah tautan simetris pada konteks yang sama tanpa duplikasi mekanis? Apakah panjang kalimat ringkas, baku KBBI, dan konsisten memakai `"saya"`? | **Ya (Wajib)** |

---

## 5. Daftar Sitasi Sumber Terverifikasi

1. `02-mbti-manual-ed3.md#L10-L13` — Ruang lingkup Manual Edisi ke-3 dan posisi konseptual MBTI sebagai *type-sorter* non-evaluatif.
2. `02-mbti-manual-ed3.md#L26`, `#L35`, `#L130`, `#L163`, `#L174` — Batas usia ($\ge 14$ tahun), keterbacaan setara kelas 7 (*Fry readability*), format *forced-choice*, serta kendala idiom ESL dan konteks klinis/budaya.
3. `02-mbti-manual-ed3.md#L43`, `#L59`, `#L133` — Prinsip non-evaluatif (*Clarity Does Not Imply Excellence*) dan *Preference Clarity Index (PCI)*.
4. `02-mbti-manual-ed3.md#L54`, `#L144-L147` — Dinamika stres sedang vs erupsi fungsi inferior (*in the grip*).
5. `02-mbti-manual-ed3.md#L72`, `#L77`, `#L94`, `#L131-L132` — Model 3PL IRT Form M, penempatan presisi *TIF/TSE* di sekitar titik tengah $\theta = 0$, dan penghapusan bobot gender terpisah melalui analisis DIF (*Mantel-Haenszel delta* & *TCC*).
6. `02-mbti-manual-ed3.md#L119`, `#L158`, `#L172` — Kesenjangan *reported vs best-fit type* akibat tuntutan pekerjaan (32,5%), budaya organisasi (22,7%), dan salah tafsir istilah awam (*Introvert*, *Judging*).
7. `08-larsen-buss-psychometrics.md#L60`, `#L69-L70`, `#L123` — *Act Frequency Approach*, interaksi $B = f(P \times S)$ (situasi kuat vs lemah), *density distributions of states* (Fleeson), dan sistem CAPS (*"if... then..."*).
8. `08-larsen-buss-psychometrics.md#L133`, `#L167`, `#L181`, `#L233` — Meta-analisis perbedaan gender (*People–Things*, *Empathizing–Systemizing*, *tender-mindedness*) serta larangan *race/gender norming*.
9. `08-larsen-buss-psychometrics.md#L153-L163`, `#L170`, `#L193-L198` — Prinsip agregasi Spearman-Brown, *response sets* (*acquiescence*, *extreme responding*, *social desirability* / BIDR *SDE vs IM*, *carelessness*), *Barnum statements*, *maturity principle*, serta kritik distribusi normal atas *cutoff* median MBTI.
10. `10-openstax-personality.md#L45-L48`, `#L165` — Definisi operasional, reliabilitas, dan validitas.
11. `10-openstax-personality.md#L95-L96`, `#L102`, `#L169`, `#L179` — Individualisme vs kolektivisme, pendekatan *combined* lintas budaya, *Fundamental Attribution Error*, dan efek *framing* kata.
12. `10-openstax-personality.md#L134`, `#L138`, `#L167-L168`, `#L228` — Stabilitas *Big Five* sepanjang hayat, skala Likert 5 poin, deteksi *fake good* (MMPI-2 Lie Scale 'L'), dan batas klinis vs variasi normatif.
13. `11-open-datasets-notes.md#L15-L19`, `#L266` — Status lisensi OEJTS (CC BY-NC-SA 4.0) dan IPIP-NEO-120 (Public Domain / MIT).
14. `11-open-datasets-notes.md#L27`, `#L42-L121` — Kegagalan *crowdsourcing* ($n = 2.230$), ketimpangan diskriminasi antar-dikotomi OEJTS ($n = 25.568$), jebakan *cross-loading*, dan pembeda kognitif murni untuk skala S–N.
15. `11-open-datasets-notes.md#L129-L142`, `#L154-L268` — Ketidaksimetrisan kunci `plus/minus` IPIP-NEO-120 dan audit lengkap 120 item terjemahan Indonesia (10 salah arti kritis, 4 bias budaya/politik AS, typo/pronomina, dan revisi opsi netral `choices.js`).
