# TELLTALE

Notes on building an opt-in stress-signal timeline for recorded research interviews: what's buyable off the shelf, what it costs, and the two constraints that decide whether the thing is defensible or junk.

Conceptual. Nothing is built yet.

## The idea

An interview is recorded with the subject's explicit consent. Afterwards, the audio and video are analysed for acoustic and facial signals associated with stress, and the output is a timeline pinned to the transcript — moments where the speaker deviated from *their own* baseline, with a scrubber that jumps you to each one.

It does not tell you anyone is lying. See [Constraints](docs/constraints.md) for why that matters more than it sounds.

## The stack

| Layer | Off the shelf | Cost |
|---|---|---|
| Capture | Recall.ai meeting bot (per-participant audio streams) | $0.50/hr + $0.15/hr transcript |
| Prosody, paid | audEERING devAIce · Imentiv AI | sales call |
| Prosody, free | openSMILE / eGeMAPS | £0 |
| Face | MorphCast (on-device) · MediaPipe · py-feat | £0–enterprise |
| Cardiac | rPPG from webcam pixels (rPPG-Toolbox, pyVHR) | £0 |
| Fusion & report | build it | — |

≈ **£2–5 per 60-minute interview.** Cost is not the constraint.

Detail, licences and the traps: [docs/vendor-shelf.md](docs/vendor-shelf.md).

## Note on Hume

Hume AI's Expression Measurement API was the obvious answer to all of this — one call, video in, prosody and facial expression out. It was **sunset on 14 June 2026**. Any guide recommending it for batch analysis predates that. This shelf churns fast enough that the survey here is worth re-checking before anyone spends money against it.

## Where the product actually is

Every layer above is a commodity. The part nobody sells is the fusion: putting four asynchronous signal streams on one timestamp axis, establishing a per-speaker baseline, and writing an annotated timeline a human will actually read. That's the build.

## Demo path

Skip live capture entirely. Existing recording → openSMILE + MediaPipe locally → deviation timeline → LLM annotation → one HTML file with an audio scrubber. No contracts, no signups, about a day. Pay a prosody vendor only once the report reads as useful, then swap that one layer.

## Contents

- [docs/vendor-shelf.md](docs/vendor-shelf.md) — layer-by-layer survey, links, licence traps
- [docs/constraints.md](docs/constraints.md) — the science problem and the legal problem
