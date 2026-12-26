HAUNTED HEISTS WEBSITE — BUILD / PATCH NOTES
==============================================

FILES TO UPDATE
---------------
1. haunted-heists.html
   Replace the current Haunted Heists page with this file.

2. hh-builds.css
   Add this file beside style.css (or replace your earlier hh-builds.css draft).

CURRENT RELEASE HISTORY
-----------------------
v0.0.1 — Singleplayer MVP — Aug 14, 2026
v0.1.0 — EOS WAN Multiplayer — Aug 16, 2026
v0.2.0 — Improved Multiplayer + Villa WIP — Aug 21, 2026
v0.2.5 — UI Polish + Multiplayer Verification — Aug 23, 2026

VERSION RULES GOING FORWARD
---------------------------
Patch / hotfix:
    v0.2.0 -> v0.2.1

Meaningful feature or content milestone:
    v0.2.x -> v0.3.0

Full commercial release:
    v1.0.0

Alpha / Beta / Early Access labels are separate from the numeric version.
Do not force a specific development stage onto a number in advance.

PAGE LAYOUT
-----------
Bottom of Haunted Heists page:

1. Latest Build / Download
2. Current Patch Notes (always expanded)
3. Previous Patch History
   - Collapsed by default
   - Click to expand
   - History container becomes scrollable as it grows
4. Credits
5. Footer

CURRENT DOWNLOAD
----------------
v0.2.0 currently links to:
HauntedHeists_MultiplayerLobbyBuild_Windows.zip

The website uses the Google Drive file-view link so visitors can download the
archive without exposing or embedding the 1.5 GB file in the GitHub Pages repo.

ADDING THE NEXT PATCH
---------------------
Example: v0.2.1

1. Update the version/date/title in the Latest Build card.
2. Change its Google Drive link to the new ZIP.
3. Replace the expanded current patch notes.
4. Move the old v0.2.0 notes into a <details class="patch-history-item"> block.
5. Keep newest historical patch at the top.

INTERACTIVE ROADMAP
-------------------
Canonical public roadmap:

v0.2.5  UI & Interaction Polish (current)
        Host/Join redesign, visual consistency, map-selection sync, hover language,
        extraction/back-door interaction fixes

v0.3.0  Villa Update
        Fully integrate the Villa and begin map-level gameplay polish such as hiding spots

v0.3.5  Player State Polish
        Death spectator mode, optional death animation, panic threshold audio/visual feedback

v0.4.0  Item Revamp
        Procedural loot, item categories, inventory/equipment architecture

v0.4.5  Equipment Preparation UI
        Empty shared equipment pool; players add owned items; internal ownership backlog

v0.5.0  Heist Tools
        First tiered player items, consumables, traps and usable equipment

v0.5.5  Equipment Economy
        Purchasing, ownership, tier unlocks, use/loss/death reconciliation

v0.6.0  Secured Objectives
        Main objective gated behind puzzles, requirements or tools

v0.7.0  Ghost Types
        Distinct ghost behavior archetypes

v0.8.0  Outsiders
        Rival thieves, police and other external events

v0.9.0  Replayability & Maps
        Additional maps, procedural variety and broader job progression

v0.9.x  Tutorial Conversion
        Convert the original MVP house into a dedicated tutorial

v0.9.5  Character / Ghost Visual Overhaul
        New models, animation polish and art upgrades when resources permit

v1.0.0  Early Access
        Stabilization, balance, optimization and complete initial loop

The website roadmap starts at the current public milestone (v0.2.5).
Earlier versions remain in Patch History rather than occupying roadmap space.

Behavior:
- v0.2.5 is Current.
- Future milestones are Planned.
- Labels alternate above/below the line.
- Clicking a milestone updates the full public description panel.
- Timeline scrolls horizontally on smaller screens.
- v1.0.0 uses the finish-line styling and represents Early Access.

ROADMAP / VIDEO PRESENTATION
----------------------------
- Roadmap labels alternate strictly top / bottom across the full v0.0.1 -> v1.0.0 timeline.
- Gameplay showcase text identifies the footage as captured with v0.1.0.

