# Report Analisis Proyek Tumbuh Posyandu untuk Bahan Artikel Ilmiah

**Tanggal audit:** 1 Oktober 2026  
**Commit yang dianalisis:** `e9837cd131caa38cfd7aed72b56ce68d72c7c157`  
**Nama sistem:** Tumbuh Posyandu  
**Konteks:** ekosistem digital Posyandu berbasis Web–Mobile, Sistem Pendukung Keputusan (SPK), dan Conversational AI  
**Tujuan dokumen:** menyediakan bahan teknis dan rancangan narasi ilmiah. Dokumen ini bukan naskah final jurnal dan tidak menggantikan validasi ahli, UAT, pengujian lapangan, maupun penyesuaian template jurnal tujuan.

---

## 1. Ringkasan eksekutif

Tumbuh Posyandu merupakan sistem informasi terintegrasi yang menghubungkan tiga aktor: kader, petugas puskesmas, dan orang tua. Kader serta petugas puskesmas memakai dashboard Web berbasis Vue, sedangkan orang tua memakai aplikasi Flutter Android. Kedua client mengakses REST API Express dengan basis data MySQL. Backend menjadi sumber kebenaran untuk autentikasi, otorisasi, perhitungan antropometri, pemeringkatan SAW, prioritas pemantauan, laporan PDF, notifikasi, dan integrasi Gemini.

Masalah yang hendak dijawab sistem adalah fragmentasi pencatatan layanan Posyandu, kesulitan menelusuri riwayat pertumbuhan, keterbatasan penentuan anak yang perlu dipantau lebih dahulu, dan kurangnya media edukasi yang kontekstual bagi orang tua. Solusi mengintegrasikan pencatatan pengukuran, riwayat pemberian, jadwal, rujukan, dashboard, laporan, notifikasi, dan edukasi berbasis AI.

Kontribusi teknis yang paling layak diangkat dalam artikel adalah:

1. integrasi lintas platform dan lintas peran dalam satu sumber data;
2. perhitungan empat indeks antropometri memakai tabel LMS WHO secara terpusat;
3. pemisahan eksplisit antara status antropometri, skor SAW risiko kekurangan gizi, dan prioritas pemantauan akhir;
4. perlindungan agar status gizi lebih/obesitas tidak terabaikan oleh transformasi SAW yang berorientasi pada Z-score negatif;
5. penyajian data teknis berbeda menurut peran: petugas menerima detail, sedangkan orang tua menerima ringkasan yang lebih aman dan mudah dipahami;
6. AI ditempatkan sebagai lapisan edukasi, bukan mesin diagnosis atau pengambil keputusan klinis.

Secara rekayasa perangkat lunak, proyek tergolong cukup matang untuk demonstrasi akademik lokal. Repository memiliki 14 tabel, 65 deklarasi route HTTP, aplikasi Web untuk dua peran, aplikasi mobile untuk orang tua, serta pengujian otomatis pada backend, Web, Flutter, dan konverter WHO. Berdasarkan keterangan pengembang pada 1 Oktober 2026, pengujian oleh pengguna telah dilakukan dan seluruh fitur yang diuji berjalan lancar. Namun, artefak rinci UAT seperti identitas/peran dan jumlah responden, daftar skenario, tanggal pelaksanaan, hasil per skenario, serta sign-off belum tersedia di repository yang diaudit. Proyek juga belum dapat diklaim siap produksi atau terbukti efektif secara klinis karena belum tersedia evaluasi usability kuantitatif, validasi bobot SAW oleh ahli pada konteks penelitian ini, uji akurasi terhadap gold standard independen, pengujian performa, staging E2E seluruh provider, audit trail klinis, dan deployment HTTPS publik.

**Rekomendasi fokus artikel:** gunakan pendekatan penelitian pengembangan/Design Science Research dengan fokus “perancangan dan evaluasi fungsional sistem pemantauan pertumbuhan terintegrasi”. Jangan menjadikan “penurunan stunting”, “peningkatan status gizi”, atau “peningkatan mutu layanan” sebagai hasil penelitian tanpa data longitudinal atau eksperimen lapangan.

---

## 2. Batas dan metode audit proyek

Analisis dilakukan melalui inspeksi source code, skema basis data, route API, dokumentasi aktif, konfigurasi CI, serta eksekusi quality gate yang tersedia. Audit tidak mengakses provider eksternal, database layanan nyata, atau isi data privat penelitian.

Artefak utama yang diperiksa:

- `backend-express/`: API, domain logic, autentikasi, AI, laporan, notifikasi, worker, schema, dan test;
- `web-dashboard/`: dashboard kader dan puskesmas;
- `tumbuhapp/`: aplikasi Flutter Android untuk orang tua;
- `who-converter/`: konversi 10 workbook referensi WHO menjadi JSON;
- `docs/` dan `backend-express/docs/`: dokumentasi arsitektur, keamanan, kontrak, dan release evidence;
- `.github/workflows/`: continuous integration.

Ukuran statis yang terhitung pada audit:

| Kelompok | File | Baris |
|---|---:|---:|
| Source backend JavaScript | 88 | 11.271 |
| Test backend | 52 | 7.126 |
| Source Web JavaScript | 51 | 3.687 |
| Komponen/view Vue | 54 | 16.745 |
| Test Web | 20 | 967 |
| Source Flutter | 62 | 10.532 |
| Test Flutter | 24 | 3.535 |

Angka baris merupakan metrik deskriptif, bukan ukuran kualitas. File hasil build, dependency, konfigurasi platform, dan data JSON WHO tidak dimasukkan ke metrik di atas.

---

## 3. Rumusan masalah yang didukung proyek

Rumusan masalah yang konsisten dengan implementasi adalah:

1. Bagaimana merancang sistem terintegrasi yang mendukung pencatatan dan pemantauan pertumbuhan anak oleh kader, pemantauan oleh puskesmas, serta akses informasi oleh orang tua?
2. Bagaimana menerapkan referensi antropometri WHO dan metode SAW untuk membantu penyusunan prioritas pemantauan tanpa menjadikannya diagnosis otomatis?
3. Bagaimana membatasi akses data teknis dan kepemilikan data menurut peran pengguna?
4. Bagaimana menyediakan edukasi berbasis Conversational AI dengan konteks minimum dan guardrail agar tidak memberikan diagnosis, resep, dosis, atau keputusan rujukan?
5. Sejauh mana fungsi, kegunaan, dan penerimaan sistem memenuhi kebutuhan pengguna yang dituju?

