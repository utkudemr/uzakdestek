# Güvenlik

## Tehdit modeli

| Tehdit | Etki | Karşı önlem |
|---|---|---|
| Relay/sunucu ele geçirilmesi | Ekran ve girdi sızabilir | Uçtan uca şifreleme; relay anahtar görmez |
| Ağ dinleme (LAN/dış ağ) | Trafik okunur | TLS 1.3 + E2E AEAD |
| Sahte istemci | Yetkisiz bağlantı | Cihaz anahtarı + tek kullanımlık pairing token |
| Replay | Eski oturum tekrar oynatılır | Yön başına sayaç, nonce, süreli token |
| Kötü niyetli destek personeli | Gizli izleme | Host'ta görünür oturum göstergesi, kasiyerin tek dokunuşla bitirmesi, audit log |
| Cihaz hırsızlığı | Anahtar sızabilir | Özel anahtarlar Android Keystore'da; eşleşmiş istemciler iptal edilebilir |

## Kapsam sınırı (v0)

Yalnızca aynı yerel ağ. Host internete açık port dinlemez; router'da port yönlendirme yapılmaz. Aynı ağ güvenlik sınırı sayılmaz: eşleştirme, onay ve E2E şifreleme LAN'da da zorunludur.

## İlkeler

- **Uçtan uca**: Oturum anahtarı iki uçta türetilir; relay asla anahtar görmez.
- **Kalıcı kimlik**: Cihaz başına Ed25519 (imza) + X25519 (ECDH). Android tarafında özel anahtar Keystore'da.
- **İlk eşleştirme**: QR = `[host public key fingerprint][LAN IP][tek kullanımlık token, 60 sn]`.
- **Onay**: Host ekranında "Uzak destek aktif" göstergesi; kasiyer tek dokunuşla oturumu bitirir.
- **Sabit şifre yok**: Klasik VNC parola modeli (8 karakter + DES) kullanılmaz.
- **Audit**: Kim, hangi cihaza, ne zaman, ne kadar süre bağlandı; oturum kaydıyla eşleştirilir.

## Bilinen kısıtlar (tasarımın parçası)

- `MediaProjection` onayı her oturumda sistem tarafından sorulur (Android 14+ özellikle); kodla atlatılamaz.
- `AccessibilityService` ile girdi enjeksiyonu kullanıcı tarafından açılmalıdır.
- Play Store dağıtımında Accessibility kullanımı politika incelemesine tabidir; kişisel kullanımda sideload.
- Root/MDM ile sessiz erişim bu sürümün kapsamı dışında (Faz 4).

## Sırlar

- Cihaz özel anahtarları Keystore dışına çıkmaz.
- Sunucu sırları `.env` içinde; repoya yazılmaz.
