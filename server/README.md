# server

Go signaling + relay sunucusu (Faz 3).

## Planlanan yığın

- Go + WebSocket (gorilla/websocket veya stdlib `nhooyr`)
- Oturum eşleştirme ve relay (yalnızca şifreli bayt taşır)
- Audit log
- İleride: Pion (WebRTC signaling), coturn (TURN)

## İlk görev (Faz 3)

Basit oda tabanlı relay: iki taraf aynı odaya bağlanınca mesajları birbirine ilet; içerik görülmez.
