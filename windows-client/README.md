# windows-client

Windows istemci (destek tarafı) uygulaması (.NET 8 + WPF).

## Planlanan yığın

- WPF + D3DImage render
- FFmpeg (`d3d11va`) donanım decode (`FFmpeg.AutoGen`)
- WebSocket istemcisi, libsodium (NSec / Sodium.Core)
- QRCoder (eşleştirme QR üretimi)
- Kayıt: gelen H.264'ü yeniden kodlamadan MP4'e mux

## İlk görev (Faz 0)

Proje iskeletini kur: WebSocket bağlantısı, el sıkışma, H.264 decode → ekranda gösterim, fare olaylarını girdi kanalına yaz.

Build: `dotnet build`