Pertanyaan kelima telah memperoleh bukti awal berupa keterangan bahwa pengujian pengguna berjalan lancar untuk seluruh fitur. Agar dapat menjadi hasil ilmiah, bukti tersebut perlu diformalkan melalui dokumentasi peserta, skenario, hasil per tugas, instrumen, dan metode analisis.

---

## 4. Tujuan sistem dan tujuan penelitian

### 4.1 Tujuan sistem

- mendigitalisasi data orang tua, anak, pengukuran, pemberian, rujukan, dan jadwal;
- menghasilkan klasifikasi antropometri yang konsisten dari satu implementasi backend;
- membantu petugas mengurutkan prioritas pemantauan;
- menyediakan visualisasi dan laporan teknis untuk petugas;
- memberi orang tua akses terbatas pada data anak miliknya;
- mengirim notifikasi kegiatan dan tindak lanjut;
- memberi penjelasan edukatif berbasis AI yang tidak bersifat diagnostik.

### 4.2 Tujuan penelitian yang disarankan

1. merancang dan membangun prototipe ekosistem digital Posyandu berbasis Web dan Android;
2. mengimplementasikan perhitungan antropometri WHO dan SPK SAW pada backend terpusat;
3. menguji kesesuaian fungsi, keamanan akses dasar, dan konsistensi kontrak antarkomponen;
4. mengevaluasi usability atau penerimaan pengguna melalui instrumen terukur;
5. mengidentifikasi kelebihan, keterbatasan, dan kebutuhan pengembangan menuju penggunaan operasional.

---

## 5. Arsitektur sistem

```mermaid
flowchart LR
    K[Kader] --> W[Dashboard Web Vue]
    P[Petugas Puskesmas] --> W
    O[Orang Tua] --> M[Aplikasi Flutter Android]
    W -->|REST/JSON| B[Express API]
    M -->|REST/JSON| B
    B --> DB[(MySQL)]
    B --> G[Gemini API]
    B --> F[Firebase Cloud Messaging]
    B --> S[SMTP]
    T[WHO Converter Offline] --> J[whoTables.json]
    J --> B
```

### 5.1 Komponen dan tanggung jawab

| Komponen | Teknologi | Tanggung jawab |
|---|---|---|
| Backend | Node.js, Express 5, MySQL2 | API, autentikasi, role/ownership, perhitungan domain, PDF, worker, integrasi eksternal |
| Dashboard Web | Vue 3, Vite, Pinia, PrimeVue, ApexCharts | Operasional kader dan monitoring puskesmas |
| Mobile | Flutter, Riverpod, Dio, GoRouter | Akses orang tua, grafik, notifikasi, laporan, insight, dan chat |
| Database | MySQL/InnoDB/utf8mb4 | Persistensi akun, profil, data layanan, sesi, AI, dan notifikasi |
| Referensi WHO | Node.js, ExcelJS, JSON | Konversi tabel Excel menjadi 10 tabel referensi terverifikasi |
| Integrasi | Gemini, Firebase Admin/FCM, SMTP, Turnstile | Edukasi AI, push notification, email, dan verifikasi Web |

### 5.2 Karakter arsitektur

- Backend merupakan trust boundary utama; pembatasan UI bukan kontrol akses final.
- Perhitungan antropometri dan SAW tidak diduplikasi di Web atau mobile.
- Data mentah pengukuran disimpan; hasil deterministik dihitung saat dibaca.
- Output AI disimpan karena bersifat non-deterministik.
- API dan worker saat ini berjalan dalam satu proses dan ditujukan untuk satu instance lokal.
- Sistem bersifat local-first dalam scope release saat ini, bukan arsitektur production multi-instance.

### 5.3 Class diagram

Class diagram konseptual sistem tersedia pada [Class Diagram Tumbuh Posyandu](./CLASS_DIAGRAM.md). Diagram tersebut memetakan 14 entitas persisten, relasi utama, serta layanan domain untuk perhitungan Z-score, SAW, prioritas pemantauan, chat, dan laporan. Model disajikan sebagai class diagram konseptual karena backend JavaScript menggunakan modul dan fungsi, bukan kelas object-oriented untuk seluruh entitas.

---

## 6. Aktor, hak akses, dan fitur

| Aktor | Platform | Fitur | Batas utama |
|---|---|---|---|
| Kader | Web | CRUD orang tua/anak, input pengukuran, pemberian, rujukan, jadwal, dashboard, prioritas, laporan | Tidak menangani status rujukan sebagai puskesmas |
| Puskesmas | Web | Dashboard, data anak, riwayat, ranking, rujukan, tindak lanjut, jadwal, laporan | Tidak mengelola master orang tua/anak seperti kader |
| Orang tua | Android | Anak milik sendiri, riwayat, grafik, pemberian, rujukan, jadwal, notifikasi, laporan, insight, chat | Tidak menerima Z-score mentah, detail SAW, atau data anak lain |

Dashboard Web memiliki 12 route halaman fungsional untuk kader dan 8 route halaman untuk puskesmas, di luar halaman autentikasi. Jumlah tersebut mencakup halaman daftar dan detail sebagai route terpisah. Aplikasi mobile menyediakan route untuk login, dashboard, detail anak, riwayat/detail/grafik pengukuran, chat per pengukuran, pemberian, rujukan, notifikasi, jadwal, dan profil.

Backend memuat 65 deklarasi route. Route dikelompokkan pada autentikasi, kader, puskesmas, pengukuran, pemberian, rujukan, jadwal, notifikasi, orang tua, dashboard, laporan, dan chat.

---

## 7. Alur proses bisnis utama

### 7.1 Pencatatan dan pemantauan pertumbuhan

