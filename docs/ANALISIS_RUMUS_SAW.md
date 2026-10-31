# Analisis Rumus Simple Additive Weighting (SAW)

> **Status: Aktif**  
> **Tanggal analisis:** 14 Oktober 2026  
> **Cakupan:** rumus, implementasi, alur pemeringkatan, pengujian, keterbatasan, dan rekomendasi penggunaan SAW pada Tumbuh Posyandu.

## 1. Ringkasan eksekutif

Tumbuh Posyandu menggunakan Simple Additive Weighting (SAW) untuk membantu
mengurutkan anak berdasarkan perhatian terhadap risiko kekurangan gizi. SAW
bukan alat diagnosis dan bukan satu-satunya penentu prioritas pemantauan.

Perhitungan dilakukan di backend dengan empat kriteria Z-score:

1. berat badan menurut umur (BB/U);
2. tinggi atau panjang badan menurut umur (TB/U);
3. berat badan menurut tinggi atau panjang badan (BB/TB); dan
4. indeks massa tubuh menurut umur (IMT/U).

Setiap Z-score ditransformasikan ke nilai perhatian antara 0 dan 1. Nilai
tersebut dikalikan dengan bobot kriterianya, kemudian dijumlahkan menjadi skor
akhir SAW. Semakin besar skor, semakin tinggi perhatian terhadap kekurangan
gizi.

Implementasi aktif konsisten dengan dokumentasi dan pengujian yang tersedia.
Meskipun demikian, metode ini lebih tepat dijelaskan sebagai **SAW dengan
normalisasi skala tetap berbasis Z-score**, bukan normalisasi SAW klasik yang
membandingkan setiap alternatif terhadap nilai maksimum atau minimum seluruh
alternatif.

Karena Z-score positif dipetakan menjadi nol, SAW tidak dapat menaikkan risiko
untuk gizi lebih atau obesitas. Sistem mengatasi keterbatasan tersebut dengan
lapisan prioritas minimum antropometri. Prioritas pemantauan akhir adalah
tingkat tertinggi antara kategori SAW dan prioritas minimum dari kategori
antropometri.

## 2. Lokasi implementasi

Sumber utama implementasi:

| Bagian | Lokasi | Tanggung jawab |
|---|---|---|
| Rumus SAW | [`backend-express/src/services/sawService.js`](../backend-express/src/services/sawService.js) | Normalisasi Z-score, bobot, skor akhir, dan kategori SAW |
| Integrasi pengukuran | [`backend-express/src/services/pengukuranService.js`](../backend-express/src/services/pengukuranService.js) | Menghitung Z-score, SAW, prioritas akhir, dan ranking |
| Prioritas antropometri | [`backend-express/src/services/monitoringPriorityService.js`](../backend-express/src/services/monitoringPriorityService.js) | Menentukan minimum antropometri dan menggabungkannya dengan SAW |
| Kontrak prioritas | [`backend-express/docs/PRIORITAS_PEMANTAUAN_ANTROPOMETRI_CONTRACT.md`](../backend-express/docs/PRIORITAS_PEMANTAUAN_ANTROPOMETRI_CONTRACT.md) | Menetapkan makna, batas, dan aturan prioritas pemantauan |
| Test SAW | [`backend-express/test/monitoring-priority-saw-regression.test.js`](../backend-express/test/monitoring-priority-saw-regression.test.js) | Memastikan hasil SAW dan integrasi prioritas tidak berubah |
| Test risiko tinggi | [`backend-express/test/high-risk-regression.test.js`](../backend-express/test/high-risk-regression.test.js) | Memeriksa kriteria, bobot, validasi input, dan kasus antropometri |
| Test ranking | [`backend-express/test/pengukuran-priority-ranking.test.js`](../backend-express/test/pengukuran-priority-ranking.test.js) | Memeriksa urutan prioritas, skor, tanggal, dan ID anak |

Backend merupakan sumber tunggal perhitungan. Web dashboard dan aplikasi mobile
menampilkan hasil yang diberikan API dan tidak menghitung ulang rumus SAW.

## 3. Posisi SAW dalam alur sistem

Alur perhitungan satu pengukuran adalah sebagai berikut:

