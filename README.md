# UzakDestek (çalışma adı)

Android cihazlara Windows'tan uzaktan destek: ekran izleme, uzaktan girdi, pano, dosya transferi, chat, oturum kaydı ve audit.

Hobi projesi; performans odaklı (donanım encode/decode, sıfır kopya pipeline).

## Yapı

- `android-host/` — Kotlin host uygulaması
- `windows-client/` — .NET 8 + WPF istemci
- `protocol/` — tel formatı ve kripto el sıkışma tanımı
- `server/` — Go signaling/relay (Faz 3)
- `docs/` — mimari, protokol, güvenlik, yol haritası
- `.opencode/agents/` — geliştirme orkestrasyonu için uzman ajanlar

Başlangıç noktası: `docs/roadmap.md` (Faz 0) ve `docs/architecture.md`.
