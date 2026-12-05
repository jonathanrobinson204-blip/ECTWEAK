# JR Speed Studio — development roadmap

Current interactive preview: **V1.0.22** · Research checkpoint **V1.0.23** · [Launch simulator](https://jonathanrobinson204-blip.github.io/ECTWEAK/) · [Update procedure](UPDATE.md)

Progress bars are engineering estimates updated through the V1.0.23 research review, not measured accuracy percentages. Update only when a milestone is demonstrated. Freeze new consumer features during this cycle.

| Workstream | Progress | Next acceptance milestone |
|---|---|---|
| Architecture and runtime | █████████████░░░░░░░ 65% | Central state, selective rendering, cold catalog latency and Android profiling |
| Validation infrastructure | ████████████░░░░░░░░ 60% | Obtain source-group held-out full curves and matched test conditions; stratified historical scoring and coverage audit implemented |
| Powerband fundamentals | █████░░░░░░░░░░░░░░░ 25% | Validate cylinder-filling response near peak; graph-start isolation and alternative decay tests completed |
| Component interactions | ███░░░░░░░░░░░░░░░░░ 15% | Cam time-area, head capacity, displacement, intake resonance and exhaust scavenging tests |
| Catalog completeness | █████░░░░░░░░░░░░░░░ 25% | Audit every selectable entry for model-ready specifications and verified fitment |
| Final release testing | ░░░░░░░░░░░░░░░░░░░░ 0% | Device, usability, performance and independent accuracy gates |

## Checkpoint history

- V1.0.20: 223 entries, RLD 6.1 comparative flow data, optional matched LQ4 engine-dyno reference, cached full curves.
- V1.0.21: reduced embedded recommendation data, lossless logo compression, lazy calculations and refresh-scope caching; 19.2% smaller than V1.0.20.
- V1.0.22: replaced 24 nested update wrappers with a coordinator, batched configuration transactions, unchanged-build reuse and less hidden rendering. Factory/part curves 235/235 identical, historical cases 72/72 unchanged, recommendations 47/47, rendered mutation sequences 11/11, numerical checks 1,796, randomized builds 800. No production model change. Preview artifact 849,742 bytes. Android performance and cold catalog entry remain open.
- GitHub preview: V1.0.20 rollback commit `1e56096ff6bfdfbc7c98ee235a912d377d650629`; integrated V1.0.22 commit `b87108bd367edf9367e5c0c5383362914065ac5d`.

- V1.0.23 research only: 81 diagnostic configurations; display-only cropping to 1,500 or 2,000 RPM left peaks and band averages unchanged. Historical absolute torque/power evidence has no points below 2,000 RPM. Reproducible stratified scoring, 72 exact historical scenarios, 1,796 numerical and 800 randomized checks. Alternative post-peak decay improves retention in diagnostic cases but does not move the peaks; not promoted. New circle-track 5.3 screening case lacks a matched baseline. No production equations or deployed HTML changed. Full research saved privately.

## Next engineering gates

1. Keep original numerical and saved-build regressions; classify examined/calibration evidence separately from unseen source-group holdouts.
2. Evaluate measured peak HP/TQ, peak RPM, signed and absolute errors by RPM, gain at matched RPM, low/mid/high averages, crossover and post-peak retention. Record tune, correction standard, headers, intake, valve timing and geometry. Unknowns stay unknown.
3. Use unusual combinations as diagnostics, not measured truth. The universal inherited decay, factory truck anchoring and displacement response remain unresolved. Don't force higher peaks or remove penalties without measured support.
4. Preserve low-speed truck/chop cam behavior, test head/cam/displacement interactions and intake/header resonance. Expand data above 7,100 RPM, and distinguish mechanical RPM limits from estimated power.
5. Maintain exact source patch ancestry and stable part IDs. Record evidence and changed metrics for every candidate. Only publish tested checkpoints. No independent 3–5% accuracy claim until demonstrated.

Research archives and saved user configurations remain in the owner's private development backup, not in this public repository.