```text
Data anak dan pengukuran
        ↓
Perhitungan empat Z-score WHO
        ↓
Penentuan kategori antropometri per indeks
        ↓
Transformasi Z-score menjadi nilai perhatian 0–1
        ↓
Penjumlahan berbobot SAW
        ↓
Kategori SAW: rendah, sedang, atau tinggi
        ↓
Penggabungan dengan prioritas minimum antropometri
        ↓
Prioritas pemantauan akhir
        ↓
Ranking anak
```

Sistem menghasilkan tiga konsep yang tidak boleh dicampur:

| Hasil | Sumber | Fungsi |
|---|---|---|
| Kategori antropometri | Z-score dan ambang kategori per indeks | Menjelaskan status pada BB/U, TB/U, BB/TB, dan IMT/U |
| Skor/kategori SAW | Transformasi dan agregasi berbobot empat Z-score | Memeringkat perhatian terhadap kekurangan gizi |
| Prioritas pemantauan | Nilai tertinggi antara SAW dan minimum antropometri | Menentukan urutan perhatian operasional akhir |

## 4. Input perhitungan SAW

SAW menerima empat nilai numerik:

```javascript
{
    zscore_bbu,
    zscore_tbu,
    zscore_bbtb,
    zscore_imtu,
}
```

Setiap input harus dapat dikonversi menjadi angka yang terbatas
(`Number.isFinite`). Nilai yang hilang, `NaN`, atau tidak valid menghasilkan
`TypeError`. Implementasi tidak menggunakan nilai nol sebagai fallback karena
hal tersebut dapat menyembunyikan kegagalan perhitungan Z-score.

## 5. Normalisasi Z-score

### 5.1 Rumus

Untuk setiap kriteria ke-`j`, sistem menggunakan rumus:

\[
r_j = \max(0, \min(1, -Z_j/3))
\]

Keterangan:

- \(Z_j\) adalah Z-score pada kriteria ke-`j`;
- \(r_j\) adalah nilai perhatian hasil transformasi;
- `min(1, ...)` membatasi nilai maksimum menjadi 1; dan
- `max(0, ...)` mencegah nilai menjadi negatif.

### 5.2 Hasil transformasi

| Z-score | Perhitungan | Nilai normalisasi | Interpretasi dalam SAW |
|---:|---:|---:|---|
| +3 | `-3 / 3` lalu dibatasi | 0 | Tidak menambah risiko kekurangan gizi |
| +1 | `-1 / 3` lalu dibatasi | 0 | Tidak menambah risiko kekurangan gizi |
| 0 | `0 / 3` | 0 | Tidak menambah skor |
| -0,5 | `0,5 / 3` | 0,1667 | Perhatian rendah |
| -1 | `1 / 3` | 0,3333 | Perhatian mulai meningkat |
| -1,5 | `1,5 / 3` | 0,5000 | Perhatian menengah |
| -2 | `2 / 3` | 0,6667 | Perhatian lebih tinggi |
| -3 | `3 / 3` | 1,0000 | Perhatian maksimum |
| -4 | `4 / 3` lalu dibatasi | 1,0000 | Tetap pada nilai maksimum |

Transformasi ini menjadikan semua kriteria sebagai atribut **benefit** untuk
tujuan pemeringkatan: semakin besar nilai normalisasi, semakin tinggi prioritas
perhatian.

### 5.3 Konsekuensi desain

Normalisasi menggunakan titik tetap 0 dan -3, bukan nilai anak lain. Karena itu:

- skor seorang anak tidak berubah hanya karena anak lain ditambahkan atau
  dikeluarkan dari daftar;
- hasil mudah direproduksi untuk input yang sama;
- semua Z-score positif memperoleh nilai nol; dan
- semua Z-score sama dengan atau lebih kecil dari -3 memperoleh nilai satu.

## 6. Kriteria dan bobot

Bobot aktif adalah:

| Kriteria | Field | Bobot | Persentase |
|---|---|---:|---:|
| BB/U | `zscore_bbu` | 0,25 | 25% |
| TB/U | `zscore_tbu` | 0,30 | 30% |
| BB/TB | `zscore_bbtb` | 0,25 | 25% |
| IMT/U | `zscore_imtu` | 0,20 | 20% |
| **Total** |  | **1,00** | **100%** |

TB/U mempunyai bobot terbesar, sedangkan IMT/U mempunyai bobot terkecil.
Implementasi memeriksa saat modul dimuat bahwa jumlah seluruh bobot sama dengan
1.

## 7. Perhitungan skor akhir

Untuk alternatif atau anak ke-`i`, skor akhir dihitung dengan:

