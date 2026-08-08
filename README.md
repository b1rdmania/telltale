# TELLTALE

> "The officers were satisfied. My manner had convinced them. I was singularly at ease."
>
> — Edgar Allan Poe, *The Tell-Tale Heart* (1843)

His manner convinced them. His heart did not. The narrator passes every channel the officers can watch, and loses on the one he can't govern. Poe's heartbeat is imaginary. Ours is real. Otherwise the thesis is the same.

**Read this as an argument, not a plan.** Nothing is built, the best channel is the most fragile, and the two ideas it rests on are unmeasured; see [What's unproven](#whats-unproven). Everything else is stated at full strength so it's worth arguing with.

A recorded interview holds more than almost anything else you can capture, and we keep the words. Everything else evaporates: the 200 milliseconds before the number, the pitch step on the second mention of the co-founder, the blink rate tripling for eleven seconds and settling. That was all in the file. We transcribed over it.

## Four channels

```mermaid
flowchart LR
    A[Recording] --> B[Words<br/>what was said]
    A --> C[Prosody<br/>F0, jitter, shimmer, HNR]
    A --> D[Face<br/>action units, blink rate]
    A --> E[Blood<br/>rPPG pulse]
    B --> F[One timestamp axis]
    C --> F
    D --> F
    E --> F
    F --> G[Where did this person<br/>stop sounding like themselves?]
```

**Words.** Solved, cheap, boring.

**Prosody.** F0, jitter, shimmer, harmonics-to-noise ratio. These move under load whether you want them to or not. Free.

**Face.** Action units plus blink rate, the crude one everybody forgets, and it works. Runs on-device in a browser.

**Blood.** This is the one. Your face flushes and drains by about one percent with every heartbeat, far below what anyone can see. A camera can see it. Point a twenty-quid webcam at someone and you can recover their heart rate from the colour changes in the pixels. A laptop lid becomes a cardiograph across the table.

The catch shapes the whole build: **it only works if you control the capture.** Compression eats the signal below about 10 Mb/s and a Zoom recording is nearer 2, so the meeting-bot route probably can't see a heartbeat at all. Record locally and it can. [Papers here.](docs/vendor-shelf.md)

## The move

The obvious product is a lie detector. The obvious product is bad: it doesn't work, and it's the least interesting thing you can do with four channels.

The interesting thing is **divergence between them.**

Face composed, voice steady, heart at 130. That's not a calm person. That's a person doing work to appear calm, and the work shows in a channel they have no conscious access to. You can train a face. You can slow a voice. Nobody talks their way out of their own vasculature.

Composure has a cost, and the cost should be measurable.

## Further out

**Flatness is a tell.** Rehearsed answers have *lower* variance than spontaneous ones. The cold spots matter as much as the spikes.

**Latency is nearly free.** The pause before an answer is the cheapest signal in the stack and almost nobody measures it. Milliseconds, no models.

**Run it on the interviewer.** The tell is often in the question: where *you* got excited, sped up, led the witness.

**Run it on the archive.** Every recording ever made is retroactively a dataset. Earnings calls. Your own last two years.

## Where the product is

Every layer is a commodity. The part nobody sells is the joining up: four streams onto one axis, a baseline per speaker, and a timeline a human will actually read. Attention falls off badly over sixty minutes, and something that never gets bored and says *go back to 31:07* earns its place.

About £2–5 an hour-long interview. Demo is a day: existing recording, local processing, one HTML file with a scrubber. Neither cost nor effort is what's stopping anyone.

## What's unproven

- **rPPG through a conference recording.** Probably doesn't work. Untested on real files.
- **HRV.** Harder than heart rate. No reason yet to think it survives compression.
- **That divergence means anything.** Good story, physiologically reasonable, never shown to predict anything.
- **Flatness as a rehearsal signal.** Same. Plausible, unmeasured.

Cheap to test. Worth testing before saying any of it to a client.

## Contents

- [docs/vendor-shelf.md](docs/vendor-shelf.md) — what's buyable, what it costs, which licence will bite you
- [docs/constraints.md](docs/constraints.md) — the version that survives contact with anyone who checks

Open notes, wrong in places, updated as things get tested.
