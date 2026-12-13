# android-host

Android host uygulaması (Kotlin, minSdk 24).

## Planlanan yığın

- Jetpack Compose (eşleştirme QR + durum ekranı)
- `MediaProjection` + `VirtualDisplay` → `MediaCodec` giriş Surface'i (sıfır kopya H.264)
- `AccessibilityService` (dokunma/kaydırma), `InputMethodService` (metin)
- Foreground service (`mediaProjection` tipi) + "Uzak destek aktif" bildirimi
- OkHttp WebSocket (v0), libsodium (X25519 + ChaCha20-Poly1305)
- ZXing (QR)

## İlk görev (Faz 0)

Proje iskeletini kur: Gradle, foreground service, MediaProjection izni, ekranı encoder Surface'ine bağla ve H.264 access unit üret.

Build: `./gradlew assembleDebug`
