# Tel Protokolü (v0 taslağı)

Durum: taslak. Protokol değişiklikleri önce buraya yazılır, sonra iki taraf uygular.

## Taşıma

- **v0**: LAN üzerinde WebSocket over TLS. TLS sertifikası self-signed; parmak izi QR ile pinlenir.
- **Faz 3**: aynı çerçeveleme WebRTC DataChannel / video track üzerinde taşınabilir.

## El sıkışma

1. Her iki taraf `hello` gönderir: protokol sürümü, cihaz kimliği, kalıcı X25519 public key, tek kullanımlık nonce.
2. Ephemeral X25519 anahtar çiftleri üretilir; ECDH ile ortak sır hesaplanır.
3. `HKDF-SHA256` → `k_c2h`, `k_h2c` (yön başına ayrı anahtar).
4. `pair_confirm`: host, QR'daki tek kullanımlık token'ı doğrular; başarılıysa istemci cihaz anahtarı host'ta saklanır.
5. Sonraki bağlantılar: token yerine imzalı challenge (Ed25519 cihaz anahtarı).

## Şifreleme

- `ChaCha20-Poly1305`; 12 bayt nonce = yön başına 64 bit sayaç + 32 bit rastgele başlangıç.
- Her çerçevenin AAD'si çerçeve başlığıdır (tip + uzunluk).

## Çerçeveleme

`[1 bayt tip][4 bayt uzunluk (big-endian)][şifreli yük]`

| Tip | Ad | Yük |
|---|---|---|
| 0x01 | video | video header + Annex-B access unit |
| 0x02 | input | JSON (v0) |
| 0x03 | clipboard | UTF-8 metin |
| 0x04 | chat | JSON |
| 0x05 | file | dosya header + parça |
| 0x06 | control | JSON |
| 0x07 | ping | boş |

## Video yükü

`[u32 seq][u64 pts_us][u16 genişlik][u16 yükseklik][u8 rotasyon][u8 flags (bit0 = keyframe)][Annex-B]`

- Keyframe'lerde SPS/PPS access unit'in başında gönderilir.
- İstemci kuyruğu taşarsa en eski P-frame'ler düşürülür; keyframe asla düşürülmez.

## Girdi mesajları (v0 JSON)

```json
{"t":"tap","x":0.5,"y":0.5}
{"t":"scroll","x":0.5,"y":0.5,"dy":-1}
{"t":"swipe","x1":0.1,"y1":0.9,"x2":0.1,"y2":0.2,"ms":300}
{"t":"text","s":"merhaba"}
{"t":"key","code":"BACK"}
```

Koordinatlar 0..1 normalize edilir; host ekran çözünürlüğüne çevirir.

## Kontrol mesajları

`hello`, `pair_request`, `pair_confirm`, `session_start`, `session_stop`, `ack`, `error`.

## Sürümleme

- Protokol sürümü `hello` içinde taşınır; uyuşmazlıkta oturum reddedilir.
- Geriye uyum kırıcı değişiklikte sürüm artırılır ve bu doküman güncellenir.
