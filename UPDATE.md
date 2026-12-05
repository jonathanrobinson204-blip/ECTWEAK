# Updating JR Speed Studio on GitHub Pages

The public preview is https://jonathanrobinson204-blip.github.io/ECTWEAK/ . The root `index.html` on `main` is a generated offline-capable consumer build, not the editable master source. Source archives and research stay in the owner's Engine lab Drive folder; do not upload private research, saved user builds, credentials, or source archives to this public repository without separate approval.

## Current checkpoint

- V1.0.20 baseline: commit `1e56096ff6bfdfbc7c98ee235a912d377d650629`.
- V1.0.22 preview: commit `b87108bd367edf9367e5c0c5383362914065ac5d`.
- V1.0.22 combines the V1.0.21 optimization and V1.0.22 architecture patches. Production power equations are unchanged.
- Expected V1.0.22 HTML: 849742 bytes; SHA-256 `fc08b8fe7955178e392d14381245861e0191d9e6964a86c65494a6d9332ad58e`; Git blob `8f5fdd9b485c6935857e50302610954f3a1b83ad`.

## Reconstruct this version

Download the exact three archives from the owner's Engine lab backup:
- JR_Speed_Studio_Source_v1.0.20_Candidate.zip
- JR_Speed_Source_Optimization_Patch_v1.0.21.zip
- JR_Speed_Source_Architecture_Patch_v1.0.22.zip

From a clean local directory, using Python 3 and unzip:

```sh
unzip JR_Speed_Studio_Source_v1.0.20_Candidate.zip -d source
unzip JR_Speed_Source_Optimization_Patch_v1.0.21.zip -d patch121
unzip JR_Speed_Source_Architecture_Patch_v1.0.22.zip -d patch122
python patch121/apply.py source
python source/build.py "$PWD/previous.html"
python patch122/apply.py source
python source/build.py "$PWD/index.html"
```

Each patch checks all before/after hashes before copying. Stop on mismatch; don't bypass the integrity checks. The source patches originally retained the 1.0.20 version label; if the template still has that title, replace only the title's version with 1.0.22 before building. Do not change model or saved-project schema to update a display version.

## Validate before publishing

Install Node.js and Python Playwright with local Chromium for the browser checks. Run the gate and browser comparisons with the paths above:

```sh
python source/research/production122/gate.py source
python source/tests/test_curve_equality116.py previous.html index.html
python source/tests/test_recommendations116.py index.html
python source/research/production122/transaction-regression.py previous.html index.html source/research/production119/lq4-user-build.json
python source/research/production122/validate_ui.py previous.html index.html
```

Compare full curves and saved states exactly for architecture-only updates. For physics changes, document measured held-out comparisons separately from calibration, and explain any numerical changes. Check visible part previews, custom engines, imports, recommendations, RPM limit, and mobile layout. Keep research and test outputs with the next source patch. The V1.0.22 regression gate passed 235 exact catalog/factory curves, 72 historical scenarios, 47 recommendations, 11 rendered mutations, 1796 numerical and 800 randomized checks. These are not claims of universal physical accuracy.

## Publish a tested update

```sh
git clone https://github.com/jonathanrobinson204-blip/ECTWEAK.git
cd ECTWEAK
git pull --ff-only
git switch -c preview-vNEXT
cp ../index.html index.html
git diff --stat
git add index.html
git commit -m "Publish validated JR Speed Studio preview vNEXT"
git push -u origin preview-vNEXT
```

Record verified milestones and unresolved checks in private development records before committing. Open a pull request into main, review the generated app and merge only when authorized. Alternatively the authorized owner can update the existing root index.html via GitHub's file upload page on main; do not append a second full HTML file to the repo. Confirm Settings > Pages points to the existing deployment source (main/root if branch-based); do not change Pages settings unnecessarily. Check the Pages deployment in Actions and then open the public URL, reload and confirm the version label. Export important local builds before testing updates; don't clear site data merely to refresh the cache.

## Roll back

Revert the faulty application commit on a clean branch and merge, or restore the known-good index.html from the V1.0.20 baseline while keeping documentation:

```sh
git switch main
git pull --ff-only
git restore --source=1e56096ff6bfdfbc7c98ee235a912d377d650629 -- index.html
git add index.html
git commit -m "Restore tested V1.0.20 preview"
git push origin main
```

Avoid force-pushes or history rewrites. Record rollback in private development records and verify deployment. Future incremental patches must start from the exact preceding source checkpoint; never patch generated HTML as the master source.
