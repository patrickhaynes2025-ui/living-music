# Living Music

Paint a nebula with sound. A live, interactive music instrument for phones, computers and gallery walls: every note pours coloured gas into a WebGL nebula, and when you finish you take home the painting and the recording.

Single page, no build step. `index.html` is the whole app (Web Audio + WebGL). Hand tracking uses Google MediaPipe, served from this repo (`vendor/`, `models/`) so the site does not depend on anyone else's server.

## Ways to play

- **Touch or mouse**: left to right climbs the scale, higher up is brighter.
- **Voice** (🎙): sing or hum a held note. Your voice goes through the echo, reverb and 8D and into the recording, and paints the nebula in the colour of the note you sing. Headphones avoid feedback; the level slider in Sound can go to zero to paint without hearing yourself.
- **Conduct** (✋): the camera follows your hands, on the device only (no picture is stored or sent).
  - One open hand plays. Its height picks the note, the gas pours where your hand is. A fist is silence.
  - Two hands: the right hand plays the melody, the left hand leads the band. Raise it to swell, open it to start the beat, make a fist to stop it.
  - A fast sweep of either hand pushes the gas.
- **Finish**: high-resolution PNG of the nebula (with and without caption), the whole session's sound, and the film if you chose to film.

## Links

- `…/` normal
- `…/#conduct` opens straight into conducting
- `…/#gallery` gallery mode (controls hidden, plays itself when nobody is there)
- `…/#gallery-conduct` the gallery hero setup: gallery mode with the camera on

## Running it in a gallery

1. A computer with a webcam facing the visitor, a big screen, speakers (or headphones).
2. Chrome, opened in kiosk mode so sound and camera start without anyone tapping:
   `chrome --kiosk --autoplay-policy=no-user-gesture-required "https://<site>/#gallery-conduct"`
3. The first time, allow the camera once. Chrome remembers it for the site.
4. Light the visitor's hands from the front; a dark or back-lit room makes tracking unreliable.

Exit gallery mode with Esc, by tapping the top-right corner 4 times, or by moving the mouse and clicking Exit gallery.

## Known limits

- In gallery mode the keepsake has no way to reach the visitor's own phone yet (that needs a small upload service and a QR code).
- Hand tracking on older phones can drop the frame rate of the nebula.
- Loops record what you play with touch, keys or hands; your live voice is in the session recording but not in loops.
