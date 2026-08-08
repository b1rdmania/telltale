# TELLTALE

> "The officers were satisfied. My manner had convinced them. I was singularly at ease."
>
> — Edgar Allan Poe, *The Tell-Tale Heart* (1843)

His manner convinced them. His heart did not. The narrator passes every channel the officers can watch, and loses on the one he can't govern. Poe's heartbeat is imaginary. Ours is real. Otherwise the thesis is the same.

---

**Read this as an argument, not a plan.** Nothing here is built. A fair amount of it probably doesn't work: the most interesting channel is the most fragile one, and the two ideas the whole thing rests on are plausible and unmeasured. Those are marked where they come up and collected under [What's unproven](#whats-unproven).

What follows is the case for how it *might* work, written at full strength so it's worth arguing with. Knock the legs out of it where you can.

---

A recorded interview holds more than almost anything else you can capture, and we keep about one percent of it.

We keep the words. Everything else evaporates: the 200 milliseconds before the number, the pitch step on the second mention of the co-founder, the blink rate tripling for eleven seconds and settling. That was all in the file. We transcribed over it.

These are notes on getting it back.

## Four channels

The transcript is the lossiest compression of a conversation there is. Underneath it run at least four streams, all sitting in a file you probably already have.

```mermaid
flowchart LR
    A[Recording] --> B[Words<br/>what was said]
    A --> C[Prosody<br/>F0, jitter, shimmer, HNR]
    A --> D[Face<br/>action units, blink rate]
    A --> E[Blood<br/>rPPG heart rate + HRV]
    B --> F[One timestamp axis]
    C --> F
    D --> F
    E --> F
    F --> G[Where did this person<br/>stop sounding like themselves?]
```

**Words.** Solved, cheap, boring.

**Prosody.** Fundamental frequency, jitter, shimmer, harmonics-to-noise ratio. These move under load whether you want them to or not. Free to extract.

**Face.** Facial action units, brow lowerer and lid tightener, plus blink rate. Blink rate is the crude one everybody forgets, and it works. Runs on-device in a browser. No server, no upload.

**Blood.** This is the one. Your face flushes and drains by about one percent with every heartbeat, far below what anyone can see. A camera can see it. Point a twenty-quid webcam at someone and you can recover their heart rate from the colour changes in the pixels. A laptop lid becomes a cardiograph across the table.

With one condition attached, and it shapes the whole build: **this only works if you control the capture.** Compression eats the signal. The published threshold is around 10 Mb/s; a Zoom cloud recording is nearer 2, and the 4:2:0 chroma subsampling every video codec uses damages exactly the colour channels the pulse lives in. So the meeting-bot route probably can't see a heartbeat at all. Recording locally at high bitrate can. See [docs/vendor-shelf.md](docs/vendor-shelf.md) for the papers.

Heart rate variability is harder again. Average rate over thirty seconds is forgiving; beat-to-beat timing is not. Treat HR as plausible and HRV as unproven until someone measures it.

Nobody's using this channel. Possibly because of the paragraph above.

## The move

The obvious product is a lie detector. The obvious product is bad. It doesn't work, and it's the least interesting thing you can do with four channels.

The interesting thing is **divergence between them.**

Face composed, voice steady, heart at 130. That's not a person who's calm. That's a person doing work to appear calm, and the work is visible in a channel they have no conscious access to. You can train a face. You can slow a voice. Nobody talks their way out of their own vasculature.

Composure has a cost, and the cost should be measurable.

Should be. Nobody has shown it on this stack, and the channel carrying most of the weight is the fragile one. That's the bet, stated plainly rather than dressed up.

## Further out

Once four aligned channels exist, most of the good ideas are lateral rather than deeper.

**Flatness is a tell.** Rehearsed answers have *lower* variance than spontaneous ones. The cold spots matter as much as the spikes. Someone who has said this exact paragraph forty times reads unnaturally smooth.

**Latency is nearly free.** The pause before an answer is the cheapest signal in the stack and almost nobody measures it. Milliseconds. No models needed.

**Run it on the interviewer.** The tell is often in the question: where *you* got excited, sped up, led the witness. You'd learn more about your own diligence than theirs.

**Run it on the archive.** Every recording ever made is retroactively a dataset. Earnings calls. Your own last two years of calls. Anything with a camera pointed at a face.

**Baselines across sessions.** The same expert across five calls. Not "were they stressed" but "which topic, every single time, moves them."

**The second listener.** Human attention falls off badly over sixty minutes. The machine's doesn't. Even if every signal is weak on its own, something that never gets bored and says *go back to 31:07* earns its place.

## What it costs

About £2–5 per hour-long interview, all in. Two of the four channels are free and run locally. Cost is not what's stopping anyone.

## Where the product is

Every layer is a commodity. Capture, transcription, prosody, face: all buyable or free. The part nobody sells is the joining up. Four streams onto one axis, a baseline per speaker, and a timeline a human will actually read. That's the whole build.

Demo path is a day. Existing recording, local processing, one HTML file with a scrubber that jumps the audio to each flagged moment. No contracts, no signups, nothing to install for whoever you show it to.

## What's unproven

Stated here rather than buried, because the whole idea leans on it.

- **rPPG through a conference recording.** Probably doesn't work. Compression floor is about 10 Mb/s and Zoom is nowhere near it. Untested on real files.
- **HRV specifically.** Harder than heart rate. No reason yet to think it survives.
- **That divergence between channels means anything.** It's a good story and it's physiologically reasonable. Nobody has shown it predicts anything on this stack.
- **Flatness as a rehearsal signal.** Same. Plausible, unmeasured.

None of it is expensive to test. All of it should be tested before anyone says it out loud to a client.

## Contents

- [docs/vendor-shelf.md](docs/vendor-shelf.md) — what's buyable, what it costs, which licence will bite you
- [docs/constraints.md](docs/constraints.md) — the version of this that survives contact with anyone who checks

Open notes, actively wrong in places, updated as things get tested.
