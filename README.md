# Chirp Rally

A paddle-ball game for two or more phones that talk only by sound. No internet connection, no Wi-Fi, no game server, no accounts. The phones lie in a circle with their tops pointing to the middle, and each screen is one player's court. When you send the ball over your net, it flies to a **random** other player as a near-silent chirp, so nobody knows who's next. New players can join a running game at any time.

**Play:** https://timo-ebner.github.io/chirp-rally/

## How to play

1. Open the link on every phone (Safari or Chrome). After the first load, the game itself needs no internet.
2. One player taps **Start a table**.
3. To add someone, any player at the table taps **＋ Add player**. The new player taps **Join** and holds their phone next to the inviting phone, volume up. This works mid-game too, and several phones can join from one invite.
4. Lay the phones in a circle, top edges toward the middle, screens up. The net on each screen is the top edge.
5. Drag your finger to move your paddle. Hit the ball over your net and it goes to a random other player, arriving at a random spot.
6. Everyone starts a round with **3 lives** (♥♥♥ on the scoreboard). Each ball you miss costs a life. With no lives left, the ball skips you, and your screen shows your little bird lying belly up, feet in the air, to a sad trombone and a soft music-box tune. The last player with lives left wins the round. A new round starts automatically and everyone is back.

Each player gets a colour (Coral, Sun, Mint, Sky…). The scoreboard at the top shows everyone at the table.

## Getting new players in

- **Start screen:** tap **Get the game for friends**. It shows a QR code for the play link, a **Share link** button (the phone's share sheet, or it copies the link), and **View on GitHub**.
- **Pause:** every player has a **Pause** button. It opens a dialog with a QR code that opens the game, plus **＋ Add player**. New players scan the code, tap **Join**, and hold their phone next to the one showing the code.
  - **The host** (who started the table) pauses the whole game on every phone. **Resume** carries on for everyone. If a paused phone hears nothing from the host for 30 seconds, it resumes on its own.
  - **Everyone else** only sits out. Their balls are passed on, the others keep playing, and the ball skips them until they tap **Back in**. Their chip shows ⏸ on every phone. If a ball still reaches them, it's passed straight on.

## Special balls

The player who started the table has a **Balls** button. It opens a panel where they turn special balls on or off, each type separately. Every phone at the table follows the host's choice, including players who join later.

With special balls on, about half of all serves are a random special ball, and a normal ball sometimes turns special as it crosses a net.

| Ball | What it does |
|---|---|
| **Multiball** | Splits in two when it's hit, so two balls are in play. The extra ball has a thin ring; when it's missed, nobody re-serves, so the table goes back to one ball. |
| **Fireball** | Flies about 55% faster, with a flickering flame trail. |
| **Teleport ball** | Blinks, and about once a second jumps sideways to a new spot. It never jumps right in front of your paddle. |
| **Rainbow comet** | Pulls a long rainbow tail behind it. |
| **Shine ball** | Glows and lights up the court around it. |
| **Frozen ball** | An icy ball with a spinning snowflake. When it lands on your court, your paddle freezes in a block of ice and can't move. Rub the screen fast, back and forth, to thaw it. The ball flies 20% slower to give you time. |

### Thawing a frozen paddle

Only fast rubbing counts; slow swiping does nothing. About three screen widths of quick rubbing melts the ice completely. You can watch it go:

- the "Ice %" label above the paddle counts down
- the block gets thinner and clearer, and its corners round off
- frost spikes on top and icicles underneath shrink
- cracks spread across the block
- meltwater drips off, and the block glows warm while you rub, with steam rising
- the frost creeping in from the screen edges fades

Stop rubbing and the ice slowly grows back. On a keyboard, tapping the arrow keys also rubs.

## How it works

- **Sound is the only connection.** Messages are sent with [ggwave](https://github.com/ggerganov/ggwave), a library that turns short text into tones and back. It uses ultrasound (about 15–19 kHz) first. If the first two phones can't hear each other that way, the table switches to audible tones.
- **Every phone hears everything.** Sound is a shared medium, so each phone keeps its own copy of the player list and scores by listening to all messages. Every ball message carries the full scoreboard. Lost lives only go up within a round, so phones merge them by taking the highest value. A player with 3 lost lives is out, so no phone sends them a ball.
- **Only events are sent.** Each phone simulates its own court. When the ball goes over the net, the phone sends one short message: who gets the ball and how fast it's going. The receiver drops it in at a random spot and angle. The roughly one second of sound is the ball's flight time.
- **Listen before talking.** Before chirping, a phone checks its microphone for someone else's chirp in the same frequency band. If it hears one, it waits until the air is quiet, plus a short random delay.
- **Lost messages are repeated.** The receiver of a ball confirms it. If no confirmation arrives after four tries, the sender assumes that player is gone and passes the ball to someone else.
- **Self-healing.** A phone that is told it has left, or finds itself alone, says hello again so the others re-add it. A player who leaves hands their balls on first. If the table goes quiet for 20 seconds with no ball anywhere, the first player in the list serves a new one automatically, and everyone else gets a button to do it too. If two phones pick the same colour, one of them switches.

## Message format

All messages are comma-separated text with a type letter and a random table id, so other tables nearby are ignored. Player ids are single letters.

| Message | Meaning |
|---|---|
| `H,mode,table,inviter,round,scores,fx,paused` | Invite (`mode` is `u` for ultrasound or `1` for audible; `paused` is `1` while the host has paused) |
| `J,table,id,nonce` | Hello: "I'm at the table". New phones pick their own free id |
| `B,table,from,seq,to,speed,round,scores,fx,kind` | Ball goes to player `to` |
| `A,table,from,seq,to` | Ball received |
| `P,table,from,round,sender,scores,fx` | `from` missed the ball `sender` sent and lost a life |
| `L,table,id` | Player `id` left or stopped answering |
| `Z,table,host,on` | Host paused (`1`) or resumed (`0`); repeated about every 8 s while paused |
| `S,table,id,on` | Player `id` sits out (`1`) or is back in (`0`); repeated about every 15 s while sitting out, forgotten after 40 s without a repeat |

`scores` lists each player's id and lost lives, for example `a1b0c3` (3 means out). `fx` is the host's special-ball setting: a version number plus the enabled types, for example `4mfs`; phones adopt the highest version they hear. `kind` is the ball type: `n` normal, `m` multiball, `f` fireball, `t` teleport, `r` rainbow, `s` shine, `z` frozen. Upper case marks an extra ball from a multiball split.

## Requirements and limits

- Needs HTTPS to load (browsers only allow the microphone on secure pages) and a microphone. Any recent iPhone or Android browser should work.
- All phones need to hear each other, roughly within a metre. Quiet rooms work best.
- Up to 26 players. Colours repeat after 8.
- Rallies are slower than a normal online game, because every pass takes about a second of sound.
- Some phones filter out ultrasound at the speaker or microphone. If any phone at a table can't hear ultrasound, start the table with that phone.

## Run it yourself

It's a single `index.html` with no build step. Host it anywhere that serves HTTPS, such as GitHub Pages or Netlify. The page loads [ggwave 0.4.0](https://www.npmjs.com/package/ggwave) and [qrcode-generator 1.4.4](https://www.npmjs.com/package/qrcode-generator) from jsDelivr.
