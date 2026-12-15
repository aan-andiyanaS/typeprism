# PRD — Aplikasi Pemetaan Kepribadian Adaptif & Fleksibel (MBTI Hybrid Offline)

- **Versi:** `v1.4 (Implementation-Ready — Terkunci Standar Industri, Literatur, & UI Editorial Terbuka Penuh)`
- **Status:** Disetujui & Terverifikasi Literatur + Audit Mendalam — Siap Eksekusi Kode (`question-bank` dst.)
- **Tanggal:** 2026-12-15
- **Basis Literatur:** [`knowledge-base/INDEX.md`](knowledge-base/INDEX.md), [`../references/README.md`](../references/README.md), & [`../references-md/INDEX.md`](../references-md/INDEX.md) *(10 buku psikologi/MBTI terkonversi Markdown + dataset IPIP-NEO + dokumentasi OEJTS)*

---

## 1. Ringkasan Eksekutif & Tujuan (*Objective*)

### Latar Belakang Masalah
Hampir semua tes MBTI daring memiliki empat kelemahan struktural:
1. **Daftar pertanyaan statis:** semua responden menjawab pertanyaan yang sama tanpa menyesuaikan jawaban sebelumnya, sehingga dimensi yang berada di zona abu-abu (*borderline*) tidak cukup digali, sementara dimensi yang sudah jelas tetap membebani responden.
2. **Hasil biner kaku (1 dari 16 *template*):** memaksa manusia ke kotak hitam-putih, mengabaikan intensitas spektrum dan kontradiksi wajar antar sub-dimensi (faset).
3. **Buta konteks & stres:** tidak membedakan preferensi alami dari respons di bawah tekanan (*inferior function / in the grip*).
4. **Tidak transparan & berhenti di label:** tidak menjelaskan *mengapa* sistem menarik kesimpulan tersebut dan tidak memberi ruang bagi pengguna untuk mengkalibrasi hasil yang terasa kurang pas.

### Tujuan Produk
Membangun **aplikasi web mandiri 100% offline, ringan, dan interaktif** untuk eksplorasi diri secara mendalam (*single-user, local-first*) yang:
- Menyesuaikan rentetan pertanyaan secara **adaptif** sesuai pola jawaban pengguna.
- Menghasilkan **profil kepribadian yang fleksibel dan bernuansa** dari seluruh kombinasi jawaban (Spektrum 4 Dikotomi, 20 Sub-Faset, 8 Fungsi Kognitif & Peta Stres, serta Big Five pada Mode Mendalam).
- Membuktikan setiap kesimpulan melalui **jejak bukti jawaban (*evidence trace*)** dan menyediakan **validasi interaktif** agar profil dapat dikalibrasi oleh pengguna.

---

## 2. Keputusan Arsitektur & Asumsi Terkunci

1. **Stack Web Statis Ringan:** Menggunakan **Vite + React + TypeScript** dengan CSS lokal dan visualisasi SVG/CSS murni (tanpa panggilan CDN/font eksternal) sehingga berjalan sebagai aplikasi web **100% offline**, cepat, dan anti-lag.
2. **Bahasa Utama:** Seluruh antarmuka, pertanyaan, dan laporan hasil menggunakan **Bahasa Indonesia** yang natural, sementara istilah psikologi baku (mis. *Extraverted Intuition / Ne*, *In the Grip*, *Big Five*) tetap dicantumkan dengan penjelasan ringan.
3. **Skoring & Narasi 100% Algoritmik Lokal:** Tidak bergantung pada API AI/LLM maupun server backend; seluruh mesin adaptif, kalkulasi psikometri, dan sintesis narasi modular berjalan langsung di browser perangkat pengguna.
4. **Penyimpanan *Local-First* Berversi:** Progres tes, hasil, dan kalibrasi disimpan lokal di browser (`localStorage` / `IndexedDB`) dengan `schemaVersion` eksplisit serta *fallback* aman bila data korup, tanpa akun atau login.
5. **Pengukuran 8 Fungsi Kognitif (Hybrid):** Menggabungkan **pengukuran langsung** (*direct measurement*) dari indikator perilaku 8 fungsi kognitif dengan **pembandingan *theoretical stack*** tipe 4 huruf untuk menangkap pola perkembangan unik secara fleksibel.
6. **Tahap Pra-Implementasi Konten:** Sebelum membangun bank soal orisinal dan bobot skoring, dijalankan **Modul 1 (`knowledge-base`)** untuk mengekstrak seluruh 10 buku Markdown + IPIP-NEO + OEJTS secara terstruktur.

---

## 3. Capability Map & Urutan Pembangunan

Proyek ini terdiri dari 6 kapabilitas independen yang dapat diuji terpisah dengan dependensi satu arah (tanpa siklus):

| Module ID | Tanggung Jawab | Bergantung Pada |
|---|---|---|
| `knowledge-base` | Ekstraksi terstruktur dari 10 buku Markdown + OEJTS + IPIP-NEO (definisi 4 dikotomi, 20 faset, 8 fungsi kognitif & arketipe, pola stres *in the grip*, kaidah psikometri & anti-bias) | — |
| `question-bank` | Skema data & bank soal **100% orisinal** (3 mode tes + integrasi IPIP-NEO-120 ID) dengan parameter item terpisah (*calibration-ready*: bobot dikotomi, sub-faset, fungsi kognitif, arah `plus`/`minus`, diskriminasi awal $a_i$, dan ambang $b_{ik}$) | `knowledge-base` |
| `scoring-engine` | Mesin hitung deterministik offline berbasis **Bayesian EAP (*IRT-ready*)**: skor laten kontinu $\hat{\theta}$, pita ketidakpastian $\text{SE}(\hat{\theta})$, probabilitas posterior 16 tipe, *Preference Clarity*, 20 sub-faset, 8 fungsi kognitif + arketipe, pemetaan stres, Big Five (5×30 faset), *Validity Guard*, dan *Evidence Trace* | `question-bank` |
| `adaptive-flow` | Orkestrasi alur tes berbasis **CAT-lite**: kalibrasi mood awal, pemilihan soal adaptif pada dimensi/faset ber-$\text{SE}(\hat{\theta})$ terbesar atau mendekati 50/50 (anti-*satisficing*), penanganan *"Tergantung Situasi"*, dan pemicu verifikasi *Best-Fit* | `question-bank`, `scoring-engine` |
| `profile-synthesis` | Perakit narasi hasil fleksibel modular dari seluruh kombinasi skor/faset/kontradiksi (bukan template kaku 16 tipe) + mesin respons kalibrasi *"Cocok / Kurang pas"* | `scoring-engine`, `knowledge-base` |
| `web-app-offline` | Antarmuka web interaktif 100% offline, visualisasi SVG/CSS ringan anti-lag, navigasi keyboard, *auto-save* lokal, dan pengelolaan sesi/kalibrasi | `adaptive-flow`, `profile-synthesis` |

