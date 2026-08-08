# Constraints

Two of them. Both decide the shape of the product, not the polish.

## 1. The science problem

Voice stress analysis as lie detection has failed validation repeatedly. The commercial products in the Layered Voice Analysis lineage are the closest thing this field has to snake oil, and they have been marketed to police forces and insurers on claims that independent testing did not support.

The underlying acoustic features are real. F0 variance, jitter, shimmer and harmonics-to-noise ratio genuinely move under cognitive and physiological load. What does not hold is the inferential leap from "this speaker is under load" to "this speaker is being deceptive." People are stressed by being recorded, by being asked about money, by being late, by disliking the interviewer. Deception is one cause among many and not a distinctive one.

So the product does not output a verdict. It outputs **baseline-relative deviation**:

> At 14:22 and 31:07 this speaker deviated sharply from their own first-ten-minutes baseline. Re-listen.

This is defensible, it is honest about what the signal is, and for anyone doing diligence it is more useful than a verdict — it routes attention rather than replacing judgement. A tool that says "lying" gets believed and then gets someone sued. A tool that says "look here" gets used.

Practical consequences for the build:

- Baseline per speaker per session. Never a population norm.
- Surface the raw features alongside any inferred label, so a user can see what moved.
- No confidence score on deception. There is nothing to be confident about.
- Expect and state the failure modes: accents, non-native speakers, poor microphones, subjects who move, and the well-documented demographic skew in facial expression models.

## 2. The legal problem

Emotion inference from face or voice produces **special-category biometric data under GDPR Article 9**. Explicit consent clears Article 9(2)(a), so an opt-in design is the right instinct. Two gaps sit behind it.

**Consent must be freely given.** Article 7 and the associated guidance treat consent as invalid where there is a meaningful power imbalance between the parties. A subject who suspects that declining will cost them the deal, the job, or the relationship has not freely consented. The test is not whether they clicked yes.

**The EU AI Act prohibits emotion recognition outright in workplace and education contexts** (Article 5). Research interviews with an external expert or a client are not that. Point the same tool at a job candidate, or at an employee of a company being acquired, and it is — and the prohibition is not waivable by consent.

Design implications:

- Consent is per-session and revocable, with deletion that actually deletes.
- On-device face processing wherever possible. MorphCast exists for this reason and it removes a whole category of question.
- Record the consent artefact alongside the recording.
- A hard scope boundary: never candidates, never employees of a target. Write it into the product, not the terms.

## Why both of these are features

The compliant version and the scientifically honest version are the same product. Baseline-relative, on-device, consent-gated, no verdict. The version that ignores both constraints is a lie detector, and lie detectors do not survive contact with anyone who checks.
