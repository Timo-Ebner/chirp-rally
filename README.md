# Chirp Rally

A two-player paddle-ball game for two phones that talk only by sound. No internet connection, no Wi-Fi, no game server, no accounts. Lay the phones top to top and they form one table. When the ball crosses the net, it flies to the other phone as a near-silent chirp.

**Play:** https://timo-ebner.github.io/chirp-rally/

## How to play

1. Open the link on both phones (Safari or Chrome). After the first load, the game itself needs no internet.
2. One player taps **Host a game**, the other taps **Join**. Allow microphone access on both.
3. Hold the phones close together with the volume up. They pair in a few seconds.
4. Lay the phones on a table, top edge to top edge, screens up. Each screen is your half of the table, and the net is the top edge.
5. Drag your finger to move your paddle. If the ball gets past you, the other player scores. First to 7 wins.

## How it works

- **Sound is the only connection.** Messages are sent with [ggwave](https://github.com/ggerganov/ggwave), a library that turns short text into tones and back. It uses ultrasound (about 15–19 kHz) first. If the phones can't hear each other that way during pairing, the host switches to audible tones, and the guest follows.
- **Only events are sent.** Each phone simulates its own half of the table. When the ball goes over the net, the phone sends one short message: where the ball crossed, its direction and its speed, plus the score. The other phone drops the ball in at the mirrored spot.
- **The flight hides the delay.** One message takes roughly a second to play. During that time the ball is "in the air" between the phones.
- **Phones never talk over each other.** Only the phone that has the ball sends a message, and the other one answers with a short acknowledgement.
- **Lost messages are repeated.** If a phone gets no acknowledgement, it sends the message again. Repeats the receiver has already handled are recognised and ignored.

## Message format

All messages are comma-separated text that starts with a type letter and carries a random session id, so other games nearby are ignored.

| Message | Meaning |
|---|---|
| `H,mode,sid` | Host invite (`mode` is `u` for ultrasound or `1` for audible) |
| `J,sid` | Guest accepts |
| `B,sid,who,seq,x,vx,vy,senderScore,receiverScore` | Ball crosses the net (position and speed ×1000, already mirrored) |
| `P,sid,who,seq,senderScore,receiverScore` | Sender missed; the other player scored |
| `A,sid,who,seq` | Acknowledgement |
| `L,sid,who` | Player left |

## Requirements and limits

- Needs HTTPS to load (browsers only allow the microphone on secure pages) and a microphone. Any recent iPhone or Android browser should work.
- The phones need to be close, roughly within half a metre. Quiet rooms work best.
- Rallies are slower than a normal online game, because every crossing of the net takes about a second of sound.
- Some phones filter out ultrasound at the speaker or microphone. Those pair and play with audible chirps instead.

## Run it yourself

It's a single `index.html` with no build step. Host it anywhere that serves HTTPS, such as GitHub Pages or Netlify. The page loads [ggwave 0.4.0](https://www.npmjs.com/package/ggwave) from jsDelivr.