v0.3.0 WEBSITE UPDATE — 2026-08-29
----------------------------------
Current roadmap milestone: v0.3.0 — Rich Neighbourhood
Current public patch: v0.3.0 — Rich Neighbourhood

Major public notes:
- New Rich Neighbourhood contract map
- Steam WAN sessions
- Redesigned Play/session/lobby flow
- Improved ghost cross-floor and balcony navigation
- Modular House Manager/editor tools
- Whole-house power + replicated randomized breaker selection
- Interaction/inventory/extraction/item-drop reliability improvements
- Official Paranormal Estates font
- Stability, performance, loading, and synchronization fixes

The v0.3.0 build download is intentionally set to UPLOAD PENDING until the new packaged ZIP has a public URL.


DUAL BUILD DOWNLOADS — v0.3.0+
-------------------------------
The current build card has two independent slots: Steam and Epic.

Both are currently set to Upload Pending.

To enable either slot:
- Replace href="#" with that build's public URL.
- Remove build-download-disabled and aria-disabled="true".
- Change build-platform-status from pending to available.
- Change "Upload Pending" to "Available".

The two builds do not need to go live at the same time.


v0.3.0 PUBLIC BUILD LINKS — 2026-08-29
--------------------------------------
Steam:
https://drive.google.com/file/d/1L4FiGm11T9js0My8L3goIarjRFN13p6o/view?usp=drive_link

Epic / EOS:
https://drive.google.com/file/d/16IieLuY91-qoZ9XurMQbcANrU6CF_KxG/view?usp=drive_link

Both v0.3.0 download slots are enabled and marked Available.

Hero title presentation:
PARANORMAL ESTATES:
HAUNTED ROBBERIES

Build monogram:
HR


OFFICIAL PE DISPLAY FONT
------------------------
The website now uses the official Paranormal Estates: Haunted Robberies display font.

Web font file:
pe-haunted-robberies.woff2

Used for:
- Main hero title
- Major section headings
- Roadmap detail titles
- Patch titles
- Current build title/version
- HR build emblem

Body text, patch-note bullets, metadata, navigation, and buttons remain on the
existing readable UI font.

Do not remove pe-haunted-robberies.woff2 from the website root.


v0.3.0 TYPOGRAPHY / STATUS POLISH
---------------------------------
- Paranormal Estates and Haunted Robberies use separate visual title levels.
- Paranormal Estates is the smaller franchise level; Haunted Robberies is the larger game-title level.
- Branded display headings are larger for stronger visual presence.
- Current Status copy now reflects v0.3.0.
- My Role copy has been tightened while retaining the solo-developer framing.


v0.3.5 WEBSITE UPDATE — 2026-09-07
----------------------------------
Current patch: v0.3.5 — Player State, Settings & Sessions

Steam build:
https://drive.google.com/file/d/1W1o5yAOjx6Agm6phla7gI62xCJM6L62h/view?usp=drive_link

Epic / EOS build:
https://drive.google.com/file/d/17OCJ3ujY7_1kXdhz-orflbWXtqk5b0oG/view?usp=drive_link

Website changes:
- v0.3.5 is Current; v0.3.0 moved to Patch History.
- Roadmap advanced to Player State Polish.
- Hero/current-status messaging updated for 0.3.5.
- Unreal Engine reference updated to 5.7.
- Steam and EOS build links replaced with the new 0.3.5 uploads.
- Official PE font extended to selected status/build/history headings.


v0.3.5 POST-RELEASE VISUAL FIX
------------------------------
- Applied the official PE display font to:
  * "Solo developer from concept to playable MVP."
  * "Player feedback is sharper. Multiplayer is easier to control."
- Added a full-width neutral roadmap baseline so the timeline remains visually
  continuous through all future milestones.


FINAL ROADMAP LINE FIX
----------------------
The roadmap now uses one authoritative continuous line instead of stacking a
backup line behind the older gradient.

Progress stops for v0.3.5:
- Mint completed segment: through v0.3.0 (25%)
- Gold current segment: v0.3.0 -> v0.3.5 (31.25%)
- Neutral planned segment: v0.3.5 -> v1.0.0


v0.4.0 α WEBSITE PREP — 2026-09-21
-----------------------------------
Current milestone:
v0.4.0 α — Loot & Item Overhaul

