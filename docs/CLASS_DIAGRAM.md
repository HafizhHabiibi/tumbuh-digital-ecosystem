# Class Diagram Tumbuh Posyandu

Diagram berikut merupakan **class diagram konseptual/domain** yang diturunkan dari schema MySQL, model backend, dan service domain. Diagram ini cocok digunakan pada bagian perancangan sistem dalam paper. Karena backend memakai JavaScript modular dan bukan implementasi object-oriented murni, kelas service pada diagram merepresentasikan modul/tanggung jawab logika, sedangkan kelas entitas merepresentasikan objek domain yang dipersistensikan.

```mermaid
classDiagram
direction LR

class User {
  +String id
  +String email
  -String passwordHash
  +Role role
  +Boolean isActive
  +DateTime resetPasswordAt
  +login()
  +ubahPassword()
  +logout()
}

class Kader {
  +String id
  +String userId
  +String namaLengkap
  +String noHp
  +kelolaOrangTua()
  +kelolaAnak()
  +catatPengukuran()
  +buatRujukan()
}

class Puskesmas {
  +String id
  +String userId
  +String namaLengkap
  +String jabatan
  +String noHp
  +pantauPrioritas()
  +tindakLanjutRujukan()
}

class OrangTua {
  +String id
  +String userId
  +String dibuatOlehKaderId
  +String namaLengkap
  +String noHp
  +String alamat
  +String nik
  -String fcmToken
  +lihatPertumbuhan()
  +lihatNotifikasi()
}

class Anak {
  +String id
  +String orangTuaId
  +String nama
  +JenisKelamin jenisKelamin
  +Date tanggalLahir
  +String nik
}

class Pengukuran {
  +Integer id
  +String anakId
  +String kaderId
  +Date tanggalUkur
  +Decimal beratBadan
  +Decimal tinggiBadan
  +Decimal lingkarKepala
  +Decimal lingkarLengan
  +String insightTeks
  +InsightStatus insightStatus
  +Integer insightAttempts
}

class Pemberian {
  +Integer id
  +String anakId
  +String kaderId
  +JenisPemberian jenis
  +String dosis
  +Date tanggalPemberian
  +String keterangan
}

class Rujukan {
  +Integer id
  +String kaderId
  +String puskesmasId
  +Integer pengukuranId
  +StatusRujukan status
  +String catatanKader
  +String catatanPuskesmas
  +DateTime validatedAt
  +DateTime completedAt
  +ubahStatus()
}

class PengaturanJadwal {
  +Integer id
  +Integer hariTetap
  +Time waktuMulai
  +Time waktuSelesai
  +String lokasiDefault
  +String updatedBy
}

class JadwalPosyandu {
  +Integer id
  +String kaderId
  +Date tanggal
  +Time waktuMulai
  +Time waktuSelesai
  +String lokasi
  +String keterangan
  +DateTime reminderH1SentAt
  +DateTime reminderHSentAt
}

class Notifikasi {
  +Integer id
  +String orangTuaId
  +String judul
  +String pesan
  +TipeNotifikasi tipe
  +Boolean sudahDibaca
  +DateTime sentAt
  +tandaiDibaca()
}

class NotificationOutbox {
  +Integer id
  +Integer notificationId
  +String orangTuaId
  -String fcmToken
  +OutboxStatus status
  +Integer attempts
  +DateTime availableAt
  +String lastError
  +prosesPengiriman()
}

class RefreshToken {
  +Integer id
  +String userId
  -String tokenHash
  +DateTime expiresAt
  +Boolean revoked
  +rotasi()
  +cabut()
}

class ChatMessage {
  +Integer id
  +Integer pengukuranId
  +String clientMessageId
  +Integer replyToMessageId
  +ChatRole role
  +String content
  +ResponseType responseType
  +RequestStatus requestStatus
}

class ZScoreService {
  <<service>>
  +hitungUsiaHari(tanggalLahir, tanggalUkur)
  +validasiRentangUsiaPengukuran()
  +hitungSemuaZScore(data)
  +tentukanStatusAntropometri()
}

class SAWService {
  <<service>>
  +normalisasiPrioritasZScore(zscore)
  +hitungSAW(zscores)
  +tentukanKategoriPrioritas(skor)
}

class MonitoringPriorityService {
  <<service>>
  +tentukanPrioritasMinimumAntropometri()
  +gabungkanPrioritasPemantauan()
}

class ChatService {
  <<service>>
  +getConversation(pengukuranId)
  +sendMessage(pengukuranId, message)
  +validasiGuardrail()
}

class LaporanService {
  <<service>>
  +buatLaporanIndividualOrangTua()
  +buatLaporanIndividualTeknis()
  +buatLaporanRekapPetugas()
}

User "1" *-- "0..1" Kader : profil
User "1" *-- "0..1" Puskesmas : profil
User "1" *-- "0..1" OrangTua : profil
User "1" *-- "0..*" RefreshToken : memiliki sesi

Kader "0..1" --> "0..*" OrangTua : mendaftarkan
OrangTua "1" *-- "0..*" Anak : memiliki
Anak "1" *-- "0..*" Pengukuran : mempunyai
Anak "1" *-- "0..*" Pemberian : menerima

Kader "1" --> "0..*" Pengukuran : mencatat
Kader "1" --> "0..*" Pemberian : mencatat
Kader "1" --> "0..*" Rujukan : mengajukan
Puskesmas "0..1" --> "0..*" Rujukan : menangani
Pengukuran "1" *-- "0..*" Rujukan : menjadi konteks
Pengukuran "1" *-- "0..*" ChatMessage : membatasi percakapan
ChatMessage "0..1" --> "0..1" ChatMessage : membalas

Kader "0..1" --> "0..1" PengaturanJadwal : memperbarui
Kader "1" --> "0..*" JadwalPosyandu : membuat
OrangTua "1" *-- "0..*" Notifikasi : menerima
Notifikasi "0..1" --> "0..1" JadwalPosyandu : referensi jadwal
Notifikasi "0..1" --> "0..1" Rujukan : referensi rujukan
Notifikasi "0..1" --> "0..1" Pengukuran : referensi pengukuran
Notifikasi "1" *-- "0..*" NotificationOutbox : antrean push
OrangTua "1" --> "0..*" NotificationOutbox : tujuan

ZScoreService ..> Pengukuran : menghitung antropometri
SAWService ..> Pengukuran : menghitung ranking
MonitoringPriorityService ..> ZScoreService : memakai kategori
MonitoringPriorityService ..> SAWService : memakai prioritas SAW
ChatService ..> ChatMessage : mengelola
ChatService ..> Pengukuran : memakai konteks terbaru
LaporanService ..> Anak : menyusun laporan
LaporanService ..> Pengukuran : memakai hasil pertumbuhan
LaporanService ..> Rujukan : memakai tindak lanjut
```