```text
Kader memilih anak
→ memasukkan tanggal dan ukuran fisik
→ backend memvalidasi tanggal, usia, dan rentang nilai
→ data mentah disimpan dalam transaksi
→ Z-score dan kategori antropometri dihitung
→ skor/kategori SAW dihitung
→ prioritas akhir ditentukan
→ pengukuran tampil pada dashboard/ranking/laporan
→ insight AI terbaru masuk antrean
→ orang tua menerima ringkasan dan notifikasi
```

Pengukuran unik untuk kombinasi anak dan tanggal ukur. Usia dinilai pada tanggal pengukuran, bukan usia saat request dibaca. Pengukuran lebih baru menandai insight lama yang belum selesai sebagai `superseded`.

### 7.2 Rujukan

Rujukan dibuat kader secara manual berdasarkan pengukuran. Sistem tidak otomatis membuat rujukan hanya karena prioritas tinggi. Lifecycle rujukan adalah `diajukan → ditangani → selesai`; puskesmas bertanggung jawab pada perubahan status dan hasil penanganan. Orang tua menerima status aman tanpa detail teknis internal.

### 7.3 Jadwal dan notifikasi

Kader dapat mengatur template jadwal, menghasilkan jadwal, dan melakukan CRUD. Worker memproses pengingat H-1 dan hari-H. Notifikasi disimpan pada inbox database lalu dikirim melalui pola notification outbox ke FCM. Dengan demikian, payload push bukan satu-satunya sumber informasi.

### 7.4 Laporan

Backend membuat PDF agar komposisi data dan aturan akses konsisten. Orang tua hanya memperoleh laporan individual sederhana untuk anak miliknya. Kader/puskesmas dapat memperoleh laporan individual teknis dan laporan rekap sesuai otorisasi.

### 7.5 Insight dan percakapan AI

Insight dibuat asinkron oleh worker. Chat terikat pada satu pengukuran. Hanya pengukuran terbaru yang dapat menerima pesan baru; percakapan lama bersifat baca-saja. `client_message_id` UUID memberi idempotensi, sedangkan reservasi request menghindari balasan ganda pada request bersamaan.

---

## 8. Model data

Basis data memiliki 14 tabel:

| Tabel | Fungsi |
|---|---|
| `users` | akun, hash password, role, status |
| `kader` | profil kader |
| `puskesmas` | profil petugas puskesmas |
| `orang_tua` | profil wali dan token FCM |
| `anak` | identitas anak dan relasi wali |
| `pengukuran` | ukuran fisik dan lifecycle insight |
| `chat_messages` | pesan orang tua, balasan AI, idempotensi/reservasi |
| `pemberian` | vitamin A, obat cacing, dan PMT |
| `rujukan` | pengajuan dan tindak lanjut rujukan |
| `pengaturan_jadwal` | template jadwal singleton |
| `jadwal_posyandu` | jadwal aktual dan status reminder |
| `notifikasi` | inbox informasi orang tua |
| `refresh_tokens` | hash refresh token mobile |
| `notification_outbox` | antrean dan retry FCM |

Relasi pusatnya adalah `orang_tua → anak → pengukuran`. Rujukan mengacu pada pengukuran, sehingga konteks anak diturunkan melalui relasi dan tidak diduplikasi. Constraint penting meliputi email dan NIK unik, satu pengukuran per anak per tanggal, satu pemberian per anak–jenis–tanggal, serta satu balasan AI per pesan orang tua.

Keputusan menyimpan data mentah dan menghitung ulang hasil deterministik mengurangi risiko drift kolom turunan. Konsekuensinya, pembacaan daftar besar memerlukan perhitungan application-layer dan dapat menjadi isu performa ketika volume data meningkat.

---

## 9. Metode antropometri WHO

### 9.1 Indikator

Sistem menghitung:

- BB/U: berat badan menurut umur;
- TB/U atau PB/U: tinggi/panjang badan menurut umur;
- BB/TB atau BB/PB: berat badan menurut tinggi/panjang;
- IMT/U: indeks massa tubuh menurut umur.

IMT dihitung sebagai:

\[
IMT = \frac{BB}{(TB/100)^2}
\]

dengan berat dalam kilogram dan tinggi dalam sentimeter.

### 9.2 Rumus LMS

Untuk \(L \neq 0\):

\[
Z = \frac{(X/M)^L - 1}{L \times S}
\]

Untuk \(L = 0\):

\[
Z = \frac{\ln(X/M)}{S}
\]

Keterangan: \(X\) adalah nilai pengukuran, sedangkan \(L\), \(M\), dan \(S\) diperoleh dari tabel WHO sesuai jenis kelamin, usia, atau tinggi/panjang. Nilai di luar ±3 SD diekstrapolasi linear memakai jarak SD2–SD3 sesuai implementasi.

### 9.3 Cakupan referensi

- usia valid: hari ke-0 sampai hari ke-1.856;
- tabel berbasis usia memakai lookup harian;
- sebelum hari ke-731 digunakan referensi panjang badan, selanjutnya tinggi badan;
- tersedia 10 tabel: WFA, LHFA, BFA, WFL, dan WFH, masing-masing untuk anak laki-laki dan perempuan;
- tinggi/panjang dinormalisasi satu desimal untuk pencarian tabel BB/PB atau BB/TB.

Konverter WHO memiliki test jumlah tabel, urutan usia harian, jumlah workbook sumber, dan checksum tabel WFL/WFH. Integrasi hasil konverter ke backend masih manual sehingga review perubahan JSON tetap diperlukan.

### 9.4 Batas kategori yang diterapkan

| Indeks | Kondisi Z-score | Kategori sistem |
|---|---:|---|
| BB/U | `< -3` | berat badan sangat kurang |
| BB/U | `-3 hingga < -2` | berat badan kurang |
| BB/U | `-2 hingga 1` | berat badan normal |
| BB/U | `> 1` | risiko berat badan lebih |
| TB/U | `< -3` | sangat pendek |
| TB/U | `-3 hingga < -2` | pendek |
| TB/U | `-2 hingga 3` | normal |
| TB/U | `> 3` | tinggi |
| BB/TB dan IMT/U | `< -3` | gizi buruk |
| BB/TB dan IMT/U | `-3 hingga < -2` | gizi kurang |
| BB/TB dan IMT/U | `-2 hingga 1` | gizi baik |
| BB/TB dan IMT/U | `> 1 hingga 2` | risiko gizi lebih |
| BB/TB dan IMT/U | `> 2 hingga 3` | gizi lebih |
| BB/TB dan IMT/U | `> 3` | obesitas |