Public release framing:
"The way you rob a house has been rebuilt."

Website changes:
- v0.3.5 moved to completed/history.
- v0.4.0 α is the current roadmap milestone and expanded patch.
- Roadmap progress advances through the 0.4.0 milestone.
- Current Status now describes the loot/item overhaul.
- Inventory stat updated to 4 slots where applicable.
- Steam and Epic/EOS build slots are intentionally disabled/pending.
- Official PE display font treatment remains in place.
- Hero title CSS now correctly targets .hh-hero.

When builds are ready:
- Replace the Steam pending href with the new Steam Drive URL.
- Replace the Epic/EOS pending href with the new EOS Drive URL.
- Remove build-download-disabled and aria-disabled.
- Change each platform status from Pending to Available.


v0.4.0 Φ PUBLIC RELEASE PASS — 2026-09-21
-------------------------------------------
Release name:
v0.4.0 Φ — Public Release: Loot & Item Overhaul

Google Drive release assets:
Steam: https://drive.google.com/file/d/1DHVTIVuDAWf-cxpSpayXsh8C-0nemXJE/view?usp=drivesdk
Epic/EOS: https://drive.google.com/file/d/1f-_CfH_k6eAJfmLSDu8uVW1JgsD9pl4x/view?usp=drivesdk
Showcase: https://drive.google.com/file/d/1pPsgf35jbh11BxQXrLG1fBJDyb2r19Eb/view?usp=drivesdk

Website changes:
- Replaced α designation with Φ.
- Added the Public Release naming and Φ explanation callout.
- Activated the 0.4.0 Steam and EOS download buttons.
- Added gameplay showcase tabs for v0.4.0 Φ and v0.1.0.
- v0.4.0 Φ showcase is the default active video.
- Removed the old footage-date sentence and redundant early-build footage badge.


v0.5.5 Ω WEBSITE UPDATE — 2026-10-03
-------------------------------------
- Advanced current release to v0.5.5 Ω: Equipment, Heist Tools & Economy Update.
- Marked 0.4.5 and 0.5.0 complete; 0.5.5 is current Ω milestone.
- Added supplied commissioned PE:HR hero/social artwork.
- Added four-GIF Heist Loop showcase.
- Added Gamefound pre-launch support section and Kickstarter coming-soon placeholder.
- Replaced Steam/EOS split distribution UI with unified PE:HR Launcher flow.
- NOTE: launcher executable is ~156 MB and exceeds GitHub's normal 100 MB repository file limit.
  Host it as a GitHub Release asset, then replace the current Releases-page launcher href with the direct asset URL.
- Archived v0.4.0 Φ into Patch History.


v0.7.0 WEBSITE RELEASE — 2026-12-26
---------------------------------
First Day on the Job — dedicated tutorial update.
Standalone 0.7.0 distribution activated on 2026-12-26; director confirmed launcher update and successful launch before website publication.
- Updated hero, status, homepage, build card, roadmap and patch notes.
- Preserved the full v0.6.0 notes; recorded v0.6.5 maintenance build using
  the previous stable manifest (2026-11-19).
- v0.8.0 thief and ghost classes are planned, not announced as implemented.
- Keep the current launcher URL; the launcher reads the public release manifest.
- The Steam store URL is not enabled here while its public availability is
  unconfirmed. If public, review adding it as a second platform CTA:
  https://store.steampowered.com/app/5939730/Paranormal_Estates_Haunted_Robberies/

RELEASE GATE
1. Verify the approved standalone Shipping build and its Unreal ProjectVersion.
2. Upload PEHR_0.7.0.zip to the existing downloads.grandmishap.com R2 bucket.
3. Verify the public ZIP's size and SHA-256, then update the stable manifest in
   ParanormalEstates-Releases. Test both a fresh install and 0.6.5 upgrade.
4. Record the actual release date in the #release-date label (completed).
5. Publish this website branch only when the live manifest serves v0.7.0 and
   the launcher can install and launch it. Verify the deployed website, links,
   version labels, roadmap and patch history.
6. If the update fails, leave or restore the previous stable manifest, website
   version and package; keep PEHR_0.6.5.zip accessible for recovery.
