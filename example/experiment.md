# Quick test 1: can a web page talk, in our voice?

**What we were unsure about:** the whole idea depends on the page speaking aloud. We want the clearer voice from our own voice server (voice bf_alice), and we need to know that a web page opened from a file can reach it.

**The guess:** a web page can ask the voice server for speech and play it back, with no account and no internet, and can fall back to the system voice if the server is off.

**The test (5 minutes):** ask the AI for the smallest possible page: one button that says "Good morning" aloud, using the voice server at 127.0.0.1:8880. Open it. Turn the wifi off. Press the button. Then stop the server and press it again.

**What happened:**

| Check | Result |
|---|---|
| The voice server answers on this laptop, and a page opened from a file may call it | Yes. Returned a 24 kHz MP3 for voice bf_alice, and allows requests from any page (checked 12 December 2026) |
| The app plays the server's sound once for each step, and again for "Say it again" | Yes (checked with an automated run in Chrome, 12 December 2026) |
| With the server stopped, the app uses the system voice and says so on the page | Yes (same automated run) |
| Pressing Next quickly three times plays only the last step | Yes (same automated run) |
| The voice is heard through the room speakers | [PLACEHOLDER: Ben to confirm at rehearsal] |
| It still speaks with the wifi off | [PLACEHOLDER: Ben to confirm at rehearsal] |
| It speaks on a Windows laptop | [PLACEHOLDER: confirm on the day if a Windows laptop is used] |

**What we learned:** the page must wait for a button press before it speaks, because browsers block sound that starts on its own. The server takes about a second to make each new sentence, and a repeat is instant because the sound is kept.

**What it does not tell us:** whether children find the voice clear, and how the server behaves on someone else's laptop. Anyone without the server hears the system voice. A real test with children and families is still needed.

**What changed because of it:** Decision 2 in `decisions.md`.