## Penjelasan relasi utama

- `User` memiliki paling banyak satu profil sesuai role: `Kader`, `Puskesmas`, atau `OrangTua`.
- Satu `OrangTua` dapat memiliki banyak `Anak`.
- Satu `Anak` dapat memiliki banyak `Pengukuran` dan `Pemberian`.
- `Kader` mencatat pengukuran dan pemberian serta mengajukan rujukan.
- `Rujukan` selalu memiliki konteks satu pengukuran dan dapat ditangani satu petugas puskesmas.
- Percakapan AI dibatasi oleh `Pengukuran`; balasan assistant mereferensikan pesan orang tua yang dijawab.
- `Notifikasi` dapat mereferensikan jadwal, rujukan, atau pengukuran dan memiliki antrean pengiriman melalui `NotificationOutbox`.
- `ZScoreService`, `SAWService`, dan `MonitoringPriorityService` membentuk alur perhitungan dari data fisik sampai prioritas pemantauan akhir.
- `LaporanService` menggunakan data anak, pengukuran, dan rujukan untuk membentuk laporan sesuai peran pengguna.

## Penggunaan dalam paper

Gunakan judul gambar seperti berikut:

> **Gambar X. Class Diagram Sistem Tumbuh Posyandu**

Narasi pendamping yang disarankan:

> Class diagram Tumbuh Posyandu menggambarkan struktur entitas, hubungan antardata, serta layanan domain utama. Entitas `User` menjadi dasar autentikasi bagi profil kader, puskesmas, dan orang tua. Orang tua memiliki satu atau lebih anak yang selanjutnya terhubung dengan riwayat pengukuran, pemberian, rujukan, dan notifikasi. Pengolahan data pengukuran melibatkan layanan perhitungan Z-score, SAW, dan prioritas pemantauan. Pemisahan entitas dan layanan tersebut menjaga konsistensi data serta menempatkan perhitungan domain pada backend terpusat.

Untuk gambar pada artikel, identitas sensitif seperti nilai NIK, token, password, dan isi data anak tidak perlu ditampilkan. Diagram hanya memperlihatkan nama atribut dan relasinya.
