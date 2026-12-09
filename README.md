# Chirp Rally

A two-player paddle-ball game for phones. No game server, no accounts, no install. The two phones pair with a near-silent chirp, then play directly over a peer-to-peer connection.

**Play:** https://timo-ebner.github.io/chirp-rally/

## How to play

1. Open the link on both phones (Safari or Chrome).
2. One player taps **Host a game**, the other taps **Join**. Allow microphone access on both.
3. Hold the phones close together (10–30 cm) with the volume up. They pair in a few seconds.
4. Drag your finger to move your paddle. Your paddle is always at the bottom of your own screen. First to 7 wins.

If silent pairing doesn't work after two attempts, the host switches to audible chirps automatically.

## How it works

- **Pairing by sound.** WebRTC needs both sides to swap connection details before they can talk. The page compresses those details from about 1 KB to at most 140 characters and sends them as sound with [ggwave](https://github.com/ggerganov/ggwave). It uses ultrasound (about 15–19 kHz) first and falls back to audible tones.
- **The handshake.** The host plays its invite, then listens. The guest decodes it, builds a reply and plays it back in the gap. The host repeats the invite until it hears a reply.
- **Peer-to-peer play.** After pairing, the phones talk directly over a WebRTC data channel. The microphone is switched off at that point.
- **Netcode.** The host's phone runs the game at 120 updates per second and sends the state about 60 times a second. The guest's own paddle moves instantly on their screen, and the ball is projected slightly ahead to hide lag.

## Requirements and limits

- Needs HTTPS, a microphone and WebRTC. Any recent iPhone or Android browser works.
- Works best when both phones are on the same Wi-Fi. Over mobile data, some carrier networks block direct phone-to-phone connections, and there is no relay server to fall back on. If pairing succeeds but the game never starts, put one phone on Wi-Fi or a hotspot.
- Two free public STUN servers (Google and Cloudflare) help each phone find its public address. They don't carry any game data.
- Some phones filter out ultrasound at the speaker or microphone; those pair with audible chirps instead.

## Run it yourself

It's a single `index.html` with no build step. Host it anywhere that serves HTTPS, such as GitHub Pages or Netlify. Browsers only allow the microphone on secure pages, so opening it over plain `http://` on your local network won't work.

The page loads [ggwave 0.4.0](https://www.npmjs.com/package/ggwave) from jsDelivr.
