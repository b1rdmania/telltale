# Vendor shelf

Surveyed August 2026. This category moves fast. Hume went from default recommendation to shut down inside a year. Check again before spending.

## 1. Capture

**[Recall.ai](https://www.recall.ai/product/meeting-bot-api)** — meeting-bot API for Zoom, Google Meet, Teams, Webex, GoTo, Slack. [$0.50 per recording hour](https://www.recall.ai/blog/new-recall-ai-pricing-for-2026) on pay-as-you-go, +$0.15/hr for built-in transcription, 7 days free storage then $0.05/media-hr per additional 30 days. Desktop Recording SDK at the same rate for in-person.

The feature that matters: **separate per-participant audio streams**. Without them you get the interviewer's voice mixed into the subject's, and the output is noise.

Alternatives: LiveKit or Daily if you host the call yourself. If interviews are already recorded, skip this layer entirely.

## 2. Transcript and diarisation

Deepgram or AssemblyAI. AssemblyAI returns sentiment and speaker labels in the same call. Commodity layer, no strong opinion.

## 3. Prosody

The gap left by Hume's shutdown.

**[audEERING devAIce](https://www.audeering.com/products/devaice/)** — SDK, Web API, and Unity/Unreal plugins. Dimensional arousal–valence–dominance model, language-independent. These are the authors of openSMILE, which makes them the most credible vendor in the category. Commercial licence via sales conversation, not a signup form. They published a [direct pitch to Hume refugees](https://www.audeering.com/after-humes-expression-measurement-api-what-matters/).

**[Imentiv AI](https://imentiv.ai/apis/)** — multimodal API across video, audio, image and text. Explicitly [positioned as the Hume replacement](https://imentiv.ai/blog/replacing-hume-ais-expression-measurement-api-heres-what-imentiv-ai-offers/). Faster to a key, less pedigree. [Pricing](https://imentiv.ai/pricing/) is quote-based.

**[openSMILE](https://github.com/audeering/opensmile)** — free, open source, and the honest layer. The eGeMAPS feature set gives you F0, jitter, shimmer, HNR and loudness: the acoustic correlates of vocal stress themselves, as raw numbers rather than a vendor's emotion label. Worth running alongside any paid vendor, because it's the part you can explain to a regulator or a sceptical client without pointing at a black box.

⚠️ **Licence trap.** audEERING's [`wav2vec2-large-robust-12-ft-emotion-msp-dim`](https://huggingface.co/audeering/wav2vec2-large-robust-12-ft-emotion-msp-dim) on HuggingFace is excellent, free, and **CC-BY-NC**. Research only. It can't ship in a commercial product without a licence from audEERING. Easy to prototype on it and find out late.

## 4. Face

Pick on privacy before accuracy.

**[MorphCast](https://www.morphcast.com/emotion-ai-html5-sdk-faq/)** — JavaScript SDK running entirely on-device in the browser. No video frame ever reaches a server. That is the strongest answer available to "where does my face go", and it sells the product rather than merely covering it.

**[Affectiva / Smart Eye Affdex](https://imotions.com/products/affectiva-facial-coding-sdk/)** — the incumbent. 15M+ faces across 90 countries, the best cross-cultural validation in the field. Enterprise sales, via iMotions.

**Free:** [MediaPipe FaceLandmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) returns 52 blendshape coefficients in-browser. [py-feat](https://py-feat.org/) gives proper FACS action units in Python. The ones usually cited are AU4 (brow lowerer), AU7 (lid tightener), plus blink rate.

## 5. Cardiac

**rPPG** — remote photoplethysmography. Heart rate and heart rate variability recovered from colour changes in webcam pixels. Open source: [rPPG-Toolbox](https://github.com/ubicomplab/rPPG-Toolbox), [pyVHR](https://github.com/phuselab/pyVHR).

Free, and it measures something in the body directly instead of guessing at a feeling from a face. That makes it the least hand-wavy signal in the stack. It is also the most fragile.

**Compression kills it.** This is settled in the literature, not an open question:

- [McDuff et al. (2017)](https://www.researchgate.net/publication/318039588_The_Impact_of_Video_Compression_on_Remote_Cardiac_Pulse_Measurement_Using_Imaging_Photoplethysmography) found significant degradation from even mild H.264/H.265 compression, and put the floor for a usable signal at roughly **10 Mb/s**.
- [Spetlík et al. (2018)](https://ar5iv.labs.arxiv.org/html/1907.11921) found chroma subsampling and low resolution do the most damage, hitting the red and blue channels hardest. Every conferencing codec ships 4:2:0.
- Models trained on lossless video [fail at CRF 22 and above](https://library.imaging.org/ei/articles/36/10/IPAS-248) for both H.264 and H.265.

A Zoom cloud recording is typically around 2 Mb/s at 1080p, 4:2:0, well past CRF 22, and gallery view can shrink the face to a thumbnail. Assume no pulse is recoverable from one until proven otherwise.

What this rules in and out:

- **Meeting-bot capture: probably no rPPG.** Prosody and face only.
- **Local capture you control (Desktop SDK, in-person, high-bitrate): rPPG plausible.** H.265 at reasonable bitrate [retains the pulse component well](https://www.sciencedirect.com/science/article/pii/S0957417426006160).
- **HRV is a harder ask than HR.** Average rate over a window tolerates noise; beat-to-beat interval timing does not. Unproven here.

Motion is the other killer. A subject who shifts in their chair breaks it.

**The spike, before anything else is built:** take one existing recording of each type and try to pull a pulse. That result decides whether this is a four-channel product or a three-channel one.

## 6. Fusion and report

Nothing on the shelf. Build it:

1. Put every stream on one timestamp axis.
2. Set a baseline per speaker from the opening minutes.
3. Flag movement away from that baseline, not absolute values.
4. LLM pass over transcript plus flagged moments to write the timeline.
5. Render one HTML file with an audio scrubber that jumps to each flag.

## Cost, 60-minute interview

| | |
|---|---|
| Recall.ai capture | $0.50 |
| Transcription | $0.15 |
| Prosody vendor | ~$1–4 |
| Face (on-device) | £0 |
| LLM annotation pass | ~$0.30 |
| **Total** | **≈ £2–5** |