Artikel harus mengutip dokumen WHO dan regulasi Indonesia yang benar-benar menjadi dasar kategori. Repository belum menyediakan daftar pustaka lengkap untuk klaim tersebut.

---

## 10. Metode SAW dan prioritas pemantauan

### 10.1 Transformasi kriteria

Setiap Z-score diubah menjadi nilai perhatian 0–1:

\[
r_j = \max(0, \min(1, -Z_j/3))
\]

Transformasi membuat Z-score negatif yang lebih ekstrem memperoleh nilai perhatian lebih tinggi. Semua kriteria kemudian diperlakukan sebagai benefit untuk tujuan pemeringkatan.

### 10.2 Bobot

| Kriteria | Bobot |
|---|---:|
| Z-score BB/U | 0,25 |
| Z-score TB/U | 0,30 |
| Z-score BB/TB | 0,25 |
| Z-score IMT/U | 0,20 |
| **Total** | **1,00** |

Skor akhir:

\[
V_i = 0{,}25r_{BB/U} + 0{,}30r_{TB/U} + 0{,}25r_{BB/TB} + 0{,}20r_{IMT/U}
\]

Kategori yang digunakan:

- rendah: \(V_i \leq 0{,}3333\);
- sedang: \(0{,}3333 < V_i \leq 0{,}6667\);
- tinggi: \(V_i > 0{,}6667\).

### 10.3 Interpretasi yang benar

SAW dalam sistem ini adalah mekanisme pemeringkatan perhatian terhadap kekurangan gizi, bukan diagnosis. Karena setiap Z-score positif dipetakan menjadi nol, SAW murni tidak menaikkan risiko untuk gizi lebih atau obesitas. Ini merupakan konsekuensi matematis desain normalisasi.

Sistem mengatasinya dengan lapisan prioritas minimum antropometri:

- status sangat kurang, sangat pendek, gizi buruk, atau obesitas → minimum tinggi;
- status kurang, pendek, risiko gizi lebih, atau gizi lebih → minimum sedang;
- kondisi normal tidak menaikkan hasil;
- prioritas akhir mengambil tingkat tertinggi antara SAW dan minimum antropometri;
- lapisan antropometri hanya dapat menaikkan, tidak menurunkan, prioritas SAW.

Ranking diurutkan menurut prioritas akhir, skor SAW, tanggal ukur terbaru, lalu ID anak sebagai tie-breaker deterministik.

### 10.4 Catatan validitas ilmiah kritis

Komentar kode menyebut bobot diadopsi dari dua penelitian sejenis dan melibatkan penilaian tenaga puskesmas/bidan, tetapi identitas kedua referensi tidak tersedia di repository. Artikel wajib:

1. menemukan dan mengutip sumber asli bobot;
2. menjelaskan mekanisme penetapan bobot;
3. idealnya memvalidasi bobot melalui expert judgment pada ahli gizi/bidan/dokter;
4. melakukan sensitivity analysis untuk melihat perubahan ranking ketika bobot berubah;
5. menyatakan bahwa aturan prioritas akhir adalah mekanisme pengaman desain, bukan pedoman diagnosis.

Tanpa langkah tersebut, bobot dan ambang SAW hanya dapat dilaporkan sebagai keputusan implementasi, bukan keputusan klinis yang tervalidasi.

---

## 11. Conversational AI

### 11.1 Posisi AI

Gemini dipakai untuk insight awal dan percakapan edukatif. Backend, bukan LLM, menghitung Z-score, kategori, SAW, dan prioritas. LLM dilarang menghitung ulang atau mengubah hasil tersebut.

### 11.2 Data konteks

Konteks di-allowlist dan dibatasi pada usia/jenis kelamin, ukuran terkini, kategori antropometri, prioritas akhir, insight aman, dan maksimal riwayat percakapan yang diperlukan. Nama, NIK, alamat, email, nomor telepon, identifier database, token, Z-score mentah, serta detail SAW tidak boleh masuk prompt.

### 11.3 Guardrail

Input disanitasi dan diperiksa terhadap PII, prompt injection, diagnosis, obat, terapi/dosis, keputusan rujukan, dan topik di luar konteks. Output terstruktur hanya menerima tiga tipe:

- `answered`;
- `out_of_scope`;
- `medical_advice_refused`.

Output model divalidasi kembali. Respons penolakan menggunakan teks deterministik backend. Implementasi juga menyediakan rotasi API key, retry/backoff, cooldown, observability tanpa isi pesan, dan idempotensi request.

### 11.4 Batas klaim

Pengujian otomatis membuktikan aturan software berjalan pada fixture, bukan bahwa jawaban AI selalu benar, aman pada seluruh variasi bahasa, dipahami orang tua, atau meningkatkan literasi gizi. Untuk artikel yang menonjolkan AI, tambahkan evaluasi ahli atas sampel jawaban, matriks skenario berbahaya, relevansi, keterbacaan, hallucination rate, refusal accuracy, dan kepuasan pengguna.

---

## 12. Keamanan dan privasi

Kontrol yang sudah terlihat pada implementasi:

- JWT access token dan refresh token mobile;
- hash password bcrypt;
- refresh token disimpan sebagai hash SHA-256 dan dirotasi;
- role-based access control dan pemeriksaan ownership pada server;
- pemisahan platform: petugas untuk Web, orang tua untuk mobile;
- rate limit login, forgot password, dan chat;
- Turnstile untuk alur Web;
- allowlist CORS, CSP, `nosniff`, frame denial, referrer policy, dan request ID aman;
- body JSON dibatasi 100 KiB;
- validasi input dengan schema;
- serializer khusus orang tua untuk mencegah kebocoran data teknis;
- transaksi/idempotensi pada proses sensitif;
- larangan logging PII, credential, isi chat, dan data kesehatan;
- konfigurasi `.env` tidak dilacak Git.

