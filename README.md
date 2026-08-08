# TELLTALE

> "The officers were satisfied. My manner had convinced them. I was singularly at ease."
>
> — Edgar Allan Poe, *The Tell-Tale Heart* (1843)

His manner convinced them. His heart did not. The narrator passes every channel the officers can observe and is undone by the one he cannot govern — which, allowing for the fact that Poe's heartbeat is imaginary and ours is real, is the entire thesis below.

A recorded interview is one of the most signal-dense objects you can capture, and we keep about one percent of it.

We keep the words. Everything else evaporates — the 200 milliseconds before the number, the pitch step on the second mention of the co-founder, the blink rate tripling for eleven seconds and settling. That was all in the file. We transcribed over it.

This is notes on getting it back.

## Four channels

The transcript is the lossiest compression of a conversation available. Underneath it are at least four streams, all of them already sitting in a file you've probably already got.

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

**Prosody.** Fundamental frequency, jitter, shimmer, harmonics-to-noise ratio. These move under cognitive load whether or not you want them to. Free to extract.

**Face.** Facial action units — brow lowerer, lid tightener — plus blink rate, which is the crude one everybody forgets and which works. Runs on-device in a browser, no server, no upload.

**Blood.** This is the one. Your face flushes and drains roughly one percent with every heartbeat, far below what anyone can see. A camera can see it. You can recover heart rate and heart rate variability from pixel colour changes, contactlessly, from a webcam that cost twenty quid. A laptop lid becomes a cardiograph across the table.

Nobody in this space is using that last one, and it's free and open source.

## The move

The obvious product is a lie detector. The obvious product is bad — it doesn't work, and it's the least interesting thing you can do with four channels.

The interesting thing is **divergence between them.**

Face composed, voice steady, heart at 130. That's not a person who's calm. That's a person doing work to appear calm, and the work is visible in a channel they have no conscious access to. You can train a face. You can slow a voice. Nobody talks their way out of their own vasculature.

Composure has a cost, and the cost is measurable.

## Further out

Once four aligned channels exist, most of the good ideas are lateral rather than deeper.

**Flatness is a tell.** Rehearsed answers have *lower* variance than spontaneous ones. The cold spots on the timeline are as interesting as the spikes — someone who has said this exact paragraph forty times reads as unnaturally smooth.

**Latency is nearly free.** The pause before an answer is the cheapest signal in the stack and almost nobody instruments it. Milliseconds, no models required.

**Run it on the interviewer.** The tell is often in the question — where *you* got excited, sped up, led the witness. You'd learn more about your own diligence than theirs.

**Run it on the archive.** Every recording ever made is retroactively a dataset. Earnings calls. Your own last two years of calls. Anything with a camera pointed at a face.

**Baselines across sessions.** The same expert across five calls. Not "were they stressed" but "which topic, every single time, moves them."

**The second listener.** Human attention decays badly over sixty minutes. The machine's doesn't. Even if every individual signal is weak, an attention router that never gets bored and says *go back to 31:07* is worth having.

## What it costs

About £2–5 per hour-long interview, all in. Two of the four channels are free and run locally. Cost is not what's stopping anyone.

## Where the product is

Every layer is a commodity — capture, transcription, prosody, face, all buyable or free. The part nobody sells is the fusion: four asynchronous streams onto one axis, a per-speaker baseline, and a timeline a human will actually read. That's the whole build.

Demo path is a day. Existing recording, local processing, one HTML file with a scrubber that jumps the audio to each flagged moment. No contracts, no signups, nothing to install for whoever you show it to.

## Contents

- [docs/vendor-shelf.md](docs/vendor-shelf.md) — what's buyable, what it costs, which licence will bite you
- [docs/constraints.md](docs/constraints.md) — the version of this that survives contact with anyone who checks

Conceptual. Nothing built yet.
