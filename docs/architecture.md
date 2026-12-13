# Mimari

## Hedef

Android cihazı (host) Windows istemciden (destek personeli) uzaktan görüntülemek ve yönetmek.
Ürün tanımı: *"POS kasiyerine 'şunu yap' demeden, destek masasının cihazı görüp sorunu kendi çözebildiği, uçtan uca şifreli ve cihazda görünür bir uzak destek aracı."*

MVP kapsamı: ekran izleme, uzaktan girdi, pano senkronu, dosya transferi, chat, oturum kaydı, audit log.

## Bileşenler

```text
┌─────────────────────┐        ┌──────────────────┐        ┌─────────────────────┐
│  Android host       │        │  Relay/Signaling  │        │  Windows istemci    │
│  (Kotlin)           │◄──────►│  (Go, Faz 3)      │◄──────►│  (.NET 8 + WPF)     │
│                     │        │                  │        │                     │
│ MediaProjection     │        │ sadece şifreli   │        │ FFmpeg (d3d11va)    │
│ → MediaCodec (HW)   │        │ bayt taşır       │        │ → D3D11 render      │
│ Accessibility + IME │        │ audit → DB       │        │ girdi → kanal       │
└─────────────────────┘        └──────────────────┘        └─────────────────────┘
        │                                                              │
        └────────────── E2E: X25519 → ChaCha20-Poly1305 ───────────────┘
                     (relay içeriği asla çözemez)
```

## Teknoloji seçimleri

| Katman | Seçim | Neden |
|---|---|---|
| Android host | Kotlin, minSdk 24, Compose | Modern; POS'lar eski Android olabilir |
| Ekran yakalama | `MediaProjection` + `VirtualDisplay` → doğrudan `MediaCodec` giriş Surface'i | Sıfır kopya: ekran → kodlayıcı tek pipeline |
| Video kodlama | `MediaCodec` donanım H.264, low-latency + CBR + kısa I-frame aralığı | Her cihazda var, düşük gecikme |
| Girdi | `AccessibilityService` (`dispatchGesture`) + kendi `InputMethodService` | Rootsuz standart yol |
| Android ağ | v0: OkHttp WebSocket · v1: WebRTC SDK | v0 basit ve hızlı debug |
| Windows istemci | .NET 8 + WPF | Hızlı UI, iyi tooling |
| Video decode | FFmpeg (`d3d11va`) + D3DImage render | GPU'da çöz, düşük CPU |
| Kayıt | Gelen H.264'ü yeniden kodlamadan MP4'e mux | Kalite kaybı yok, bedava kayıt |
| Kripto | libsodium: X25519 + ChaCha20-Poly1305 | Endüstri standardı |
| Eşleştirme | QR (fingerprint + IP + tek kullanımlık token) | Şifresiz, TOFU + pinning |
| Relay (Faz 3) | Go + WebSocket; ileride Pion + coturn | Tek dilde signaling + relay |
| Auth/audit | Supabase (JWT + Postgres) veya SQLite + JWT | Hobi ölçeğinde ikisi de yeter |

## Veri akışı

1. **Host**: `MediaProjection` → `VirtualDisplay` → `MediaCodec` giriş Surface'i → H.264 access unit.
2. **Kanal**: `video`, `input`, `clipboard`, `files`, `chat`, `control` (bkz. `protocol.md`).
3. **İstemci**: FFmpeg `d3d11va` decode → D3D11 render; kayıt = gelen H.264'ü MP4'e mux.
4. **Girdi**: istemci olayı → host `AccessibilityService` (dokunma/kaydırma) veya IME (metin).

## Kararlar

- **v0 transport**: LAN üzerinde doğrudan WebSocket (TLS + sertifika pinning); E2E el sıkışma uygulama katmanında.
- **v1**: gerekirse WebRTC (P2P + tıkanıklık kontrolü); relay her durumda yedek yol.
- **Tek doğruluk kaynağı**: protokol `docs/protocol.md`, güvenlik `docs/security.md`.
