# Mandi Awaaz

A voice-first crop price assistant for small farmers in Andhra Pradesh and Telangana.
The farmer taps one big mic button and asks, in Telugu, Hindi or English, what a crop
is selling for in a nearby mandi. The app answers out loud in the same language and
shows a large price card.

## Run it (one command)

    docker compose up --build

Then open http://localhost:8080 in **Chrome or Edge** and allow the microphone.

Without Docker, you can also just open `index.html` in Chrome.

## Try saying

- "Ee roju mirchi rate entha Guntur mandi lo?"
- "Cotton price in Kurnool"
- "Which mandi is paying more?" (after asking about a crop)
- "Again" or "Stop"

## How it handles real-world speech

- **Noise and accents:** asks the browser for 4 possible transcripts and uses the first one
  that contains a crop or mandi it knows.
- **Mixed languages:** crop and mandi words are matched in Telugu, Hindi and English at the
  same time, so "mirchi price Guntur lo" works. The reply language follows the script spoken.
- **Misheard input:** never guesses. It says it did not catch that and asks again. If only the
  crop is heard it asks "Which mandi?". After two misses it points to the tap buttons.
- **Never stuck:** crop and mandi buttons are always on screen as a fallback.

## Notes

- Prices are sample data for the demo (see `DATA` in `index.html`). A real version would read
  daily mandi prices from a government or market data feed.
- Speech recognition needs Chrome or Edge. Voice output needs a Telugu or Hindi voice
  installed on the device.
- Built with plain HTML, CSS and JavaScript. No dependencies, served by nginx in Docker.
