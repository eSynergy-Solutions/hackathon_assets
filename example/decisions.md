# Decisions: Ready, Steady, Go

One entry per decision. We never delete an entry. If we change our minds, we add a new entry and say which one it replaces.

## Decision 1: one web page, nothing to install

- **We chose:** a single file that opens in a web browser.
- **Why:** it can be built and shown in an afternoon, and it runs on any laptop or phone.
- **We did not choose:** a phone app from an app store. It takes weeks and needs accounts.
- **Look again if:** families need it to work from the phone's home screen.

## Decision 2: our own voice server, with the system voice as a back-up

- **We chose:** the voice server running on this laptop (address 127.0.0.1:8880, voice bf_alice, a British female voice). If the page cannot reach it, it uses the system voice.
- **Why:** the server's voice is clearer and more natural. It is free, needs no account, and sends nothing over the internet. The back-up means the page never goes silent.
- **We did not choose:** a paid voice service (needs an account and a key), or only the system voice (works everywhere but sounds flatter).
- **Evidence:** `experiment.md`.
- **Look again if:** children find the voice hard to understand, or the app must work on a laptop without the server. Other voices on the server: bf_emma, bf_isabella, bf_lily, bm_fable, bm_lewis, bm_george.

## Decision 3: a fixed list of steps in the first version

- **We chose:** six steps written into the page.
- **Why:** it is the smallest thing that proves the idea.
- **We did not choose:** a screen where a parent edits the steps. It is useful, but it doubles the work.
- **Look again if:** a parent tries it and asks for different steps. They will.

## Decision 4: say the step number, and add "Say it again"

- **Found by:** trying the first version with eyes closed.
- **We chose:** each step starts with "Step 2 of 6", and a second button repeats the step.
- **Why:** without them we lost our place, and a missed step could not be heard again. Success measure 4 was not met.

## Decision 5: only one voice at a time

- **Found by:** a review of the page. A fresh AI chat, given prompt 5, should find the same problem.
- **We chose:** an "App voice" switch. When it is on, the app speaks, in the server's voice. When it is off, the person's own screen reader reads the step.
- **Why:** a screen reader user would otherwise hear two voices talking over each other.
- **Look again if:** testing with screen reader users shows a better default.