\[
V_i = \sum_{j=1}^{4} w_j r_{ij}
\]

Dalam implementasi sistem:

\[
V_i =
0{,}25r_{BB/U} +
0{,}30r_{TB/U} +
0{,}25r_{BB/TB} +
0{,}20r_{IMT/U}
\]

Karena seluruh nilai normalisasi berada pada rentang 0–1 dan total bobot adalah
1, skor akhir juga berada pada rentang 0–1.

Kontribusi setiap kriteria dihitung dengan:

\[
s_j = w_j \times r_j
\]

Kemudian:

\[
V_i = s_{BB/U} + s_{TB/U} + s_{BB/TB} + s_{IMT/U}
\]

Backend mengembalikan skor akhir serta rincian nama kriteria, bobot, nilai
normalisasi, dan kontribusi skor. Nilai pada respons dibulatkan sampai empat
angka desimal.

## 8. Kategori prioritas SAW

Skor akhir dipetakan menjadi kategori:

| Rentang skor | Kategori |
|---:|---|
| \(V_i \leq 0{,}3333\) | Rendah |
| \(0{,}3333 < V_i \leq 0{,}6667\) | Sedang |
| \(V_i > 0{,}6667\) | Tinggi |

Dalam kode, pemeriksaan dilakukan dari kategori tertinggi:

```javascript
if (skorAkhir > 0.6667) return "tinggi";
if (skorAkhir > 0.3333) return "sedang";
return "rendah";
```

Nilai tepat 0,3333 termasuk rendah dan nilai tepat 0,6667 termasuk sedang.

## 9. Contoh perhitungan lengkap

### 9.1 Contoh kombinasi risiko kekurangan gizi

Input:

| Kriteria | Z-score |
|---|---:|
| BB/U | -1 |
| TB/U | -2 |
| BB/TB | -3 |
| IMT/U | +1 |

Normalisasi dan kontribusi:

| Kriteria | Z-score | Normalisasi | Bobot | Kontribusi |
|---|---:|---:|---:|---:|
| BB/U | -1 | 0,3333 | 0,25 | 0,0833 |
| TB/U | -2 | 0,6667 | 0,30 | 0,2000 |
| BB/TB | -3 | 1,0000 | 0,25 | 0,2500 |
| IMT/U | +1 | 0,0000 | 0,20 | 0,0000 |

Skor akhir:

\[
V_i = 0{,}0833 + 0{,}2000 + 0{,}2500 + 0 = 0{,}5333
\]

Karena \(0{,}3333 < 0{,}5333 \leq 0{,}6667\), kategori SAW adalah
**sedang**.

### 9.2 Semua Z-score berada di median

Jika seluruh Z-score bernilai 0, semua nilai normalisasi bernilai 0:

\[
V_i = 0
\]

Kategori SAW adalah **rendah**.

### 9.3 Semua Z-score bernilai -3

Jika seluruh Z-score bernilai -3, semua nilai normalisasi bernilai 1:

\[
V_i = 0{,}25 + 0{,}30 + 0{,}25 + 0{,}20 = 1
\]

Kategori SAW adalah **tinggi**.

### 9.4 Z-score positif dan obesitas

Misalnya seluruh Z-score yang relevan bernilai positif. Normalisasi SAW
menghasilkan nol sehingga kategori SAW dapat menjadi rendah. Namun, jika
kategori BB/TB atau IMT/U adalah obesitas, lapisan antropometri menetapkan
prioritas minimum tinggi. Hasil akhirnya tetap menjadi prioritas pemantauan
tinggi.

Contoh ini menunjukkan bahwa **kategori SAW tidak sama dengan prioritas
pemantauan akhir**.

## 10. Prioritas minimum antropometri

SAW dirancang untuk memeringkat perhatian terhadap kekurangan gizi. Untuk
menangani kondisi yang tidak terlihat oleh transformasi Z-score positif,
sistem menetapkan minimum berikut.

### 10.1 BB/U

| Status | Minimum prioritas |
|---|---|
| Berat badan sangat kurang | Tinggi |
| Berat badan kurang | Sedang |
| Berat badan normal | Tidak menaikkan |
| Risiko berat badan lebih | Tidak menaikkan sendiri |

Risiko berat badan lebih pada BB/U harus dikonfirmasi melalui BB/TB atau IMT/U.

### 10.2 TB/U

