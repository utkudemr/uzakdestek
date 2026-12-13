# protocol

Android ve Windows tarafının ortak protokol tanımı.

## İçerik

- Mesaj tipleri ve sabitler (her iki dilde kullanılacak tanım)
- Test vektörleri (el sıkışma, AEAD, çerçeveleme)
- Şema dosyaları (v0 JSON kontrol mesajları)

Tek doğruluk kaynağı doküman: `../docs/protocol.md`. Buradaki kod onunla tutarlı olmak zorundadır.

## İlk görev (Faz 0)

Sabitleri ve test vektörlerini çıkar; Android ve Windows tarafının aynı baytları ürettiğini doğrulayacak bir uyum testi tanımla.