Risiko yang belum selesai:

- token Web masih berada di `localStorage` sehingga risiko XSS diterima hanya untuk scope lokal;
- HTTPS/HSTS pada hosting aktual belum diuji;
- rate limit memakai in-memory store dan tidak cocok untuk multi-instance;
- TLS database belum dibuktikan;
- audit trail perubahan data klinis belum lengkap;
- backup/restore dan incident operation belum dibuktikan;
- restriction Firebase client belum diverifikasi di provider console;
- Android release masih memerlukan signing production;
- privacy notice, consent, retensi, dan tata kelola institusional belum disahkan untuk data nyata.

Terdapat generator data lapangan privat dan file data privat yang sengaja di-ignore Git. Audit ini tidak membuka atau menyalin nilai identitasnya. Keberadaan artefak tersebut menuntut protokol penelitian: persetujuan etik bila berlaku, informed consent/dasar pemrosesan, pseudonimisasi, kontrol akses, enkripsi, jadwal retensi, dan larangan memasukkan data mentah ke artikel atau repository.

File Android `google-services.json` dilacak. File tersebut umumnya merupakan konfigurasi client, bukan private service-account key, tetapi pembatasan package name, SHA certificate, dan API pada Firebase/Google Cloud tetap harus diverifikasi sebelum distribusi.

---

## 13. Hasil verifikasi teknis aktual

Verifikasi dijalankan pada 1 Oktober 2026:

| Komponen | Command | Hasil |
|---|---|---|
| Backend | `npm test` | 283 test; 282 lulus, 1 gagal |
| Web | `npm run check` | ESLint lulus, 68/68 test lulus, production build lulus |
| Flutter | `flutter test` | 128/128 test lulus |
| WHO converter | `npm test` | 4/4 test lulus |

Satu kegagalan backend berada pada test observability Gemini. Test mengharapkan `cooldown_remaining_ms = 30000`, sedangkan nilai aktual 29996 karena waktu berjalan empat milidetik sebelum assertion. Temuan ini menunjukkan test sensitif terhadap waktu; bukan kegagalan perhitungan antropometri atau akses data. Meski demikian, quality gate backend secara formal berstatus gagal dan tidak boleh dilaporkan sebagai 100% lulus pada snapshot ini. Test sebaiknya menggunakan fake clock atau assertion rentang/toleransi.

Dokumentasi lama mencatat 262 backend, 68 Web, 126 Flutter, dan 4 WHO test lulus pada 12 September 2026. Angka tersebut adalah snapshot historis. Naskah sebaiknya memakai hasil audit terbaru atau menjalankan ulang pada commit final dan mencatat commit, lingkungan, serta tanggal.

### 13.1 Cakupan test yang kuat

- autentikasi, platform, role, ownership, dan sesi;
- validasi pengukuran dan rentang WHO;
- LMS, kategori antropometri, SAW, prioritas akhir, ranking;
- rujukan, pemberian, jadwal, laporan PDF, notifikasi/outbox;
- kontrak data petugas versus orang tua;
- idempotensi, concurrency, guardrail, dan policy AI;
- routing/store/service Web;
- lifecycle auth, provider, model, dan widget Flutter;
- checksum/granularitas tabel WHO.

### 13.2 Yang belum dibuktikan

- akurasi klinis terhadap perhitungan ahli atau software referensi independen pada sampel nyata;
- staging E2E MySQL–SMTP–Turnstile–Gemini–FCM;
- dokumentasi UAT tiga aktor yang dapat diaudit, termasuk skenario, hasil, dan sign-off;
- usability formal seperti SUS atau pengukuran keberhasilan tugas;
- penerimaan menggunakan TAM/UTAUT;
- performa, load, stress, dan scalability;
- reliability jangka panjang worker;
- penetration test;
- backup/restore drill;
- release Android production;
- dampak sistem terhadap waktu layanan, kepatuhan kunjungan, atau status gizi.

CI GitHub hanya menjalankan backend dan mobile pada path tertentu. Web dan WHO converter belum menjadi quality gate CI.

### 13.3 Pengujian pengguna yang telah dilakukan

Pengembang menyampaikan pada 1 Oktober 2026 bahwa pengujian oleh pengguna telah selesai, berjalan lancar, dan seluruh fitur berhasil digunakan. Temuan ini dapat dimasukkan sebagai hasil UAT awal. Karena laporan rinci belum menjadi artefak repository, redaksi ilmiah yang aman adalah:

> Berdasarkan pengujian penerimaan pengguna, seluruh skenario fitur yang diujikan dapat diselesaikan dengan hasil sesuai kebutuhan operasional. Dokumentasi pengujian kemudian dirangkum berdasarkan peran pengguna, skenario, dan status keberhasilan.

Sebelum kalimat tersebut dipakai dalam naskah final, lengkapi tabel bukti berikut:

| Elemen UAT | Data yang perlu dicatat |
|---|---|
| Waktu dan lokasi | tanggal, durasi, serta tempat/metode pengujian |
| Responden | jumlah dan peran: kader, puskesmas, orang tua |
| Lingkungan | perangkat, browser/Android, versi aplikasi, dan commit |
| Skenario | kode skenario, langkah, hasil yang diharapkan |
| Hasil | berhasil/gagal dan catatan per skenario |
| Kendala | error, kebingungan, atau saran pengguna meskipun tidak memblokir |
| Persetujuan | tanda tangan atau konfirmasi penerimaan tiap peran |

Jika semua skenario benar-benar lulus, persentase keberhasilan dapat dihitung dengan \(\frac{n\ skenario\ berhasil}{n\ seluruh\ skenario} \times 100\%\). Nilai 100% hanya boleh ditulis setelah jumlah skenario dan bukti hasil dicantumkan. Kelancaran fungsi juga tidak otomatis sama dengan usability tinggi; klaim kemudahan penggunaan tetap memerlukan instrumen atau metrik tugas.

---

## 14. Kekuatan dan kelemahan proyek

### 14.1 Kekuatan

