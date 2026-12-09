# FAHMI AI — Versi 3.0

## Fitur V3
- Dashboard responsif Android.
- AI Chat dengan konteks percakapan berkelanjutan (maksimal 12 pesan terakhir), tersimpan lokal, dan tombol Chat Baru.
- Nomor versi aplikasi dinaikkan ke 3.0 (versionCode 3).
- Seluruh fitur dasar V2 tetap dipertahankan.
- Writer: kerangka offline dan penulisan melalui server AI.
- Image Lab: pilih dan pratinjau foto dari galeri.
- Video Lab: generator prompt image-to-video.
- Text-to-Speech memakai mesin TTS Android.
- Dikte suara jika WebView mendukung SpeechRecognition.
- Penerjemah melalui model AI terhubung.
- Prompt Maker, galeri lokal, pengaturan server.

## Build APK dari HP Android
1. Unduh dan ekstrak ZIP.
2. Buka folder proyek di AndroidIDE (pastikan versi AndroidIDE mendukung Android Gradle Plugin 8.7.3).
3. Siapkan JDK 17 dan Android SDK Platform 35.
4. Lakukan Gradle Sync.
5. Jalankan task `:app:assembleDebug` atau pilih Build APK.
6. APK debug: `app/build/outputs/apk/debug/app-debug.apk`.

## Koneksi AI tanpa API berbayar
Aplikasi mengirim permintaan ke endpoint:
- `GET /v1/models`
- `POST /v1/chat/completions`

Contoh backend bisa dijalankan dengan Ollama di komputer/server milik sendiri bersama lapisan kompatibilitas OpenAI. Atur URL server di aplikasi. Jika HP dan komputer satu Wi-Fi, gunakan IP lokal komputer, bukan `localhost` di HP.

## Batasan
- APK ini bukan model AI itu sendiri.
- Chat/terjemah/writer otomatis memerlukan server model yang berjalan.
- Foto hanya dapat dipilih dan dipratinjau; generasi/edit gambar belum diaktifkan.
- Video AI belum menghasilkan file video; menu membuat prompt untuk backend.
- TTS memakai suara Android yang tersedia; suara dan bahasa bergantung perangkat.
- RAM 4GB tidak cukup untuk kebanyakan model video generatif besar. Gunakan GPU/server eksternal milik sendiri untuk image/video.
- Untuk rilis publik, tambahkan autentikasi server, validasi input, kebijakan privasi, dan konfigurasi keamanan.


## Catatan pembaruan V3
- Konteks chat dikirim bersama pesan terbaru agar model dapat merujuk percakapan sebelumnya.
- Riwayat konteks chat disimpan secara lokal dan dibatasi hingga 12 pesan terakhir.
- Tombol **Chat Baru** menghapus konteks percakapan aktif.
- AI tetap memerlukan server model yang kompatibel; APK tidak menyertakan model AI atau API berbayar.