| Status | Minimum prioritas |
|---|---|
| Sangat pendek | Tinggi |
| Pendek | Sedang |
| Normal | Tidak menaikkan |
| Tinggi | Tidak menaikkan |

TB/U tinggi tidak diperlakukan sebagai indikator obesitas.

### 10.3 BB/TB dan IMT/U

| Status | Minimum prioritas |
|---|---|
| Gizi buruk | Tinggi |
| Gizi kurang | Sedang |
| Gizi baik | Tidak menaikkan |
| Risiko gizi lebih | Sedang |
| Gizi lebih | Sedang |
| Obesitas | Tinggi |

## 11. Penggabungan prioritas

Prioritas pemantauan akhir menggunakan tingkat tertinggi:

\[
P_{akhir} = \max(P_{SAW}, P_{antropometri})
\]

Urutan tingkat:

```text
rendah = 1
sedang = 2
tinggi = 3
```

Contoh:

| Kategori SAW | Temuan antropometri | Prioritas akhir | Sumber utama |
|---|---|---|---|
| Rendah | Seluruh status normal | Rendah | SAW |
| Sedang | Seluruh status normal | Sedang | SAW |
| Tinggi | Seluruh status normal | Tinggi | SAW |
| Rendah | IMT/U obesitas | Tinggi | Antropometri |
| Sedang | BB/TB gizi lebih | Sedang | Gabungan |
| Tinggi | IMT/U risiko gizi lebih | Tinggi | SAW |

Lapisan antropometri hanya dapat menaikkan atau mempertahankan hasil SAW. Ia
tidak dapat menurunkan prioritas SAW.

## 12. Mekanisme ranking

Ranking menggunakan pengukuran terbaru dari setiap anak. Daftar diurutkan
dengan aturan berikut:

1. prioritas pemantauan akhir, dari tinggi ke rendah;
2. skor SAW, dari terbesar ke terkecil;
3. tanggal ukur, dari terbaru ke terlama; dan
4. ID anak secara leksikografis sebagai pemecah seri terakhir.

Konsekuensinya, anak dengan SAW lebih kecil dapat berada di atas anak dengan
SAW lebih besar apabila prioritas akhir anak pertama dinaikkan oleh temuan
antropometri. Perilaku tersebut memang disengaja.

## 13. Bentuk hasil internal

Contoh hasil SAW:

```json
{
  "skor_akhir": 0.5333,
  "kategori_prioritas": "sedang",
  "detail": [
    {
      "nama_kriteria": "zscore_bbu",
      "bobot": 0.25,
      "nilai": 0.3333,
      "skor": 0.0833
    },
    {
      "nama_kriteria": "zscore_tbu",
      "bobot": 0.30,
      "nilai": 0.6667,
      "skor": 0.20
    },
    {
      "nama_kriteria": "zscore_bbtb",
      "bobot": 0.25,
      "nilai": 1,
      "skor": 0.25
    },
    {
      "nama_kriteria": "zscore_imtu",
      "bobot": 0.20,
      "nilai": 0,
      "skor": 0
    }
  ]
}
```

Contoh prioritas pemantauan akhir:

```json
{
  "kategori": "tinggi",
  "sumber_utama": "antropometri",
  "alasan": ["imtu_obesitas"]
}
```

Detail teknis tersebut digunakan oleh petugas sesuai kontrak akses. Orang tua
tidak menerima Z-score mentah, skor atau detail SAW, sumber internal, maupun
kode alasan. Antarmuka orang tua menerima status yang sudah dipetakan ke bahasa
yang lebih aman.

## 14. Perbandingan dengan SAW klasik

Normalisasi SAW klasik sering menggunakan keputusan relatif terhadap seluruh
alternatif, misalnya:

\[
r_{ij} = \frac{x_{ij}}{\max_i(x_{ij})}
\]

untuk atribut benefit, atau:

\[
r_{ij} = \frac{\min_i(x_{ij})}{x_{ij}}
\]

untuk atribut cost.

Implementasi Tumbuh Posyandu tidak menggunakan maksimum atau minimum populasi.
Setiap Z-score langsung dipetakan terhadap skala tetap dari 0 sampai -3.

| Aspek | SAW klasik relatif | Implementasi sistem |
|---|---|---|
| Dasar normalisasi | Nilai alternatif lain | Skala tetap Z-score |
| Perubahan komposisi data | Dapat mengubah nilai normalisasi | Tidak mengubah skor anak |
| Jenis kriteria setelah transformasi | Benefit dan/atau cost | Semua menjadi benefit perhatian |
| Interpretasi | Posisi relatif dalam matriks | Derajat perhatian berdasarkan Z-score negatif |

