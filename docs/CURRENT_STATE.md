# Current state — 2026-10-03

User requested moving addon development here, following FafnyirTools with automated GitHub and CurseForge uploads.
Baseline: Desktop/FafnyirMedia_v1.1.0.zip, fingerprinted in docs/baselines/v1.1.0.json. All 28 addon files retain exact bytes. Existing upstream Git history retained; source moved under src/FafnyirMedia.
GitHub already has v1.1.0; migration does not create another release or bump the version.
Release workflow active; CURSEFORGE_API_TOKEN repository secret presence verified on 2026-10-03. Token validity and upload permission confirmed by the successful v1.1.1 upload. No in-game validation performed during migration.

Known baseline issue: embeds.xml declares xmlGUIS:xsi rather than xmlns:xsi. Reference checks normalize this declaration in memory; the source remains untouched. User reported v1.1.1 works in-game without errors on 2026-10-03.

Migration validation: exact baseline check and local package verification passed; GitHub validation run 37139879846 passed for commit e50e733. No new release was published.

Development update: registered the five bundled arrow, combat, and role textures as LibSharedMedia backgrounds; the logo remains unregistered. There are now 15 registrations. Asset bytes remain unchanged, but the edited Lua source no longer matches the original archive baseline.

Release: v1.1.1 final published on 2026-10-03 from commit 05eb40e. GitHub release workflow 37141670865 passed, including CurseForge upload (file 9049781).

In-game verification: user confirmed v1.1.1 works without errors on 2026-10-03. Game client version and individual media checks were not specified.

Release preparation — 2026-10-14: user requested a final release for the 120105 TOC update. Version advanced to v1.1.2; Forever 16001 and all media retained. CurseForge metadata targets 12.1.5 and 1.60.1. Offline checks passed; no new in-game confirmation.

Release completed — 2026-10-14: v1.1.2 final published from caca687. Workflow 38547148574 passed, including GitHub release and CurseForge upload file 9171402. ZIP: FafnyirMedia_v1.1.2_caca687.zip. Local checks and package verification passed.

Development — 2026-11-01: added static Roboto Regular from https://github.com/googlefonts/roboto (src/hinted/Roboto-Regular.ttf) and upstream LICENSE under fonts/Roboto-LICENSE.txt. Registered as `- Roboto`; now 16 media registrations. Addon version remains v1.1.2. Offline validation passed; in-game font rendering remains unverified. No release requested.

Development — 2026-11-01: added Roboto SemiBold as `- Roboto SemiBold`. Static weight 600, width 100 instantiated with FontTools from Google Fonts ofl/roboto/Roboto[wdth,wght].ttf (https://github.com/google/fonts); upstream SIL OFL included as fonts/Roboto-SemiBold-OFL.txt. Original Regular and its Apache license retained. Now 17 registrations. Offline checks passed; rendering requires in-game testing.

Development — 2026-11-01: user replaced the SemiBold test font with Roboto Bold. Static weight 700 from the same Google Fonts variable source, registered as `- Roboto Bold` with Roboto-Bold.ttf and Roboto-Bold-OFL.txt. Removed SemiBold asset and registration; Regular retained. Offline checks passed; in-game rendering unverified.

Development — 2026-11-01: user removed both Roboto fonts. Removed Regular and Bold registrations, TTF assets, and their dedicated licenses; restored 15 media registrations. Roboto experiments above are historical only. Version remains v1.1.2; offline checks passed.

Release preparation — 2026-12-02: user authorized final v1.1.3 publication with the supplied eight Interface values. Both Roboto test fonts excluded; 15 media registrations retained. CurseForge targets aligned with the TOC. Offline checks passed; no new in-game confirmation.

Release completed — 2026-12-02: final v1.1.3 published from 48bceee. Workflow 46990362560 completed GitHub publication and CurseForge upload, file 9979314. Artifact: FafnyirMedia_v1.1.3_48bceee.zip. Offline validation and clean-checkout packaging passed.
