# AGENTS.md

## Proje

**UzakDestek** (çalışma adı): Android cihazlara uzaktan destek.
Destek personeli Windows istemciden bağlanır; Android host'un ekranını görür ve girdiyi yönetir.
Hobi projesi: önce kendi kullanım, sonra (belki) ürünleşme. Performans odaklı.

## Kısıtlar

- Performans odaklı: donanım encode/decode, sıfır kopya pipeline, gereksiz yeniden kodlama yok.
- Ücretli altyapı yok; ücretsiz araçlar ve açık kaynak kullanılır.
- Kullanıcı Türkçe konuşuyor: dokümanlar Türkçe, kod tanımlayıcıları İngilizce.
- Windows 11 + PowerShell 7 (`pwsh`) ortamı; bash varsayma.
- Sırlar repoya yazılmaz; `.env` dosyaları okunmaz.
- **v0 yalnızca aynı yerel ağda çalışır**: internete açık port, port yönlendirme veya halka açık adres yok. Dış ağ erişimi ancak Faz 3'te relay + E2E ile gelir.
- Repo halka açık olacak: kişisel bilgi, mutlak yol, anahtar veya şifre commit edilmez.

## Yapı

```text
android-host/       # Kotlin: MediaProjection, MediaCodec, Accessibility, IME
windows-client/     # .NET 8 + WPF: FFmpeg decode, D3D11 render, WebSocket istemcisi
protocol/           # Tel formatı ve kripto el sıkışma (iki platformun ortak tanımı)
server/             # Go: signaling + relay (Faz 3)
docs/               # Mimari, protokol, güvenlik, yol haritası
.opencode/agents/   # Orkestratörün uzman alt ajanları
```

## Komutlar

- Android: `./gradlew assembleDebug` (android-host/ içinde)
- Windows: `dotnet build` (windows-client/ içinde)
- Server: `go test ./...` (server/ içinde)

## Konvansiyonlar

- Protokol değişikliği önce `docs/protocol.md`'ye yazılır; sonra iki taraf uygular.
- Her ajan yalnızca kendi dizinine yazar (bkz. `.opencode/agents/` içindeki `permissions`).
- Güvenlikle ilgili her karar `docs/security.md`'ye işlenir.
- MediaProjection ve Accessibility kısıtları tasarımın parçasıdır; atlatma hilesi aranmaz.
- Komutlar `cd` zincirlemek yerine ilgili dizinde `workdir` ile çalıştırılır.

## Ajanlar

Orkestratör: ana ajan. Uzmanlar: `android-host`, `windows-client`, `protocol`, `server`, `security`, `qa`, `docs`, `reviewer`.
