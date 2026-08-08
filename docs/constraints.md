# Constraints

Two of them. Both decide the shape of the product, not the polish.

## 1. The science problem

Voice stress analysis as lie detection has failed validation over and over. The commercial products in the Layered Voice Analysis line are the closest thing this field has to snake oil, and their vendors sold them to police forces and insurers on claims independent testing did not support.

The underlying acoustic features are real. F0 variance, jitter, shimmer and harmonics-to-noise ratio do move under mental and physical load. The leap that fails is the one from "this speaker is under load" to "this speaker is lying." People are stressed by being recorded, by being asked about money, by being late, by disliking the interviewer. Deception is one cause among many, and not a distinctive one.

So the product does not output a verdict. It outputs **baseline-relative deviation**:

> At 14:22 and 31:07 this speaker deviated sharply from their own first-ten-minutes baseline. Re-listen.

That claim is defensible, it's honest about what the signal is, and for anyone doing diligence it beats a verdict. It points attention rather than replacing judgement. A tool that says "lying" gets believed, and then gets someone sued. A tool that says "look here" gets used.

What this means for the build:

- Baseline per speaker per session. Never a population norm.
- Show the raw features next to any label, so a user can see what moved.
- No confidence score on deception. There's nothing to be confident about.
- Expect the failure modes and say them out loud: accents, non-native speakers, poor microphones, subjects who move, and the demographic skew in facial expression models.

## 2. The legal problem

Reading emotion from a face or a voice produces **special-category biometric data under GDPR Article 9**. Explicit consent clears Article 9(2)(a), so an opt-in design is the right instinct. Two gaps sit behind it.

**Consent must be freely given.** Article 7 and its guidance treat consent as invalid where one party holds real power over the other. A subject who suspects that saying no will cost them the deal, the job, or the relationship has not freely consented. The test is not whether they clicked yes.

**The EU AI Act bans emotion recognition outright at work and in education** (Article 5). Research interviews with an outside expert or a client are neither. Point the same tool at a job candidate, or at an employee of a company being bought, and it is one of them. Consent does not lift that ban.

What this means for the build:

- Consent per session, revocable, with deletion that actually deletes.
- Face processing on-device wherever possible. MorphCast exists for this reason, and it removes a whole category of question.
- Keep a record of what they agreed to, stored with the recording.
- A hard line on scope: never candidates, never employees of a target. Write it into the product, not the terms.

## Why both of these are features

The compliant version and the scientifically honest version are the same product. Baseline-relative, on-device, consent-gated, no verdict. The version that ignores both constraints is a lie detector, and lie detectors do not survive contact with anyone who checks.