Agregasinya tetap menggunakan prinsip penjumlahan berbobot SAW. Untuk
penulisan akademik, istilah yang paling transparan adalah **SAW dengan fungsi
normalisasi skala tetap berbasis Z-score** atau **modified SAW** dan rumus
transformasinya harus ditampilkan secara eksplisit.

## 15. Kelebihan implementasi

1. **Deterministik.** Input yang sama selalu menghasilkan skor yang sama.
2. **Tidak bergantung pada populasi.** Penambahan anak lain tidak mengubah skor
   seorang anak.
3. **Mudah diaudit.** Rumus, bobot, detail kontribusi, dan ambang terlihat jelas.
4. **Rentang terkontrol.** Normalisasi dan skor akhir selalu berada pada 0–1.
5. **Validasi eksplisit.** Input hilang atau tidak valid ditolak.
6. **Sumber perhitungan tunggal.** Backend mencegah perbedaan rumus antara Web
   dan aplikasi mobile.
7. **Ada lapisan pengaman.** Obesitas dan gizi lebih tetap dapat meningkatkan
   prioritas walaupun skor SAW rendah.
8. **Ranking deterministik.** Tersedia tie-breaker skor, tanggal, dan ID anak.

## 16. Keterbatasan dan risiko interpretasi

### 16.1 Z-score positif selalu bernilai nol

Semua Z-score positif dipetakan menjadi nol. Akibatnya, SAW murni tidak dapat
membedakan kondisi median, gizi lebih, dan obesitas dari sisi skor. Lapisan
antropometri wajib dipertahankan apabila rumus SAW ini tetap digunakan.

### 16.2 Saturasi pada Z-score -3

Nilai -3 dan nilai yang lebih ekstrem sama-sama memperoleh nilai normalisasi
1. SAW tidak membedakan tingkat keparahan setelah titik tersebut. Pembedaan
klinis tetap harus berasal dari data antropometri dan penilaian tenaga
kesehatan, bukan dari skor SAW.

### 16.3 Potensi tumpang tindih kriteria

BB/TB dan IMT/U sama-sama menggambarkan proporsi berat terhadap panjang atau
tinggi badan. BB/U juga berkaitan dengan berat badan. Penggunaan indikator yang
berkorelasi dapat memberi pengaruh berulang terhadap aspek yang serupa.
Pemilihan empat kriteria dan bobotnya perlu dibuktikan melalui sumber ilmiah,
penilaian ahli, dan analisis sensitivitas.

### 16.4 Dasar bobot belum lengkap

Komentar kode menyatakan bahwa bobot diadopsi dari dua penelitian sejenis yang
melibatkan tenaga puskesmas atau bidan. Identitas dan metadata kedua sumber
tersebut belum tersedia dalam repository. Karena itu, bobot aktif harus
dilaporkan sebagai keputusan implementasi sampai sumber asli dan validasi ahli
tersedia.

### 16.5 Dasar ambang kategori belum tervalidasi

Pembagian skor menjadi tiga bagian mendekati 1/3 dan 2/3 mudah dipahami, tetapi
belum terdapat bukti repository bahwa ambang tersebut merupakan ambang klinis
yang tervalidasi. Kategori adalah klasifikasi operasional untuk ranking, bukan
diagnosis.

### 16.6 Pembulatan sebelum kategorisasi

Implementasi membulatkan skor akhir menjadi empat desimal sebelum menentukan
kategori. Nilai mentah yang sangat dekat dengan 0,3333 atau 0,6667 dapat masuk
ke kategori berbeda akibat pembulatan. Untuk presisi yang lebih baik,
kategorisasi sebaiknya menggunakan skor mentah dan pembulatan hanya digunakan
untuk respons atau tampilan. Perubahan ini harus disertai test batas dan
diputuskan sebagai perubahan perilaku, bukan sekadar perapian kode.

### 16.7 Skor bukan probabilitas

Skor 0,70 tidak berarti peluang penyakit 70%. Skor hanya merupakan indeks
agregasi berbobot dari transformasi empat Z-score.

## 17. Validasi dan pengujian

Pada 14 Oktober 2026, pengujian terarah dijalankan dengan perintah:

