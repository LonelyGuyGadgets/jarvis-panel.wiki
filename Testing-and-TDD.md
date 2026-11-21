# Testing and TDD

## Running the tests

```bash
python -m pytest -q            # server: about 260 tests
node --test web/logic.test.js  # panel logic: about 38 tests
```

No hardware, network or audio is needed. Both suites run in about ten seconds.

## The rule: a failing test first

Every behaviour change followed the same loop:

1. Write one test that describes the behaviour and **watch it fail for the right reason**.
2. Write the smallest change that makes it pass.
3. Run the whole suite, then look at the result in a real browser if it is visual.

The failing run is not a formality. A test that has never failed proves nothing. Several times a test failed because it asserted the wrong thing (for example a fixed phrase comes back as its own key, not as a prefix), and fixing the test first kept the code honest.

## Keeping things testable

- **Pure logic lives in `web/logic.js`.** Decisions such as which colour the core is, when to speak, how to split buttons into balanced rows, how tap patterns map to easter eggs, how a long-press is recognised, and how the Ultron tug of war resolves are plain functions with no DOM. That is what the Node tests cover.
- **The server takes its dependencies as arguments.** `Brain` takes a `post` function, `Voice` takes a `run` function, `create_app` takes sources and internal handlers. Tests pass fakes (`FakePost`, `FakePiper`, `FakeVoice`, `FakeBrain`) and never start Piper, Ollama or a network call.
- **Hardware behaviour is simulated.** Home Assistant and Govee clients are faked; the Ultron light show is tested for its snapshot, blink, restore and failsafe behaviour with a fake client and zero settle time.

## What the tests pin down

A few examples of behaviours that are specified by tests rather than by comment:

- A source that misses its deadline is abandoned, not waited for.
- Existing problems at page load stay silent; only changes are announced.
- Unknown voice keys are never synthesised, and a failed synthesis is not cached.
- The persona demands 24-hour time and `clean()` rewrites "8:40 PM" to "20:40".
- Every AI's system prompt contains the configured owner name and no unfilled placeholder.
- Each guest line is a unique, speakable phrase.
- After an Ultron show, every light ends in its previous on/off state and colour. A fake Home Assistant whose bulbs ignore their first commands proves the after-show check finds and fixes them.
- Ten buttons split 5 plus 5, never 8 plus 2.
- Six taps map to the tour, and no tap count is claimed twice.

## Checking the look

Tests cannot tell you a name is centred or a ring clears a button. For layout we drove a real browser with Playwright against the mock-data server and checked measurements, for example by scanning pixels to confirm the guest name's ink was centred within two pixels between the top of the screen and the NUC box. A visual change is not finished until it has been looked at.

## Adding a test

- Server: add a `test_*.py` under `tests/` and use the existing fakes.
- Panel: add to `web/logic.test.js` and export the function from `logic.js`.
- Keep test names as sentences that state the behaviour.