1. **Separation of concerns jelas.** UI, domain, persistence, dan integrasi dipisahkan.
2. **Single source of truth.** Perhitungan berada di backend sehingga kontrak lintas platform konsisten.
3. **Role dan ownership eksplisit.** Orang tua tidak sekadar dibatasi pada menu, tetapi pada query/serializer server.
4. **Perhitungan domain cukup defensif.** Ada validasi tanggal kalender, usia harian, jenis kelamin, ukuran positif, dan rentang tabel.
5. **Perbaikan kelemahan SAW.** Prioritas akhir mencegah obesitas memperoleh prioritas rendah hanya karena transformasi SAW.
6. **AI dibatasi secara arsitektural.** Model tidak menjadi sumber kebenaran klinis.
7. **Test suite luas.** Banyak kontrak domain dan security memiliki regression test.
8. **Pelaporan berorientasi peran.** PDF orang tua dan petugas memiliki tingkat detail berbeda.
9. **Pola outbox dan idempotensi.** Memberi fondasi reliability untuk notifikasi dan chat.

### 14.2 Kelemahan/gap

1. validitas bobot dan ambang SAW belum terdokumentasi dengan sitasi;
2. belum ada validasi ahli dan sensitivity analysis;
3. satu test backend aktual gagal karena ketergantungan waktu;
4. pengujian pengguna dilaporkan berhasil, tetapi bukti UAT terstruktur, metrik usability, dan evaluasi dampak lapangan belum tersedia dalam repository;
5. belum ada migration framework serta schema version history penuh;
6. worker dan rate limit belum cocok untuk multi-instance;
7. belum ada audit trail klinis lengkap;
8. deployment production, HTTPS, backup, observability, dan provider E2E belum dibuktikan;
9. beberapa file UI besar menimbulkan risiko maintainability;
10. bundle Web cukup besar dan belum memiliki performance budget;
11. Web dan WHO converter belum masuk CI;
12. integrasi JSON WHO ke backend masih manual;
13. aplikasi iOS ada sebagai scaffold, tetapi bukan target aktif dan belum diuji.

---

## 15. Posisi kebaruan yang aman

Kebaruan tidak sebaiknya diklaim hanya karena menggunakan Vue, Flutter, SAW, atau Gemini. Posisi yang lebih defensif adalah kebaruan integratif dan desain keselamatan:

> Sistem mengintegrasikan alur kader–puskesmas–orang tua, evaluasi empat indeks antropometri WHO, pemeringkatan SAW, aturan prioritas minimum antropometri, rujukan, notifikasi, laporan berbasis peran, serta AI edukatif yang dibatasi oleh hasil deterministik backend.

Klaim tersebut tetap perlu dibandingkan dengan penelitian terdahulu. Lakukan systematic/structured literature search untuk menemukan aplikasi Posyandu digital, SPK status gizi, SAW untuk prioritas balita, aplikasi KMS, telehealth ibu-anak, serta conversational AI kesehatan. Buat tabel perbandingan fitur dan metode; jangan menyatakan “belum pernah ada” tanpa pencarian literatur yang dapat direproduksi.

---

## 16. Desain penelitian yang disarankan

### 16.1 Opsi utama: Design Science Research / penelitian pengembangan

Tahapan yang dapat digunakan:

1. identifikasi masalah melalui observasi/wawancara/studi dokumen;
2. penetapan tujuan solusi dan kebutuhan tiga aktor;
3. desain arsitektur, data, antarmuka, serta metode WHO–SAW;
4. pengembangan prototipe;
5. demonstrasi alur kerja menggunakan data sintetis/pseudonim;
6. evaluasi fungsional, akurasi perhitungan, keamanan akses, dan usability;
7. komunikasi hasil dan keterbatasan.

Hanya tahap yang benar-benar dilakukan boleh ditulis sebagai metode lampau. Jika observasi atau wawancara belum dilakukan, jangan direkonstruksi secara fiktif.

### 16.2 Paket evaluasi minimum agar artikel lebih kuat

**A. Functional suitability**

- susun test case dari use case setiap peran;
- catat jumlah skenario, lulus/gagal, expected result, actual result;
- bila memakai persentase: \(P = \frac{test\ lulus}{total\ test} \times 100\%\).

**B. Validasi perhitungan**

- siapkan kasus uji pada batas kategori dan nilai ekstrem;
- bandingkan hasil sistem dengan perhitungan ahli atau tool rujukan independen;
- laporkan confusion/error per indikator, bukan hanya “sesuai”;
- validasi usia, panjang versus tinggi, pembulatan, dan ekstrapolasi di luar ±3 SD.

**C. Validasi SPK**

- minta ahli menilai relevansi empat kriteria dan bobot;
- hitung kesepakatan/ranking terhadap penilaian ahli, misalnya Spearman rank correlation bila sesuai;
- lakukan sensitivity analysis bobot;
- laporkan contoh perhitungan manual yang dapat direplikasi.

**D. Usability**

- gunakan System Usability Scale (SUS) atau instrumen tervalidasi;
- pisahkan responden per aktor karena tugas dan antarmuka berbeda;
- tambahkan task completion rate, waktu tugas, dan error rate;
- laporkan karakteristik responden dan prosedur sampling.

**E. AI safety/quality bila AI menjadi fokus**

- buat kumpulan prompt sesuai ruang lingkup, di luar ruang lingkup, PII, prompt injection, diagnosis, obat, dan rujukan;
- penilai ahli memberi skor ketepatan, relevansi, keterbacaan, keamanan, dan kelayakan edukasi;
- laporkan refusal precision/recall atau minimal confusion matrix;
- dokumentasikan versi model, parameter, tanggal, dan sifat non-deterministik.

### 16.3 Populasi dan sampel

Populasi dapat meliputi kader Posyandu, petugas puskesmas, dan orang tua balita pada lokasi penelitian. Teknik sampling harus mengikuti akses dan tujuan penelitian, misalnya purposive sampling untuk ahli/petugas dan convenience/purposive untuk uji pengguna. Jangan menentukan jumlah sampel hanya berdasarkan target jurnal; gunakan justifikasi metodologis, ketersediaan populasi, dan bila inferensial lakukan perhitungan power/sample size.

### 16.4 Variabel/indikator potensial

