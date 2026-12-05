# JR Speed Studio
**Engine development, camshaft design and virtual dyno research.**

[Launch the web application](https://jonathanrobinson204-blip.github.io/ECTWEAK/) · [Published releases](https://github.com/jonathanrobinson204-blip/ECTWEAK/releases) · [Report an issue or share feedback](https://github.com/jonathanrobinson204-blip/ECTWEAK/issues)

**Current development preview: V1.0.22** · [Development roadmap](ROADMAP.md) · [Applying updates](UPDATE.md)

## About the project

JR Speed began as an interactive camshaft design and visualization tool. It has grown into a lightweight, browser-based engine development studio intended to help enthusiasts and engine builders explore how changes to geometry, valve timing, cylinder heads and induction affect an engine's behavior.

The objective is not simply to estimate peak horsepower. It is to understand how a combination changes torque, power delivery and the usable RPM range, with an emphasis on custom engine development and evidence from real dyno testing.

## Development capabilities

The following describes the current development program. Features in the published web application and release assets may differ from the latest development candidate.

| Workspace | Capabilities |
| --- | --- |
| Engine | Factory reference engines, custom bore and stroke, rod length, compression and rotating assemblies |
| Camshaft | Interactive lift curves, duration, lobe separation, installed centerline, 3D comparison and off-the-shelf cam library |
| Airflow and bolt-ons | Cylinder head flow data, intake manifold and header selection, interacting component parameters |
| Virtual dyno | Crank horsepower and torque curves, adjustable drivetrain loss and RPM-band averages |
| Projects | Saved engine combinations and component installation/removal |
| Sound Lab | Experimental engine audio synthesis with engine and exhaust parameters |

The application is designed for use in a browser, with a standalone HTML distribution that does not require a dedicated engine simulation server.

## Engine platforms

Development currently covers twelve GM LS and Gen III Hemi reference engines:

| GM LS | Gen III Hemi |
| --- | --- |
| LS1 · LS2 · LS3 · LS7 | Early 5.7 · Eagle 5.7 · 6.1 SRT |
| LM7 5.3 · LQ4 6.0 | 6.4 Apache · 6.4 BGE · 6.2 Hellcat |

Modified forced-induction output is not presently validated. The Hellcat is a reference platform; its modified boosted performance should not be treated as a reliable prediction.

## Development snapshot

**V1.0.22 development preview** — committed to the Pages source on `main`; not a formal tagged release.

| Catalog category | Entries |
| --- | ---: |
| Camshafts | 80 |
| Cylinder heads | 30 |
| Intake manifolds | 45 |
| Headers | 46 |
| Stroker kits | 22 |
| **Total** | **223** |

The catalog includes references from manufacturers such as BTR, SDPC, Katech, MMX, Eagle, Holley, FAST, Kooks and American Racing Headers. Counts describe application entries rather than necessarily unique part numbers. Listing a component does not establish verified fitment or a guaranteed power gain.

## Engineering and validation

The production model calculates torque first and derives horsepower from torque and RPM. Component selections influence underlying engine parameters rather than simply adding advertised horsepower gains.

Development evaluates measured torque at matched RPM points, powerband averages, peak power and torque, peak RPM and the shape of the curve. Calibration results are distinguished from independent validation wherever possible.

A selected nine-case V1.0.8 development scoring set (125 matched-RPM comparisons) improved from **5.56% to 2.09% mean absolute torque percentage error**. This set includes fitted cases, approximate graph readings and repeated target points; it is **not** a universal accuracy rating or a fully independent holdout test.

V1.0.10 recorded 207/207 catalog installation/restoration checks, 1,796 numerical checks and 800 randomized builds. Passing software tests does not establish dyno accuracy.

Known limitations include SDPC 5.7 and some LS2 cam predictions, incomplete factory cam phasing data, intake resonance and crossover behavior, and limited independent validation of newly added stroker and header entries. The separate experimental gas-exchange solver was removed from the distributed app and preserved in the development archive. Factory curve inheritance and upper-RPM cylinder filling remain major research priorities.

## Research references

Representative published test sources informing development:

- [SDPC 5.7 Hemi dyno testing — Car Junkie Mag](https://carjunkiemag.com/sdpc-5-7-hemi-dyno-tests-reveal-surprising-results/)
- [SDPC 5.7 intake/cam shootout](https://www.youtube.com/watch?v=RxSQDvgqeAY)
- [SDPC 6.4 Hemi shootout](https://www.youtube.com/watch?v=nI375-Kh-yg)
- [BTR 5.7 Hemi Stage 1 camshaft and test information](https://briantooleyracing.com/btr-5-7-hemi-vvt-stage-1-camshaft.html)
- [LS3 intake manifold dyno comparison — LSX Magazine](https://www.lsxmag.com/tech-stories/engine/dyno-testing-four-popular-ls3-bolt-on-intake-manifolds/)
- [Katech 5.7 Hemi cylinder head flow data](https://katechengines.com/files/5-7_hemi_sales_sheet.jpg)
- [Katech 6.4 Hemi cylinder head flow data](https://katechengines.com/files/6-4_hemi_sales_sheet.jpg)

These are reference sources, not endorsements or affiliations. Manufacturer claims, measured data and estimated simulation parameters are distinct.

## Development roadmap

[Track current milestones and engineering progress in ROADMAP.md](ROADMAP.md).

- Improve matched-baseline camshaft and cylinder-filling predictions, particularly Hemi combinations.
- Flag VVT platforms and document cam-specific phaser limiter/lockout requirements.
- Improve intake resonance, exhaust scavenging and duration-dependent powerband behavior.
- Validate complete engine combinations against previously unseen measured dyno curves.
- Develop an independent acoustic model without destabilizing production dyno calculations.
- Continue improving mobile usability, build comparisons and catalog coverage.

The development target is approximately 3–5% error on comparable measured engine combinations, with separate checks for curve shape and RPM-band averages. That target has not yet been demonstrated universally.

## Feedback

When reporting a prediction discrepancy, please include the application version, engine configuration, cam specifications and installed centerline, compression, heads, intake, headers, fuel, dyno type and the measured curve if available. Screenshots and steps to reproduce UI issues are especially helpful.

JR Speed is a development and research tool. Simulated results are estimates, not guaranteed engine output, component clearance checks, tuning instructions or safe operating limits. Verify fitment, mechanical clearances and operating limits independently before building or modifying an engine.
