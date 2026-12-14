# The prompts, in order

These are the prompts as worded for the example app. The versions for teams to copy, with [square brackets] to fill in, are in `../prompts/prompt-pack.md` and on the slides.

These are the exact words for the live demonstration. They work in any AI chat tool. Paste the brief where it says so.

## 1. Ask the AI to question you

```
Here is a one-page brief for a small app.

[paste brief.md here]

Before you build anything, interview me. Ask no more than five questions,
the most important first. For each question, give the answer you recommend
and one line saying why. Do not ask about anything you can decide yourself
and change cheaply later. List those choices at the end instead.
```

## 2. Test the risky part first

```
Before the real app, I want to test one thing. Make the smallest possible
web page, in one file: a single large button that says "Good morning" aloud.
Get the speech from our voice server: send a POST request to
http://127.0.0.1:8880/v1/audio/speech with JSON containing
model "kokoro", voice "bf_alice", response_format "mp3" and the input text,
then play the sound that comes back. If the server cannot be reached, use the
system voice instead. Nothing else.
```

## 3. Build the smallest version that works

```
Now build the first version, following the brief and my answers.
Make it one web page in a single file, with nothing to install.
Build only what is under "In the first version". Do not add anything else.
Follow "Our rules", including how the voice works (the voice server
first, the system voice as a back-up). Use plain HTML buttons so it works
with a keyboard and a screen reader.
```

The result should look like `app-v1.html`.

## 4. Change one thing at a time

```
I tried it with my eyes closed. Two problems:
1. I lost track of which step I was on.
2. I could not hear a step again.
Start each step with "Step 2 of 6", and add a second button, "Say it again".
Change nothing else.
```

## 5. Ask a fresh chat to review it

Open a new chat, so the reviewer has not seen your conversation. Paste the brief and the page.

```
You are reviewing a small app for a child with sight loss. Here is the brief
and here is the page. Do not rewrite it. List the three most serious problems
for a person who uses a screen reader or the keyboard alone, the most serious
first. For each one, say how I can check it myself.
```

A good review should find that a screen reader and the app voice talk at the same time. That is Decision 5, and the result is `app.html`. If the reviewer misses it, ask: "What happens if I use a screen reader with this page?"

## 6. Write down what you decided

```
Summarise what we decided in this chat as a short list. For each decision:
what we chose, why, what we did not choose, and when to look again.
```
