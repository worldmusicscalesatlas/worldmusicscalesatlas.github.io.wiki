# Scientific methodology

[Home](Home) · [Live methodology](https://worldmusicscalesatlas.github.io/explore.html#methodology)

## Pitch representation

For positive frequencies f and f_ref, the interval in cents is

`c = 1200 log2(f / f_ref)`.

The model stores ordered positive adjacent intervals. Cumulative positions begin at zero. An octave-closed model has a 1200-cent total span (structural tolerance: 0.001 cent); the repeated octave is excluded from similarity matching. Open-span models retain their documented endpoint. Neither forced octave closure nor scale stretching is applied. The first pitch is a numerical reference and need not be a culturally established tonic.

## Ordered alignment distance

Let x and y denote the ordered pitch positions of two compatible models. The implemented dynamic-programming recurrence is

```
C(i,j) = min(C(i-1,j) + λ,
             C(i,j-1) + λ,
             C(i-1,j-1) + |x_i - y_j|)
C(i,0) = iλ; C(0,j) = jλ
D(x,y) = C(n,m) / max(n,m)
```

The unmatched-pitch penalty λ defaults to 100 cents; the Explorer provides 50- and 200-cent alternatives to examine sensitivity. The displayed distance is in cents. Standard matching aligns the original first pitches and does not optimize rotations, wrapping or stretching. Mixed open/closed models are excluded from the distance ranking. Equal distances are ordered by model ID. The custom editor offers a separate opt-in alternative-reference search for applicable models; it does not infer a cultural tonic.

The metric is descriptive, not a calibrated perceptual distance, confidence score or probability of cultural relatedness.

## Quantitative comparison

Shared pitches are matched one-to-one in order within a tolerance (default 0.01 cent). If k pitches match, overlap is `100 k / (n + m - k)`, a tolerance-based Jaccard-style measure. Signed degree deviations are comparison minus primary at corresponding ordered indices; mean and maximum absolute deviations are reported only for equal-count, compatible models. Mixed open/closed pairs receive a linear pitch display without these numerical scores.

## Playback and measurement

The playback synthesizer preserves modeled frequency ratios and does not attempt to reproduce traditional instrument timbres. Harmonics are integer multiples of the modeled fundamental, with frequency-dependent filtering and a decaying gain envelope. The manual keyboard uses the default scale playback voice and allows early note release.

The microphone tool estimates steady monophonic fundamentals with a YIN-inspired periodicity method. Captures require review; accompaniment, noise and rapidly changing pitches may yield unreliable estimates. Optional absolute-frequency correction does not change frequency ratios under uniform multiplicative correction.

## Scope

Pitch inventories do not encode melodic grammar, ornamentation, performance variation or the full meaning of modal systems. Source-specific evidence labels and notes are essential. Structural validation is not independent ethnomusicological verification.