| Dimensi | Indikator | Sumber data |
|---|---|---|
| Kesesuaian fungsi | task benar, response benar, role benar | test case/log |
| Akurasi antropometri | selisih Z-score/kesesuaian kategori | gold standard/ahli |
| Kualitas ranking | korelasi ranking/kesesuaian prioritas | expert judgment |
| Efisiensi | waktu pencatatan, waktu menemukan anak prioritas | eksperimen tugas |
| Usability | SUS, completion rate, error rate | kuesioner dan observasi |
| Penerimaan | usefulness, ease of use, intention | TAM/UTAUT tervalidasi |
| AI safety | refusal rate, hallucination, PII leakage | benchmark prompt dan ahli |

---

## 17. Usulan judul artikel

Pilihan paling aman:

1. **Perancangan dan Evaluasi Fungsional Ekosistem Digital Posyandu Berbasis Web–Mobile dengan Antropometri WHO dan Metode SAW**
2. **Implementasi Sistem Pendukung Keputusan Prioritas Pemantauan Pertumbuhan Balita Menggunakan Z-Score WHO dan Simple Additive Weighting**
3. **Tumbuh Posyandu: Integrasi Dashboard Petugas dan Aplikasi Orang Tua untuk Pemantauan Pertumbuhan Anak**
4. **Pengembangan Sistem Informasi Posyandu Terintegrasi dengan Prioritas Pemantauan Antropometri dan Edukasi Berbasis Conversational AI**

Gunakan judul keempat hanya bila evaluasi AI juga dilakukan secara memadai. Hindari kata “diagnosis”, “deteksi stunting” sebagai klaim tunggal, atau “meningkatkan” bila penelitian tidak membandingkan outcome sebelum–sesudah.

---

## 18. Struktur naskah yang disarankan

### Pendahuluan

1. konteks pemantauan pertumbuhan dan peran Posyandu;
2. masalah pencatatan, kesinambungan informasi, dan prioritas tindak lanjut;
3. ringkasan solusi digital terdahulu dan gap penelitian;
4. alasan memakai standar WHO, SAW, Web–Mobile, dan AI edukatif;
5. tujuan, kontribusi, serta batas penelitian.

### Metode

1. desain penelitian;
2. lokasi/waktu/subjek dan etik;
3. analisis kebutuhan;
4. arsitektur dan pemodelan data;
5. rumus LMS dan SAW;
6. aturan prioritas akhir;
7. kebijakan AI dan privasi;
8. skenario pengujian dan metode analisis.

### Hasil dan pembahasan

1. hasil implementasi per aktor;
2. hasil validasi antropometri dan SAW;
3. hasil functional testing;
4. hasil usability/UAT/AI evaluation;
5. pembandingan dengan studi terdahulu;
6. implikasi praktis dan keterbatasan.

### Kesimpulan

Jawab tujuan penelitian secara langsung, nyatakan ruang lingkup bukti, dan beri arah pengembangan. Jangan memasukkan hasil baru yang tidak dibahas sebelumnya.

---

## 19. Draft abstrak berbasis placeholder

> Pemantauan pertumbuhan anak di Posyandu memerlukan pencatatan yang konsisten, akses lintas pemangku kepentingan, dan mekanisme untuk membantu menentukan prioritas tindak lanjut. Penelitian ini bertujuan mengembangkan Tumbuh Posyandu, yaitu ekosistem digital berbasis dashboard Web dan aplikasi Android yang mengintegrasikan pencatatan layanan, evaluasi antropometri, prioritas pemantauan, rujukan, laporan, notifikasi, dan edukasi bagi orang tua. Pengembangan dilakukan menggunakan **[metode penelitian yang benar-benar digunakan]**. Backend Express menghitung empat indeks antropometri berdasarkan tabel LMS WHO. Nilai Z-score kemudian ditransformasikan dan digabungkan menggunakan Simple Additive Weighting dengan bobot BB/U 0,25, TB/U 0,30, BB/TB 0,25, dan IMT/U 0,20. Untuk mengakomodasi risiko gizi lebih dan obesitas, prioritas akhir mengambil tingkat tertinggi antara kategori SAW dan aturan minimum antropometri. Evaluasi dilakukan melalui **[jumlah]** skenario pengujian fungsional, **[jumlah]** kasus validasi perhitungan, dan **[jumlah/jenis responden]** pada pengujian **[SUS/UAT/metode lain]**. Hasil menunjukkan **[hasil empiris, bukan asumsi]**. Sistem berhasil **[klaim yang didukung data]**, tetapi masih terbatas pada **[batas penelitian]**. Tumbuh Posyandu berpotensi mendukung kesinambungan informasi dan prioritas pemantauan, dengan syarat validasi ahli, tata kelola data, serta pengujian operasional lebih lanjut.

**Kata kunci potensial:** Posyandu digital; antropometri; Z-score WHO; Simple Additive Weighting; pemantauan pertumbuhan; aplikasi kesehatan; conversational AI.

Jangan menghapus placeholder sampai data evaluasi benar-benar tersedia.

---

## 20. Tabel dan gambar yang sebaiknya masuk artikel

1. diagram konteks tiga aktor dan integrasi eksternal;
2. arsitektur Web–Mobile–API–database;
3. activity diagram pengukuran hingga prioritas;
4. ERD ringkas 14 tabel;
5. tabel kebutuhan fungsional per aktor;
6. tabel kriteria, normalisasi, dan bobot SAW;
7. contoh perhitungan manual satu atau beberapa alternatif;
8. confusion/error table validasi antropometri;
9. tabel hasil black-box/UAT;
10. tabel hasil SUS atau penerimaan pengguna;
11. tabel perbandingan dengan penelitian terdahulu;
12. screenshot terpilih yang tidak memuat identitas nyata.

---

## 21. Klaim yang boleh dan tidak boleh dibuat

