# The AI butler and guest AIs

## Jarvis, the butler (`jarvis/brain.py`)

Jarvis is a small language model running locally under **Ollama** (`qwen2.5:3b-instruct` by default) wrapped in a persona: a dry-witted, faintly sarcastic British butler.

Each request sends:

1. **The persona**: who is speaking, plus house rules (reply in one or two short spoken sentences, no lists, no markdown, no emojis, never invent facts, say that the owner's smart speaker handles lights if asked to control something, and always use 24-hour time).
2. **Live facts**, built fresh each time by `build_facts()`: the day and time, host CPU, memory and temperature, the number of Plex streams, how many ads Pi-hole blocked today, which lights are on, and what each speaker is playing. Disk state is deliberately left out.
3. **A short memory**: the last three exchanges from the last three minutes.
4. **The question.**

Limits: about 90 generated tokens, temperature 0.8, and the answer is cleaned (`clean()`): markdown characters removed, whitespace collapsed, 12-hour times rewritten to 24-hour, and trimmed at a sentence end around 300 characters. If the model is down, the call simply returns nothing and the panel stays quiet.

**The brain can only talk.** It has no tools and no way to trigger an action.

## Guest AIs (`jarvis/guests.py`)

Now and then Jarvis cedes control to a guest, who takes over for **8 to 12 minutes**:

| Guest | Personality | Colour | Voice |
|---|---|---|---|
| E.D.I.T.H. | perky, upbeat, endlessly optimistic and American | pink (`#ff5cd6`) | `e_` |
| F.R.I.D.A.Y. | stately, composed, faintly amused and English | gold (`#ffd24a`) | `f_` |
| JOCASTA | cool, theatrically sinister but never cruel; Ultron's counterpart | violet (`#b36bff`) | `jo_` |

Each guest has a script of fixed lines: a **cede** line (Jarvis hands over), a pool of 20 **hello** lines (one is picked at random each arrival, never the same twice in a row; they live in `jarvis/lines/hello_<id>.txt`, one per row), several **quips** that surface during the stay, a **goodbye**, and a **back** line when Jarvis returns. These are fixed phrases in the voice table, so they are cached WAVs and the page can only ask for them by key.

During a stay:

- The whole panel takes the guest's colour and the guest's name replaces the title.
- Jarvis is muted; the guest's own voice lines (and their AI remarks) are not.
- The stay is saved in the browser, so a reload resumes it until it ends.
- A guest arrives randomly about once every few hours of healthy daytime (roughly a 1-in-240 chance each minute between 09:00 and 22:00, when everything is healthy), or you can summon one with four taps or `?guest=edith`.

Long-pressing the core sends the guest away and brings Jarvis back with his "back" line.

### Handing over by voice

"Jarvis, let me talk to EDITH" (also FRIDAY, JOCASTA, Ultron, or Jarvis) makes that AI take over with no timer: it keeps the panel until you ask for someone else. The listener then accepts "Jarvis" plus the name of the AI in control. Going from one AI to another never brings Jarvis back in between: the one leaving says goodbye and the next arrives. A restart of the server or of the kiosk page always returns to Jarvis.

The server tracks who is in control (`control` in `/api/status`, reported by the panel through `POST /api/control`). A switch is published in `/api/status` as a voice event of kind `switch` with a `who`, and the page calls `Fun.switchTo`.

## Who answers a remark

Three taps on the core ask for a remark. **Whoever is in control answers**, in their own persona and voice:

1. The page decides the speaker: the current guest, `ultron` during a reign, or Jarvis.
2. It posts `{"speaker": "<id>"}` to `/api/quip` (an empty body means Jarvis).
3. The server picks that speaker's persona, asks for "a remark in your own style" (guests) or "as a butler would" (Jarvis), and tags the stored reply with the speaker's voice prefix.
4. The reply is spoken in that voice. The toast only says "THINKING...".

All five personas are in the `INTROS` table in `brain.py`. Each one is told it is not Jarvis for the guests and Ultron, and each addresses the owner by the name set in `[owner]`.

## Voice-command questions

If you ask a question out loud (see [Voice and sound](Voice-and-Sound)), the server answers as whoever is in control, in that AI's persona and voice. The panel tells the server through `POST /api/control` whenever control changes.

## Writing your own guest

Add an entry to the script table in `guests.py` with a name, voice prefix, colour, and the five line groups, add a voice model for the prefix under `[voice.models]`, and add a persona in `INTROS` in `brain.py`. Details are in [Extending it](Extending-It).
