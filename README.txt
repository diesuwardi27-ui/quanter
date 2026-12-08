QUANTERA — BUILD TERINTEGRASI FIREBASE

FILE UTAMA
- index.html: halaman utama dan pemanggilan file JavaScript.
- style.css: desain dan styling website (dipertahankan).
- script.js: fitur inti, materi, game, dan Duel 1 vs 1.
- quiz-system.js: bank soal 6 pelajaran, Kuis Pengetahuan, ranking, dan Olimpiade.
- features.js: login/daftar, profil, ID Card, pengumuman, chat room, dashboard admin, dan kontrol akses.
- community-features.js: fitur komunitas, User Blocking Center, moderasi, turnamen, dan pengelolaan ban.
- firebase-config.js: konfigurasi Firebase.
- FIREBASE_RULES.txt: Firestore Rules dan Realtime Database Rules.
- spaceinmateri-logo.svg: logo.

ATURAN AKSES
- FREE: hanya dapat membuka ID Card untuk mengirim foto kartu pelajar fisik dan mengajukan aktivasi.
- PREMIUM: dapat membuka semua fitur pengguna, termasuk Kuis Pengetahuan, Duel, komunitas, dan Room Turnamen.
- ADMIN: dapat membuka semua fitur pengguna serta fitur pengelolaan khusus Admin.
- Status Premium dan role Admin dibaca dari dokumen Firestore users/{UID}; pengguna tidak dapat mengaktifkan Premium sendiri.
- Persetujuan ID Card terpisah dari persetujuan Premium.

KUIS PENGETAHUAN
- Mode default Campuran berisi 50 soal acak dari Fisika, Cuaca, IPA, IPS, Benua, dan Ilmuwan.
- Bank berisi 30 soal untuk setiap mata pelajaran (180 soal keseluruhan).
- Pengguna dapat memilih satu mata pelajaran khusus; mode mata pelajaran khusus memakai bank soal pelajaran tersebut.
- Setiap soal memiliki empat pilihan, indeks jawaban benar, dan pembahasan yang ditampilkan setelah pengguna menjawab.

DUEL KUIS 1 VS 1
- Pemain dapat memilih Campuran atau satu dari enam mata pelajaran.
- Jumlah soal yang tersedia: 5, 10, 15, 20, 25, atau 30.
- Host membuat room dan membagikan kode 6 karakter. Teman memasukkan kode untuk bergabung.
- Kedua pemain harus memakai versi source code yang sama dan memiliki akses Premium/Admin.
- Duel memakai Firestore pada koleksi duelRooms dan subkoleksi answers.

USER BLOCKING CENTER
- Pengguna Premium/Admin dapat memasukkan UID akun yang ingin diblokir.
- Daftar blokir hanya menampilkan blokir yang dibuat oleh akun sendiri.
- Pengguna dapat membuka blokir dari daftar tersebut.
- Pemeriksaan chat pribadi juga memeriksa apakah salah satu pihak memblokir pihak lain.
- Aturan Firestore userBlocks membatasi pembacaan pada data yang dibuat oleh pengguna atau data yang memblokir UID pengguna tersebut.

TURNAMEN
- Room Turnamen adalah menu peserta Premium.
- Pengaturan Turnamen adalah menu khusus Admin dan tetap terpisah.
- Admin membuat turnamen dengan 30 soal dari bank soal codingan, kapasitas 50 peserta, dan durasi 300 detik per soal.
- Pendaftaran peserta dan penghitung peserta memakai transaksi Firestore.

SETUP FIREBASE
1. Ekstrak semua file ke satu folder; jangan pisahkan file.
2. Isi firebase-config.js dengan konfigurasi project Firebase milikmu.
3. Aktifkan Authentication > Sign-in method > Email/Password.
4. Buat Firestore Database dan Realtime Database.
5. Salin bagian Firestore Rules dan Realtime Database Rules dari FIREBASE_RULES.txt ke tab Rules masing-masing, lalu Publish.
6. Jalankan melalui server lokal (misalnya VS Code Live Server) atau deploy ke hosting. Jangan membuka index.html melalui file://.
7. Tambahkan domain hosting di Authentication > Settings > Authorized domains.
8. Buat akun melalui halaman login. Dokumen profil dibuat dengan Document ID = UID Firebase.
9. Untuk menjadikan akun Admin, ubah users/{UID}.role menjadi admin melalui Firestore Console setelah memverifikasi UID.
10. Untuk mengaktifkan Premium, Admin memperbarui users/{UID}.premiumStatus menjadi active. Jangan memberi izin pengguna mengubah field ini sendiri.

ID CARD
- Pengguna mengunggah foto kartu pelajar fisik asli.
- Foto dikompres di browser menjadi JPEG dan disimpan sebagai Base64 di users/{UID}.studentCard.photoData, maksimal 850 KB.
- Admin dapat menyetujui atau menolak pengajuan melalui Admin Dashboard.
- Status kartu pelajar tidak otomatis mengaktifkan Premium.

CATATAN
- File musik tiktok.mp3 tidak disertakan di ZIP. Letakkan file tersebut di folder yang sama bila diperlukan.
- Penghitungan skor kuis dan Duel dilakukan di sisi browser. Untuk kompetisi berhadiah atau skor yang harus anti-manipulasi, pindahkan validasi jawaban ke backend tepercaya/Cloud Functions.
- Pastikan kedua pemain Duel menggunakan rilis bank soal yang sama.