```bash
node --test \
  test/monitoring-priority-saw-regression.test.js \
  test/high-risk-regression.test.js \
  test/pengukuran-priority-ranking.test.js
```

Hasilnya:

```text
tests   : 18
passed  : 18
failed  : 0
```

Cakupan perilaku yang diperiksa meliputi:

- empat bobot berjumlah satu;
- skor nol untuk seluruh Z-score nol;
- skor satu untuk seluruh Z-score -3;
- normalisasi Z-score -1,5 menjadi 0,5;
- penolakan input Z-score yang hilang;
- hasil contoh campuran sebesar 0,5333 dan berkategori sedang;
- semua Z-score positif menghasilkan SAW rendah;
- obesitas dapat menaikkan prioritas akhir menjadi tinggi;
- prioritas akhir didahulukan sebelum skor SAW dalam ranking;
- skor, tanggal, dan ID digunakan sebagai tie-breaker; dan
- kategori prioritas yang tidak valid ditolak.

Kelulusan test membuktikan kesesuaian implementasi dengan perilaku yang
dibekukan oleh repository. Test tersebut belum membuktikan validitas klinis
bobot, ambang, atau kualitas ranking terhadap penilaian ahli.

## 18. Rekomendasi teknis dan akademik

### 18.1 Prioritas tinggi

1. Temukan dan cantumkan dua sumber asli yang menjadi dasar kriteria dan bobot.
2. Validasi relevansi kriteria, bobot, ambang, dan aturan minimum bersama ahli
   gizi, bidan, atau dokter yang sesuai.
3. Pertahankan pemisahan label antara kategori antropometri, skor SAW risiko
   kekurangan gizi, dan prioritas pemantauan akhir.
4. Jangan menampilkan atau menjelaskan SAW sebagai diagnosis.

### 18.2 Analisis yang disarankan

1. Lakukan sensitivity analysis dengan menaikkan dan menurunkan setiap bobot.
2. Periksa perubahan urutan ranking ketika bobot berubah.
3. Bandingkan ranking sistem dengan penilaian ahli, misalnya menggunakan
   korelasi peringkat apabila rancangan penelitian memungkinkan.
4. Evaluasi korelasi dan potensi penghitungan ganda antara BB/TB dan IMT/U.
5. Uji seluruh kombinasi pada batas skor 0,3333 dan 0,6667.
6. Pertimbangkan kategorisasi berdasarkan skor mentah sebelum pembulatan.

### 18.3 Rekomendasi penulisan laporan

Gunakan pernyataan berikut atau makna yang setara:

> Sistem menggunakan metode Simple Additive Weighting dengan fungsi
> normalisasi skala tetap berbasis Z-score untuk memeringkat perhatian terhadap
> risiko kekurangan gizi. Hasil SAW bukan diagnosis. Prioritas pemantauan akhir
> mengambil tingkat tertinggi antara kategori SAW dan minimum berdasarkan
> kategori antropometri untuk mengakomodasi kondisi seperti gizi lebih dan
> obesitas.

Hindari klaim berikut tanpa bukti tambahan:

- SAW mendiagnosis stunting, wasting, atau obesitas;
- bobot merupakan bobot klinis yang sudah tervalidasi;
- skor SAW adalah probabilitas penyakit;
- prioritas tinggi otomatis berarti anak harus dirujuk; atau
- sistem menggantikan keputusan tenaga kesehatan.

## 19. Kesimpulan

Rumus SAW pada Tumbuh Posyandu diimplementasikan secara konsisten dengan desain
repository. Empat Z-score diubah menjadi nilai perhatian 0–1, dikalikan bobot,
dan dijumlahkan untuk menghasilkan skor antara 0 dan 1. Hasil tersebut kemudian
dikategorikan menjadi rendah, sedang, atau tinggi.

Kekuatan utama implementasi adalah perhitungan deterministik, validasi input,
sumber perhitungan tunggal, detail kontribusi yang dapat diaudit, dan lapisan
prioritas antropometri yang menutup keterbatasan terhadap Z-score positif.

Keterbatasan utamanya adalah dasar ilmiah bobot dan ambang yang belum lengkap,
potensi tumpang tindih antarkriteria, saturasi pada Z-score -3, dan pembulatan
sebelum kategorisasi. Karena itu, hasil yang paling dapat dipertanggungjawabkan
adalah **alat bantu pemeringkatan perhatian dan pemantauan**, bukan keputusan
klinis atau diagnosis otomatis.