| Status | Contoh klaim |
|---|---|
| Aman berdasarkan kode | Sistem menghitung empat indeks antropometri dan menyajikan kategori menurut implementasi tabel WHO. |
| Aman berdasarkan kode | Sistem memisahkan detail teknis petugas dari kontrak orang tua. |
| Aman berdasarkan test saat ini | Web, Flutter, dan konverter WHO lulus seluruh test yang dijalankan pada snapshot audit. |
| Harus dinyatakan dengan catatan | Backend memiliki cakupan test luas, tetapi satu dari 283 test gagal karena assertion waktu. |
| Memerlukan validasi ahli | Bobot SAW merepresentasikan tingkat kepentingan klinis yang tepat. |
| Aman bila diatribusikan dan dilengkapi bukti | Pengujian pengguna yang dilakukan pengembang menyatakan seluruh fitur yang diuji berjalan lancar. |
| Memerlukan instrumen pengguna | Sistem mudah digunakan atau memperoleh tingkat penerimaan tertentu dari kader/orang tua. |
| Memerlukan eksperimen operasional | Sistem mempercepat pelayanan atau mengurangi kesalahan pencatatan. |
| Tidak boleh tanpa studi longitudinal | Sistem menurunkan stunting atau memperbaiki status gizi anak. |
| Tidak boleh | Sistem mendiagnosis penyakit atau menggantikan tenaga kesehatan. |

---

## 22. Kebutuhan referensi ilmiah

Daftar pustaka minimum perlu mencakup:

1. standar pertumbuhan anak WHO dan metode LMS/expanded tables;
2. regulasi/standar antropometri anak Indonesia yang digunakan untuk label kategori;
3. sumber asli metode Simple Additive Weighting;
4. dua atau lebih studi SAW bidang status gizi yang menjadi dasar kriteria/bobot;
5. penelitian sistem informasi Posyandu/KMS digital terdahulu;
6. literatur interoperabilitas dan mobile health bila relevan;
7. instrumen evaluasi seperti SUS/TAM/UTAUT bila dipakai;
8. pedoman AI kesehatan, privacy, dan human oversight bila AI menjadi kontribusi;
9. metode penelitian pengembangan atau Design Science Research yang dipilih.

Gunakan sumber primer, regulasi resmi, dan artikel peer-reviewed. Pastikan setiap bobot, ambang, instrumen, dan klaim kebaruan mempunyai sitasi. Metadata referensi tidak tersedia lengkap dalam repository, sehingga tidak boleh dibuat-buat dari komentar kode.

---

## 23. Rencana penyelesaian sebelum submit

### Prioritas wajib

1. tetapkan fokus dan jurnal tujuan, lalu ikuti template serta author guidelines-nya;
2. lengkapi sitasi WHO, regulasi Indonesia, SAW, dan penelitian terdahulu;
3. validasi bobot/aturan prioritas bersama ahli;
4. buat gold-standard test antropometri independen;
5. dokumentasikan UAT yang telah dilakukan—responden, peran, skenario, hasil, kendala, dan sign-off—serta tambahkan evaluasi usability terukur bila belum dilakukan;
6. perbaiki flaky test cooldown Gemini dan jalankan ulang seluruh gate pada commit final;
7. dokumentasikan versi software, perangkat, tanggal, dataset, dan commit;
8. pastikan izin etik dan tata kelola untuk setiap data lapangan;
9. anonimisasi screenshot, tabel, log, dan lampiran;
10. bedakan hasil teknis, hasil pengguna, dan interpretasi klinis.

### Prioritas penguatan

1. masukkan Web dan WHO converter ke CI;
2. tambahkan migration framework;
3. lakukan provider staging E2E;
4. tambahkan audit trail, backup/restore drill, dan observability;
5. uji performa untuk volume data realistis;
6. lakukan sensitivity analysis SAW;
7. evaluasi AI dengan benchmark prompt dan panel ahli;
8. siapkan diagram serta dataset uji yang dapat direplikasi tanpa PII.

---

## 24. Kesimpulan audit

Tumbuh Posyandu memiliki fondasi teknis yang lebih kuat daripada prototipe CRUD sederhana. Sistem mengintegrasikan tiga aktor, empat indeks antropometri, SAW, aturan prioritas pengaman, workflow rujukan, laporan per peran, notifikasi, dan AI edukatif dengan sejumlah kontrol keamanan. Hal yang paling bernilai secara ilmiah adalah desain pemisahan antara kalkulasi deterministik, pemeringkatan keputusan, komunikasi pengguna, dan AI.

Kesiapan artikel saat ini berada pada tahap **bahan penelitian dan implementasi yang kuat, dengan pengujian pengguna berhasil tetapi bukti empiris formal masih perlu dilengkapi**. Source code, automated test, dan keterangan hasil pengujian pengguna cukup untuk membahas desain, verifikasi teknis, serta keberhasilan fungsi awal. Bukti yang ada belum cukup untuk menyimpulkan efektivitas layanan, tingkat usability/penerimaan tertentu, akurasi klinis, atau dampak terhadap status gizi. Dengan dokumentasi formal UAT, evaluasi usability terukur, validasi ahli, uji gold standard, literatur yang tepat, dan tata kelola data lapangan, proyek ini memiliki bahan yang layak dikembangkan menjadi artikel pada jurnal nasional terakreditasi. Peringkat SINTA tujuan tidak menjamin penerimaan; kualitas kontribusi, metodologi, bukti, kebaruan, dan kepatuhan pada scope jurnal tetap menentukan.

---

## 25. Jejak bukti internal utama

- Arsitektur: `docs/ARCHITECTURE.md`
- Database: `docs/DATABASE.md`
- Security/privacy: `docs/SECURITY_AND_PRIVACY.md`
- Testing: `docs/TESTING.md`
- Schema: `backend-express/src/database/schema.sql`
- WHO/LMS: `backend-express/src/services/zscoreService.js`
- SAW: `backend-express/src/services/sawService.js`
- Prioritas akhir: `backend-express/src/services/monitoringPriorityService.js`
- Pengayaan/ranking: `backend-express/src/services/pengukuranService.js`
- Kebijakan AI: `backend-express/docs/CONVERSATIONAL_AI_POLICY.md`
- Route backend: `backend-express/src/routes/`
- Router Web: `web-dashboard/src/router/index.js`
- Router mobile: `tumbuhapp/lib/router/app_router.dart`
- Known issues: `docs/release/KNOWN_ISSUES.md`
- CI: `.github/workflows/integration-quality.yml`
