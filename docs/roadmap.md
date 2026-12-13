# Yol Haritası

Her fazın sonunda çalışan, test edilmiş bir dikey dilim olmalı.

## Faz 0 — LAN MVP

- [ ] Android host iskeleti: foreground service, `MediaProjection` → `MediaCodec` (sıfır kopya)
- [ ] Windows istemci iskeleti: WebSocket istemcisi, FFmpeg decode, D3D11 render
- [ ] QR eşleştirme (fingerprint + tek kullanımlık token) ve E2E el sıkışma
- [ ] Dokunma/kaydırma girdisi (`AccessibilityService`)
- [ ] Yerel ağda uçtan uca çalışan izleme + kontrol

**Kabul:** Aynı Wi-Fi'da Windows → Android: ekran görünür, tap/scroll çalışır, oturum host'tan bitirilebilir.

## Faz 1 — Girdi ve iletişim

- [ ] Metin girişi (kendi IME'miz)
- [ ] Pano senkronu (iki yön)
- [ ] Oturum içi chat

## Faz 2 — Kayıt ve dosya

- [ ] Dosya transferi (iki yön)
- [ ] Oturum kaydı (istemcide, yeniden kodlamadan MP4)
- [ ] Audit log (kim, hangi cihaz, ne zaman)

## Faz 3 — İnternet

- [ ] Go signaling + relay
- [ ] NAT arkasından bağlantı (relay yedek)
- [ ] Gerekirse WebRTC'ye yükseltme
- [ ] Çoklu cihaz listesi

## Faz 4 — Ürünleşme (opsiyonel)

- [ ] MDM/device-owner "az dokunuş" modu
- [ ] Çoklu oturum konsolu
- [ ] Paketleme, imzalama, güncelleme