**Urutan Pembangunan:** `knowledge-base` → `question-bank` → `scoring-engine` → `adaptive-flow`, `profile-synthesis` → `web-app-offline`.

```mermaid
flowchart LR
    KB["1. knowledge-base (10 Buku + OEJTS + IPIP + Taksonomi JSON)"]
    QB["2. question-bank (48 Inti + 64+ Adaptif + 36 Ringkas + 120 IPIP ID)"]
    SE["3. scoring-engine (Bayesian EAP + 20 Faset + 8 Fungsi + Validity Guard)"]
    AF["4. adaptive-flow (State Machine + CAT-lite + Back + Best-Fit)"]
    PS["5. profile-synthesis (Narasi 4 Lapisan + Evidence Trace + 7 Sinyal Kalibrasi)"]
    UI["6. web-app-offline (SPA React 100% Offline + SVG + localStorage)"]

    KB --> QB
    KB --> PS
    QB --> SE
    QB --> AF
    SE --> AF
    SE --> PS
    AF --> UI
    PS --> UI
```

---

## 4. Spesifikasi Fitur MVP

### 4.1 Pra-Tes & Pilihan Mode Pertanyaan
Pengguna memilih salah satu dari **3 mode tes** sesuai kedalaman & waktu yang diinginkan:

| Mode | Jumlah Pertanyaan | Estimasi Durasi | Cakupan Hasil |
|---|---:|---:|---|
| **Ringkas (*Quick*)** | 36 soal *(dari pool inti, mencakup 20 faset)* | ~4–5 menit | 4 Dikotomi Spektrum + Indeks Kejelasan + 4 tab hasil lengkap *(disertai lencana batas presisi pada sub-faset & fungsi karena tanpa fase adaptif/*Best-Fit*)*. |
| **Adaptif Standar *(Direkomendasikan)*** | **48 inti + 0–36 adaptif** *(maks 10/dikotomi; + 0–6 verifikasi)* | ~7–12 menit | 4 Dikotomi Spektrum + 20 Sub-Faset + 8 Fungsi Kognitif & Peta Stres + Verifikasi *Best-Fit* + *Evidence Trace*. |
| **Mendalam (*Deep / Hybrid — 2 Bagian*)** | **Bagian 1:** 48–84 soal MBTI/Jungian Adaptif<br>**Bagian 2:** 120 soal penuh IPIP-NEO-120 ID *(bisa jeda & lanjut antar bagian)* | ~15–25 menit *(fleksibel 2 duduk)* | Seluruh cakupan Mode Adaptif Standar **ditambah** Profil Lengkap **Big Five / OCEAN** (5 domain × 30 faset utuh tanpa pemotongan) & korelasi lintas model. |

**Gerbang Kesiapan & Kalibrasi Konteks Awal (~15 detik sebelum soal #1):**
- **Batas Usia & Kondisi Klinis (*MBTI Manual* & *OpenStax*):** Pengguna mengonfirmasi usia **≥ 14 tahun** (batas minimal keterbacaan & stabilitas konstruk) serta membaca catatan ringan agar tidak menafsirkan profil secara kaku bila sedang berada dalam **depresi akut, krisis psikologis berat, atau baru dalam pemulihan medis/substansi**.
- **Kalibrasi Mood/Stres:** Pengguna memilih kondisi saat ini: *Normal / Stabil*, *Agak Lelah atau Tertekan*, atau *Sedang Sangat Stres*.
- **Deteksi *Role-Masking* (*Falsification of Type*):** Pengguna memilih apakah jawaban sehari-hari belakangan lebih mencerminkan *"Pola Alami di Luar Tuntutan"* atau *"Sedang Banyak Menyesuaikan Tuntutan Peran Kerja / Organisasi / Sosial"* (merujuk temuan *MBTI Manual* bahwa 32.5% perubahan *Best-Fit* dipicu tugas kerja tidak disukai & 22.7% budaya organisasi).
- Instruksi singkat agar pengguna menjawab berdasarkan **"pola paling alami saat bebas memilih tanpa paksaan peran"**.
- Jika pengguna memilih *Sedang Sangat Stres* atau *Banyak Menyesuaikan Peran*, sistem mencatat bendera konteks tersebut agar laporan hasil menampilkan peringatan *state-bias* (*in the grip* / *falsification of type*) serta hipotesis pembanding di *Best-Fit* & *Living Profile*.

### 4.2 Saat Tes (Interaktif, Adaptif, & Anti-Bias)
- **Tampilan Fokus & Ringan:** Satu pertanyaan per layar dengan indikator progres dinamis, tombol kembali untuk merevisi jawaban sebelumnya, dan pintasan keyboard (`1–6` untuk MBTI/Jungian, `1–5` untuk IPIP-NEO-120, `A–B` untuk *forced-choice*, `Enter` konfirmasi manual, `Backspace` kembali) tanpa animasi berat. Mengikuti riset *survey UX* (*Couper*, *Dillman*), tersedia toggle **"Lanjut Otomatis (~200 ms)"** (aktif bawaan pada klik/ketuk soal pilihan ganda dengan sorotan konfirmasi visual untuk meminimalkan kelelahan tanpa kehilangan kendali `Backspace`), sementara pada **Verifikasi *Best-Fit*** *auto-advance* dinonaktifkan agar pengguna membaca kontras secara reflektif (*System 2*).
- **Desain Skala Respons Hybrid (Anti-*Lazy Midpoint* & Sesuai Validasi Instrumen):**
  - **Soal Inti MBTI / 20 Sub-Faset / 8 Fungsi Kognitif → Skala GENAP 6 Poin** (tanpa titik tengah, mis. *Sangat Tidak Sesuai* s.d. *Sangat Sesuai* atau bipolar 6 titik *Sangat A · Cukup A · Sedikit A | Sedikit B · Cukup B · Sangat B*), seimbang arah `plus` & `minus` untuk menangkal *acquiescence* dan menghindari jawaban tengah yang ragu (*satisficing*) sambil tetap menjaga resolusi spektrum kontinu.
  - **Opsi *"Tergantung Situasi"* Terpisah di Luar Garis Skala:** diletakkan sebagai tombol sekunder terpisah (bukan titik tengah empuk). Tidak menambah skor netral mati, melainkan dicatat sebagai sinyal ambiguitas kontekstual yang memicu 1–2 pertanyaan skenario pembanding spesifik.
  - **Soal Pendalaman Adaptif (Zona *Borderline* $\theta \approx 0$) → Skala GENAP (Bipolar 6 Poin atau *Forced-Choice* 2 Opsi A vs B):** skenario *trade-off* netral-nilai berdaya pembeda tinggi di titik tengah untuk meredam *social desirability*.
  - **Aturan Anti-Bias Kritis pada Soal S–N (*OEJTS* & *MBTI Manual*):** Karena S–N secara empiris merupakan dimensi tersulit dibedakan (*OEJTS* $n=25{,}568$: selisih rerata tertinggi hanya `0.75` vs `1.77` pada E–I), butir soal S–N dilarang memakai kata sifat elitis (*kreatif, imajinatif, visioner, membosankan*) yang memicu *cross-loading* ke N, melainkan berfokus pada cara memproses informasi (*pengalaman faktual & detail teramati vs pola tersirat & kemungkinan jangka panjang*).
  - **Bagian Big Five (IPIP-NEO-120 pada Mode Mendalam) → Tetap Skala GANJIL 5 Poin Baku (`1–5`):** mempertahankan validitas konstruk & aturan pembalikan skor asli IPIP-NEO-120 (`plus`/`minus`), dengan **audit wajib terjemahan Bahasa Indonesia** (memperbaiki 10 salah arti kritis, 4 bias budaya/politik AS, typo, dan mengubah label titik tengah bug *"Antara Akurat Ataupun Tidak Akurat"* menjadi *"Netral"*) serta pengawasan *Validity Guard* terhadap klik netral (`3`) berlebihan maupun *acquiescence* (mengingat kunci `plus/minus` IPIP Asimetris pada domain `A` dan `E`).
- **Logika Branching Adaptif (*CAT-lite*, Mode Adaptif Standar):**
  - Setelah 48 soal inti (12/dikotomi yang mewakili variasi sub-faset), sistem memperbarui estimasi skor laten $\hat{\theta}$ dan ketidakpastian $\text{SE}(\hat{\theta})$ per dikotomi dan faset.
  - Dimensi dengan kejelasan tinggi (*Clear / Very Clear*, $\text{SE}(\hat{\theta})$ kecil, dan konsisten antar sub-faset) langsung **dikunci** untuk mencegah kelelahan/*satisficing*.
  - Dimensi yang jatuh di zona abu-abu (*Slight* / mendekati 50/50), memiliki $\text{SE}(\hat{\theta})$ tinggi, atau menunjukkan kontradiksi antar sub-faset otomatis memicu **+6 s.d. +10 pertanyaan pendalaman skenario** berdaya pembeda tertinggi di titik tengah (maksimal +36 soal total). Bila dua dimensi sama-sama terbuka, **`SN` dan `TF` diprioritaskan lebih dulu** karena tingkat *Slight* dan sensitivitas *cross-loading*-nya tertinggi di literatur.
- ***Validity Guard* (Deteksi Kualitas Jawaban Otomatis):**
  - Mendeteksi *speeding* (waktu jawab tidak wajar terlalu cepat), *extreme responding* beruntun, ***acquiescence* (kecenderungan selalu menyetujui terlepas polaritas)**, penggunaan *"Tergantung Situasi"* atau nilai netral `3` (pada IPIP-NEO-120) secara berlebihan, dan kontradiksi ekstrem pada pasangan item berlawanan.
  - Tidak memblokir pengguna, melainkan menurunkan *Confidence Score* dan menjelaskan faktornya secara transparan di halaman hasil.
- **Aturan *Edge Cases* Kritis Alur & Skoring:**
  - **Batas *"Tergantung Situasi"* & *Hard Cap*:** Jika penggunaan tombol *"Tergantung Situasi"* melebihi **25%** total soal, *Validity Guard* menampilkan peringatan ambiguitas tinggi dan menurunkan *Confidence Score*. Setiap mode memiliki **batas keras (*hard cap*)** jumlah soal (Ringkas maks 40, Adaptif Standar maks 84 + 6 verifikasi, Mendalam Bagian 1 maks 84 + 6 verifikasi & Bagian 2 tepat 120) agar alur tidak pernah berputar tanpa akhir.
  - **Revisi Jawaban (*Tombol Kembali*) pada Fase Adaptif:** Mengubah jawaban pada soal inti saat sudah berada di fase adaptif menghitung ulang $\hat{\theta}$, $\text{SE}(\hat{\theta})$, dan antrean soal adaptif yang **belum dijawab** secara dinamis tanpa menghapus jawaban yang sudah terisi.
- ***Auto-Save* Lokal:** Setiap jawaban langsung tersimpan ke penyimpanan browser sehingga tab bisa ditutup dan dilanjutkan kapan saja tanpa kehilangan progres.

### 4.3 Verifikasi *Best-Fit* Interaktif (Sebelum/Saat Hasil)
- Merujuk prinsip *reported type vs best-fit type* (*MBTI Manual* & *Quenk*): jika ada minimal satu dikotomi berstatus `SLIGHT` **atau** selisih probabilitas dua tipe teratas $< 15\%$, sistem menampilkan **2–6 kartu perbandingan kontras** (**0 kartu** jika tidak ada dikotomi `SLIGHT` dan selisih posterior ≥ 15%) yang mencakup pola berpikir alami `Ni–Te` vs `Ti–Ne`, preferensi keputusan sehari-hari, serta **kontras perilaku saat di bawah tekanan / kelelahan** untuk membedakan preferensi asli dari topeng peran kerja/*stress grip*.
- **Aturan Resolusi Konflik *Best-Fit* vs Skor Kuesioner:** Jika pilihan *Best-Fit* pengguna berbeda dari skor mentah kuesioner (mis. skor mentah `INTP`, pilihan *Best-Fit* `INTJ`), maka **Tipe *Best-Fit* menjadi acuan aktif** pada narasi praktis dan urutan *stack* rujukan, sementara **skor mentah kuesioner & skor langsung 8 fungsi kognitif tetap ditampilkan utuh** secara transparan sebagai pembanding (tidak pernah ditimpa/dihapus).

### 4.4 Standar Matematis & Psikometri (*Bayesian IRT-Ready Engine*)
Untuk menghindari kelemahan penjumlahan skor mentah (*sum score*) dan pemotongan biner kaku, mesin penilaian dirancang mengikuti standar psikometri modern dan prinsip pengukuran perilaku:

1. **Estimasi Skor Laten & Pita Ketidakpastian (*Bayesian EAP / IRT-Ready*):**
   - Setiap butir soal menyimpan parameter terstruktur: diskriminasi awal ($a_i$), ambang respons ($b_{ik}$ untuk skala genap 6-poin MBTI ala *Graded Response Model* atau $b_i$ untuk *forced-choice* A vs B), serta pemetaan dikotomi/faset/fungsi kognitif.
   - Setiap jawaban memperbarui log-posterior $\ell(\theta_q) = \ln P(\theta_q) + \sum_i \ln P(x_i \mid \theta_q)$ secara deterministik dengan stabilisasi **log-sum-exp** (bebas *underflow*, cepat < 5 ms) serta memakai **Fisher Information** eksak (rumus 2PL & GRM *Samejima*) untuk menghasilkan **estimasi posisi kontinu $\hat{\theta}$**, **standar error $\text{SE}(\hat{\theta})$**, serta **probabilitas relatif antar tipe** (mis. *Primary 61% vs Runner-Up 32%*). Penentuan huruf utama `dominantPole` mengikuti $P(\text{kanan}) \ge 0.5$ agar 100% konsisten dengan peringkat #1 `typeProbabilities`; tepat di $P(\text{kanan}) = 0.5$ eksak berlaku *tie-breaking* *MBTI Manual* Ed. 3 ke arah **`I, N, F, P`** sambil memicu verifikasi *Best-Fit*.
2. **Pemilihan Soal Adaptif (*CAT-lite & Anti-Satisficing*):**
   - Menerapkan prinsip *Fisher Information* IRT sekaligus mencegah *survey satisficing* (*Bounded Rationality*, Herbert Simon): sistem memfokuskan soal ekstra hanya pada dimensi/faset yang ketidakpastiannya paling tinggi ($\text{SE}(\hat{\theta})$ besar atau peluang mendekati 50/50) dan berhenti otomatis begitu ambang presisi tercapai.
3. **Mitigasi Bias Kognitif & Pengukuran (Kahneman, McFadden, Heckman):**
   - **Anti-*Remembering Self* & *Framing* (Kahneman):** soal mengutamakan skenario perilaku konkret ber-*framing* netral dibanding klaim abstrak tentang diri.
   - **Anti-*Occasion Noise* (Kahneman):** kalibrasi kondisi stres/mood di awal + agregasi multi-skenario memisahkan fluktuasi sesaat (*state*) dari kecenderungan stabil (*trait*).
   - **Model Pilihan Diskrit Probabilistik (McFadden / Thurstonian IRT):** item *forced-choice* pada tahap pendalaman diperlakukan sebagai sinyal utilitas probabilistik dengan *random error*, bukan penentu mutlak.
   - **Anti-*Reference-Group Bias* (Heckman):** skor disajikan dalam spektrum kontinu + pita ketidakpastian + verifikasi *Best-Fit* & *Evidence Trace*, bukan kategori kaku.
4. **Kejujuran Kalibrasi (*Calibration-Ready*):**
   - **Transparansi ilmiah:** karena proyek mandiri awal belum memiliki sampel kalibrasi ratusan–ribuan responden untuk IRT empiris penuh, parameter $(a_i, b_{ik})$ bank soal orisinal diinisialisasi secara terstruktur dari konstruk teori (`expert-initialized priors`) dan **dipisahkan dari kode mesin** (file data JSON). Jika kelak tersedia data responden memadai, parameter tersebut dapat langsung diganti hasil kalibrasi empiris (GRM/CFA & reliabilitas *McDonald's $\omega$*) tanpa mengubah arsitektur mesin.
   - Untuk **Big Five** (Mode Mendalam), skor faset & domain menggunakan item *public domain* **IPIP-NEO-120** yang telah tervalidasi luas di literatur.
5. **Kejujuran Epistemik & Pemisahan Lensa (*Larsen & Buss*, *Beebe*, *Quenk*, *Keirsey*):**
   - Laporan hasil **memisahkan secara eksplisit** mana temuan yang berdiri di atas **pengukuran empiris-spektrum** ($\hat{\theta} \pm \text{SE}$, 20 faset, IPIP-NEO-120) vs **lensa teoritis-reflektif** (8 fungsi + 8 arketipe Beebe, yang menurut riset belum memiliki validasi psikometri kuantitatif setara Big Five; serta sikap *E/I* fungsi tersier yang masih menjadi perdebatan empiris).
   - **Lensa 4 Temperamen Keirsey** (`SP / SJ / NF / NT`) ditampilkan sebagai sudut pandang perilaku terpisah—tidak dicampur-adukkan sebagai turunan fungsi kognitif Jung/Myers.

### 4.5 Arsitektur Hasil Fleksibel (4 Lapisan Dinamis)
Seluruh teks dan visualisasi hasil dirakit secara **komposisional** dari kombinasi skor pengguna—bukan 1 dari 16 teks statis:

1. **Lapisan 1 — Ringkasan Eksekutif, Probabilitas, & Keyakinan:**
   - **Tipe Utama (*Primary / Best-Fit*)** dan **Tipe Terdekat (*Runner-Up*)** beserta **probabilitas relatif posterior** (mis. `61% vs 32%`) bila ada dimensi di zona abu-abu.
   - **Indeks Kejelasan Preferensi** per dikotomi (`Slight / Moderate / Clear / Very Clear`) beserta posisi spektrum kontinu $\hat{\theta}$ dan **pita ketidakpastian ($\pm \text{SE}$)**.
   - ***Confidence Score*** keseluruhan (gabungan kecilnya $\text{SE}(\hat{\theta})$, konsistensi internal jawaban, status *Validity Guard*, dan konteks stres/*role-masking* awal).
2. **Lapisan 2 — Peta Spektrum, 20 Sub-Faset, 12 Sifat Perilaku Tambahan, Lensa Temperamen, & Big Five (Mode Mendalam):**
   - Visualisasi 4 dikotomi spektrum, rincian **20 sub-faset** (5 faset per dikotomi) yang menyoroti **nuansa & keunikan kombinasi** pengguna (termasuk faset yang berlawanan arah dengan huruf utamanya), **12 indeks sifat perilaku praktis terbuka penuh** (*Perfeksionisme, Ambisi, Ketahanan Stres, Rasa Kendali, Empati/Altruisme, Kecerdasan Emosional*, dll. yang diturunkan jujur dari faset IPIP-NEO-120 atau diestimasi secara indikatif dari 20 faset MBTI tanpa klaim norma populasi fiktif), serta kartu ringkas **Lensa 4 Temperamen (Keirsey)** yang dipisahkan dari *stack* fungsi kognitif.
   - Pada **Mode Mendalam**: berdampingan dengan grafik **Big Five / OCEAN** (5 domain + 30 faset dari IPIP-NEO-120) termasuk *Emotional Stability/Neuroticism* (dimensi penting yang tidak diukur di MBTI klasik) serta perbandingan keselarasan antara skor MBTI dan Big Five pengguna.
3. **Lapisan 3 — Peta 8 Fungsi Kognitif (Hybrid) & Dinamika Stres 2-Tahap:**
   - Grafik kekuatan relatif **8 fungsi kognitif** (`Ni, Ne, Si, Se, Ti, Te, Fi, Fe`) yang diukur secara **hybrid** (skor indikator langsung vs *theoretical stack* tipe aktif), lengkap dengan **label status epistemik teoritis-reflektif** dan catatan keterbukaan sikap *tertiary*.
   - Bagian khusus **"Saat Normal vs Stres 2-Tahap (*Overdone* & *In the Grip*)"**: membedakan **stres moderat** (fungsi dominan berlebihan/*overdone*) dari **stres berat** (*in the grip* fungsi inferior dengan 3 tanda universal Quenk: *tunnel vision*, *loss of humor*, *all-or-none*), peringatan risiko *burnout* terbalik (*Garden*), panduan *Do's & Don'ts*, dan jalur pemulihan **`Tertiary → Auxiliary → Dominant`**.
4. **Lapisan 4 — Profil Praktis 3 Pilar (Karier, Pertumbuhan, & Hubungan) + Jejak Bukti (*Evidence Trace*):**
   - Disajikan terbuka 100% dalam **3 pilar kehidupan** (*Karier & Gaya Kerja*, *Pertumbuhan Pribadi & Energi*, dan *Hubungan & Komunikasi*) yang masing-masing menata **ciri-ciri khas**, **kelebihan alami**, serta **kelemahan / risiko kebiasaan berpasangan dengan langkah konkret mengatasinya**:
     - **Pilar Karier & Gaya Kerja:** gaya kerja ideal, pendorong energi vs pemicu stres kerja, serta **8–10 klaster bidang/peran pekerjaan** beserta alasan kecocokan dan catatan bahwa setiap tipe dapat berhasil lintas bidang dengan adaptasi peran.
     - **Pilar Pertumbuhan Pribadi & Energi:** daftar pendorong vs penguras energi, pengembangan ***With the Spin* vs *Against the Spin* & *Niche Specialization***, serta **4-Langkah Keputusan *Zig-Zag* (`S → N → T → F`)** & pemulihan stres.
     - **Pilar Hubungan & Komunikasi:** **kekuatan super dalam hubungan**, **risiko kebiasaan relasi + mitigasinya**, serta strategi komunikasi antar-preferensi.
   - ***Evidence Trace*:** setiap kesimpulan kunci memiliki tombol/panel **"Lihat dasar jawaban"** yang menampilkan 2–4 jawaban nyata pengguna yang mendorong kesimpulan tersebut (termasuk jawaban yang menunjukkan sisi kontras/seimbang).

### 4.6 Fitur Pascahasil MVP (*Living Profile Calibration*)
- **Validasi Interaktif per Bagian:** Pada setiap blok utama laporan (4 dikotomi, sub-faset kontras, fungsi kognitif, pola stres, profil praktis), pengguna dapat menandai:
  - **`Ini aku banget`** (terkonfirmasi)
  - **`Sebagian / tergantung situasi`** (nuansa kontekstual)
  - **`Kurang pas`** (ketidaksesuaian)
- **Respons Penjelasan & Kalibrasi Lokal:**
  - Ketika pengguna menandai **`Kurang pas`**, sistem secara algoritmik menampilkan **hipotesis penyebab** berdasarkan data jawaban pengguna sendiri (misal: *"Faset X dan Y kamu sebenarnya seimbang 52%/48%"*, *"Jawabanmu di skenario kerja berlawanan dengan skenario santai"*, *"Kamu menandai sedang banyak memakai topeng peran kerja/sosial"*, *"Terdeteksi kecenderungan menyetujui searah (`acquiescence`)"*, atau *"Kamu mengisi tes saat kondisi sedang tertekan"*), lalu menawarkan opsi **membandingkan dengan tipe *Runner-Up*** atau menyimpan catatan koreksi pribadi.
  - Seluruh status validasi dan catatan pribadi tersimpan lokal sebagai ***Living Profile*** (tidak menimpa skor mentah tes).

### 4.7 Peta Alur *End-to-End* Pengguna & Sistem
```mermaid
flowchart TD
    Start["Layar Awal: Disclaimer Etika & Muat Sesi Lokal"] --> Gate["Gerbang Kesiapan: Usia >= 14, Mood Stres, Role-Masking"]
    Gate --> Mode{"Pilih Mode Tes"}

    Mode -- "Ringkas" --> Core36["36 Soal Terpilih (20 Faset)"]
    Mode -- "Adaptif Standar" --> Core48["48 Soal Inti (12 per Dikotomi)"]
    Mode -- "Mendalam (2 Bagian)" --> Core48

    Core36 --> Score["scoring-engine: Bayesian EAP + Validity Guard"]

    Core48 --> CheckSE{"Dimensi Clear & SE <= 0.35?"}
    CheckSE -- "Ya (Semua Terkunci)" --> BestFitCheck
    CheckSE -- "Belum (Prioritas SN lalu TF)" --> AdaptiveLoop["CAT-lite: +6..+10 Soal/Dimensi Terbuka (Hard Cap 84)"]
    AdaptiveLoop -->|"Tombol Kembali"| Recompute["Hitung Ulang Theta & Antrean Sisa Tanpa Hapus Jawaban"]
    Recompute --> AdaptiveLoop
    AdaptiveLoop --> BestFitCheck{"Ada Dimensi SLIGHT atau Gap Posterior < 15%?"}

    BestFitCheck -- "Ya (2-6 Kartu Kontras)" --> BestFitUI["Verifikasi Best-Fit (Aktif Override Tanpa Timpa Skor Mentah)"]
    BestFitCheck -- "Tidak (0 Kartu)" --> DeepCheck
    BestFitUI --> DeepCheck{"Mode Mendalam?"}

    DeepCheck -- "Tidak" --> Score
    DeepCheck -- "Ya" --> Break["PART_BREAK: Jeda Opsional (Auto-Save Lokal)"]
    Break --> IPIP["Bagian 2: 120 Soal IPIP-NEO-120 ID (Skala 1-5)"]
    IPIP --> Score

    Score --> Synth["profile-synthesis: Rakit 4 Lapisan Dinamis + Evidence Trace"]
    Synth --> Results["Halaman Hasil 4 Tab (Ringkasan, Spektrum/Big Five, 8 Fungsi/Stres 2-Tahap, Karier/Zig-Zag)"]
    Results --> Calibrate{"Validasi User: Ini Aku Banget / Sebagian / Kurang Pas"}
    Calibrate -- "Kurang Pas / Sebagian" --> Hypo["7 Sinyal Hipotesis Penyebab + Bandingkan Runner-Up + Simpan Living Profile"]
    Calibrate -- "Ini Aku Banget" --> Saved["Tersimpan Lokal di Browser (schemaVersion 1)"]
    Hypo --> Saved
```

---

## 5. Di Luar Ruang Lingkup MVP (*Out-of-Scope* — Roadmap Fase 2+)

Untuk menjaga MVP fokus, cepat selesai, dan tidak membengkak, fitur-fitur berikut sengaja ditunda ke Fase 2+:
- *Habit tracker* / *Growth Playbook* multi-minggu interaktif, Kartu Darurat Stres cetak 1-halaman, & *Guided Journaling* berkala *(catatan: kelemahan + cara mengatasinya dan rekomendasi terarah sudah masuk langsung di Lapisan 4 hasil MVP)*.
- Riwayat multi-sesi & perbandingan longitudinal lintas waktu (perubahan skor antar bulan/mood).
- Ekspor laporan lengkap ke **Markdown**, **PDF**, dan **JSON** *(catatan: skema penyimpanan lokal MVP tetap disiapkan agar ekspor mudah ditambahkan di Fase 2)*.
- Multi-user, sistem akun/login, sinkronisasi cloud, & perbandingan 2 profil (pasangan/rekan kerja/tim).
- Integrasi opsional AI/LLM (lokal maupun cloud) untuk dialog tanya-jawab reflektif.

---

## 6. Arsitektur Teknis, Performa, Privasi, & Kepatuhan

### Arsitektur, UX Kenyamanan, & Target Performa (Anti-Lag & 100% Offline)
- **Arsitektur & Cara Akses Offline:** Single-Page Application (SPA) statis berbasis **Vite + React + TypeScript** (berjalan lokal 100% tanpa backend/database server). Dapat dijalankan melalui `npm run dev` / `npm run preview` maupun hasil *static build* (`dist/`) yang kompatibel untuk caching/PWA offline lokal di browser.
- **100% Offline saat Runtime:** Zero panggilan jaringan eksternal (tidak memuat Google Fonts, CDN skrip, analitik, atau API luar). Aplikasi tetap berfungsi penuh dalam mode *Airplane / Offline* setelah dibuka/di-build.
- **Prinsip UX & Aksesibilitas:**
  - ***Progressive Disclosure* & Kenyamanan Baca Editorial (100% Terbuka):** Ringkasan eksekutif tampil bersih terlebih dahulu dengan kutipan reflektif opsional, tipografi baca yang lega (`16–17 px`, lebar kolom `~72ch`, spasi antarkartu sehat), kartu berdampingan *Kekuatan vs Kelemahan (+ Mitigasi)*, serta **navigasi jangkar *sticky* *"Di Halaman Ini"*** di desktop (dan bilah horizontal ringkas di mobile) agar 4 tab detail terasa nyaman dijelajahi tanpa tembok teks dan tanpa paywall apa pun.
  - **Responsif & Ramah Mata:** Tata letak responsif (desktop & mobile), menyediakan **mode terang/gelap**, navigasi keyboard penuh, dan kontras warna minimum **WCAG AA** untuk kenyamanan sesi 15–25 menit.
- **Target Performa Terukur:**
  - Transisi antar pertanyaan & pembaruan progres: **< 16 ms** (mulus 60 fps).
  - Kalkulasi penuh `scoring-engine` + `profile-synthesis` (hingga 200+ jawaban): **< 50 ms** di *main thread* browser.
  - Grafik spektrum, 20 faset, 8 fungsi kognitif, dan Big Five dirender menggunakan **SVG/CSS murni yang ringan** (tanpa library charting raksasa yang memperlambat render).
  - Konsumsi memori ringan agar lancar di laptop standar.

### Privasi & Ketahanan Data Lokal
- Seluruh jawaban, konteks mood, hasil skor, dan validasi tersimpan **100% lokal** di browser pengguna (`localStorage`/`IndexedDB`) dengan field **`schemaVersion`** eksplisit dan *fallback* pemulihan aman bila data tersimpan korup atau berasal dari versi skema lama.
- Tersedia tombol eksplisit **"Hapus Semua Data Lokal"** untuk mengosongkan seluruh riwayat dan progres seketika.

### Kepatuhan Hak Cipta & Etika Psikologi
- **100% Soal & Narasi Orisinal:** Tidak menyalin butir pertanyaan maupun teks laporan berhak cipta dari instrumen resmi MBTI®. Semua pertanyaan MBTI/faset/fungsi kognitif ditulis ulang secara orisinal berbasis konstruk teori dari `knowledge-base`.
- **Dataset Terbuka:** Integrasi Big Five pada Mode Mendalam menggunakan item *public domain* **IPIP-NEO-120 Bahasa Indonesia** (disertai atribusi lisensi MIT dari repositori sumber di `references/ipip-neo/`). Dokumentasi **OEJTS** (CC BY-NC-SA 4.0) digunakan sebatas rujukan metodologi riset non-komersial.
- ***Disclaimer* Wajib:** Aplikasi menampilkan pernyataan jelas di halaman awal & hasil bahwa instrumen ini adalah **alat eksplorasi & refleksi diri mandiri**, bukan alat diagnosis psikologis/klinis, bukan instrumen resmi MBTI®, dan tidak dirancang untuk seleksi kerja/rekrutmen.

---

## 7. Strategi Pengujian & Kriteria Keberhasilan (*Success Criteria*)

### Strategi Pengujian
- **Unit Test (`Vitest`):** Menguji seluruh logika deterministik di `scoring-engine`, `adaptive-flow`, dan `profile-synthesis` tanpa bergantung pada UI.
- **Integrasi & Uji Alur UI:** Menguji alur lengkap 3 mode tes, *auto-save & resume*, verifikasi *Best-Fit*, panel *Evidence Trace*, dan validasi *"Kurang pas"*.
- **Uji Offline Total:** Memastikan seluruh fungsi berjalan normal dengan *Network: Offline* di DevTools (0 *failed external requests*).

### Kriteria Keberhasilan MVP (Testable Acceptance Criteria)
1. **Akurasi Deterministik & Integritas *Bayesian IRT-Ready*:** Input jawaban identik selalu menghasilkan $\hat{\theta}$, $\text{SE}(\hat{\theta})$, probabilitas posterior 16 tipe (berjumlah 100%), 20 sub-faset, 8 fungsi kognitif, *Preference Clarity*, dan Big Five yang identik; seluruh item `minus` terbalik skornya secara benar; penambahan item yang konsisten memperkecil $\text{SE}(\hat{\theta})$; dan parameter item $(a_i, b_{ik})$ tersimpan terpisah dari kode (*calibration-ready*).
2. **Adaptivitas Terbukti (*CAT-lite*):** Pada Mode Adaptif Standar, dimensi yang jelas (*Clear/Very Clear* & $\text{SE}(\hat{\theta})$ di bawah ambang) **tidak** memicu soal tambahan (berhenti di 48 soal jika 4 dimensi jelas), sedangkan setiap dimensi di zona *Slight*, ber-$\text{SE}$ tinggi, atau kontradiktif antar-faset memicu +6 s.d. +10 soal pendalaman spesifik hingga batas maksimum.
3. **Deteksi Kualitas Jawaban & Disiplin Skala:** Pola *speeding*, jawaban seragam ekstrem, penggunaan berlebih tombol *"Tergantung Situasi"* atau angka netral `3` (khusus IPIP-NEO-120), serta kontradiksi tajam antar-pasangan item otomatis terdeteksi oleh *Validity Guard* dan tercermin pada *Confidence Score* serta penjelasan hasil. Skala MBTI/Jungian tidak memiliki titik tengah pada garis skala utama.
4. **Fleksibilitas Output & *Evidence Trace*:** Dua profil dengan huruf utama sama (mis. sama-sama `INTJ`) tetapi pola faset berbeda menghasilkan narasi faset, kontradiksi, dan *evidence trace* yang berbeda secara nyata; setiap kesimpulan kunci menampilkan ≥ 2 jawaban pengguna yang relevan.
5. **Validasi Pascahasil Berfungsi:** Menandai suatu bagian sebagai *"Kurang pas"* menampilkan penjelasan penyebab berbasis data jawaban pengguna, menawarkan pembanding *Runner-Up*, dan menyimpan status kalibrasi secara lokal lintas *reload* halaman.
6. **100% Offline & Anti-Lag:** Zero *network request* eksternal saat tes & hasil berjalan; kalkulasi skoring & sintesis selesai < 50 ms; transisi antar pertanyaan tanpa jeda terasa.

---

## 8. Batasan Proyek (*Boundaries*)

- **Always Do:**
  - Turunkan setiap konstruk, bobot faset, fungsi kognitif, dan pola stres dari `knowledge-base` hasil ekstraksi 10 buku rujukan.
  - Jalankan unit test untuk setiap perubahan logika di `scoring-engine` dan `adaptive-flow`.
  - Jaga agar aplikasi tetap 100% bebas dependensi jaringan saat runtime.
- **Ask First:**
  - Menambah dependensi eksternal baru (`npm install`).
  - Memasukkan fitur Fase 2 (ekspor PDF/MD, riwayat multi-sesi, atau integrasi AI/LLM) ke dalam lingkup MVP.
  - Mengubah struktur penyimpanan lokal yang dapat memutus kompatibilitas data tersimpan.
- **Never Do:**
  - Menyalin mentah butir pertanyaan atau laporan berhak cipta dari instrumen resmi MBTI®.
  - Mengirim data jawaban pribadi pengguna ke server pihak ketiga.
  - Menghapus file rujukan di `references/` atau `references-md/` tanpa izin eksplisit.

---

## 9. Pemilahan Kontrak: `PRD.md` vs `docs/SPEC-<module-id>.md`

Dokumen `PRD.md` ini mengunci **visi, ruang lingkup produk, keputusan arsitektur, dan kriteria sukses tingkat sistem (*WHAT & WHY*)**. Detail teknis, skema data, rumus matematis, struktur folder, perintah CLI, serta uji unit masing-masing modul dipilah secara terpisah ke 6 spesifikasi modul mengikuti urutan dependensi:

| File Spesifikasi Modul | Konten yang Dipilah Masuk ke Dalamnya (*HOW & Boundary Contract*) |
|---|---|
| [`SPEC-knowledge-base.md`](SPEC-knowledge-base.md) | Struktur & format korpus ekstraksi 10 buku Markdown + OEJTS + IPIP-NEO; pemetaan sitasi konstruk (4 dikotomi, 20 faset, 8 fungsi Jung/Beebe + arketipe, pola stres Quenk, 4 temperamen Keirsey, skenario *Type Talk*, peta karier/kelebihan/kelemahan & cara mengatasi, serta korelasi Big Five); audit orisinalitas 0% salinan MBTI®. |
| [`SPEC-question-bank.md`](SPEC-question-bank.md) | Skema TypeScript/JSON item (`BaseMbtiItem`, `EVEN_SCALE_6_LABELS`, `IPIP_SCALE_5_LABELS`, `functionWeights` vs `leftFunctionWeights`/`rightFunctionWeights`, `polarity: 1` terkunci di bipolar/*forced-choice*, `QuestionBank` + `loadQuestionBank()`); komposisi kuota item tiap mode (36 Ringkas dari inti, 48 Inti, pool pendalaman adaptif ≥ 64, kartu *Best-Fit* + `stressContrastHint`, **audit wajib IPIP-NEO-120 ID**); kaidah penulisan anti-bias S–N (*OEJTS*) & validator skema otomatis. |
| [`SPEC-scoring-engine.md`](SPEC-scoring-engine.md) | Rumus eksak **Bayesian EAP log-sum-exp** (anti-*underflow*), *Fisher Information* (2PL & *Samejima* GRM), *tie-breaking* `rightProbability >= 0.5` $\to$ `I, N, F, P`, probabilitas posterior 16 tipe; rumus eksak 20 sub-faset (`contrastStrength`, `workSocialDivergence`), 8 fungsi hybrid (*stressStage*, *burnoutReversalRisk*, *tertiaryAttitudeNote*), skoring IPIP-NEO-120, aturan & rumus *Validity Guard* + `confidenceScore`, *Evidence Trace* (`EvidenceTargetKey`), `BestFitOverride` tervalidasi, & unit test Vitest. |
| [`SPEC-adaptive-flow.md`](SPEC-adaptive-flow.md) | *State machine* sesi tes lengkap (`OPEN_CALIBRATION`, gerbang `age14Confirmed` & `roleMasking`, batas `GO_BACK` pada `CORE_PHASE`/`ADAPTIVE_PHASE`/`BIG_FIVE_PHASE`, `OVERRIDE_ACTIVE_TYPE`); algoritma **CAT-lite** (*Fisher Information* + prioritas `SN`/`TF` + maks 10/dikotomi + *hard cap* 84); antrean adaptif `adaptiveQueueItemIds` & logika pemilihan `0–6` kartu *Best-Fit* multi-dikotomi. |
| [`SPEC-profile-synthesis.md`](SPEC-profile-synthesis.md) | *(v1.4)* Arsitektur perakit narasi komposisional offline (peta fragmen dinamis + taksonomi runtime `src/data/taxonomy/`, dukungan Mode Ringkas 36 soal, **12 indeks sifat perilaku tambahan**, **3 pilar kehidupan lengkap + risiko hubungan & mitigasi**, 8 fungsi hybrid + lencana epistemik, lensa terpisah 4 temperamen Keirsey, stres 2-tahap + *Do's & Don'ts*, *Zig-Zag S→N→T→F*, *With/Against the Spin*, & Big Five); aturan *Evidence Trace*; mesin 7 sinyal hipotesis untuk *"Kurang pas" / "Sebagian"* dan penyimpanan *Living Profile*. |
| [`SPEC-web-app-offline.md`](SPEC-web-app-offline.md) | *(v1.4)* Struktur direktori Vite 6 + React 19 + TypeScript (`src/data/taxonomy/`, `questions/`, `narratives/`), perintah lengkap (`dev/build/preview/test/lint`), arsitektur komponen (konfirmasi usia ≥ 14, *role-masking*, toggle *Lanjut Otomatis ~200 ms*, nonaktif shortcut saat fokus input/textarea, *BestFitStep* reflektif, 4 tab + *OnThisPageNav* sticky, tipografi editorial lega `~72ch`, panel 12 indeks sifat & 3 pilar kehidupan terbuka penuh, label netral `"Netral"` IPIP), skema penyimpanan lokal ber-`schemaVersion` + *fallback* korup + reset `calibrations`, opsi `vite-plugin-singlefile` opsional, & uji offline. |
