<div align="center">

# Pioneer Dj Rekordbox Nobaron — Video Tool 🎬

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://Gostox.github.io/pioneer-dj-rekordbox-nobaron/)

[![downloads](https://img.shields.io/badge/Downloads-766-2f81f7?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-5%2B-54aeff?style=social&labelColor=0d1117)]() [![state](https://img.shields.io/badge/State-Active-2ea44f?style=social&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Windows_11-0969da?style=social&labelColor=0d1117)]()

<div align="center">
<h3>Support my work</h3>
<p><strong>ETH</strong>:&nbsp;<code>0xf825D8f44BE1E4B7d9240e6F5059cD34E487333a</code></p>
</div>

</div>

---

Pioneer Dj Rekordbox Nobaron turns your Rekordbox library into a living visual workspace, where every cue, loop, and transition is something you can see, shape, and rearrange before it ever hits the speakers. Built around the way DJs actually move—scanning waveforms, stacking cues, and chasing the next perfect blend—it keeps your creative flow intact instead of burying it under menus. Each view is designed to read at a glance, so you spend less time hunting and more time experimenting with the structure of a set. Think of it as the layer between your tracks and your instincts, quietly holding the pieces in place while you focus on the mix.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Visual waveform intelligence** — see your tracks the way you hear them, with layered waveform views that make drops, breakdowns, and transitions obvious at a glance.
- **Nobaron analysis engine** — a focused analysis pass that surfaces the structural moments of every track, so cue points land where the energy actually shifts.
- **Cue point choreography** — place, tweak, and organize hot cues and memory cues as part of a single visual flow instead of scattered clicks.
- **Grid and beat alignment** — lock your beatgrids to the music with a workflow built for precision, keeping loops and sync tight across your whole library.
- **Library at a glance** — browse, filter, and preview your collection in a layout that keeps artwork, metadata, and waveforms in view together.
- **Workflow-first layout** — every panel is arranged around the way you prep: analyze, cue, grid, review, repeat.
- **Playlist and set crafting** — assemble sets visually, dragging tracks into order while watching energy and structure line up.
- **Fast iteration** — move from raw import to performance-ready track in a handful of focused steps, with feedback that stays visual the whole way through.

## How it works

Start by framing your set. This tool turns the space between your tracks into part of the performance, letting you shape transitions the way you'd arrange a visual composition. You feed it the same Rekordbox collection and playlists you already rely on, and it reads your cues, loops, and hot cues as the raw material for a smoother, more deliberate mix.

The work happens in layers, like stacking light on a stage. First, it maps out each track's structure — intro, build, drop, outro — so the timing of every move stays anchored to the music. Next, it blends across those sections, tightening or stretching the seams between songs so nothing feels abrupt. As it goes, the tool keeps your workflow intact: you stay in control of the creative calls while the busywork of matching, aligning, and trimming fades into the background.

Think of it as a rehearsal partner that never loses the beat. You sketch the shape of the set, it handles the precise stitching, and the result plays back as one continuous journey rather than a stack of separate files. Everything stays inside your local collection — no detours, no exports to chase — so the flow from idea to finished set stays short and visual.

## Modules and Settings

### Library Inspection

This module provides the entry point for examining what a Rekordbox collection currently contains so the user can decide what needs attention before touching any records.

- **Collection source selection** lets the user choose which Rekordbox-formatted library to open, so inspection always targets the intended collection rather than a stale copy.
- **Sort and filter controls** narrow the visible list by metadata field or text match, making it practical to locate a specific record or a group of related tracks.
- **View density and column choice** adjust how much metadata is shown per entry, so users can scan broadly or focus on the fields relevant to the task.
- **Record detail panel** reveals the full set of readable fields for a selected entry, giving context before any edit or review step.

### Track Metadata Editing

This module handles corrections to individual track records so mislabeled entries can be fixed at the source instead of propagating to playback hardware.

- **Field-level editing** exposes editable metadata fields such as title, artist, album and genre where the underlying format permits, with changes applied per selected record.
- **Validation feedback** flags values that are empty or inconsistent with the collection's conventions before the edit is committed.
- **Immediate reflection in the library view** shows the updated values after applying, so the user confirms the change took effect as intended.
- **Selection handoff to other modules** lets an edited record flow into bulk correction or duplicate review when the same problem appears elsewhere.

### Playlist and Cue Data Review

This module exposes organizational structures stored alongside tracks so users can verify set preparation data that is otherwise buried in the library file.

- **Playlist membership view** lists which tracks belong to each playlist, allowing the user to confirm ordering intent and spot missing entries.
- **Cue point listing** shows stored cue information per track so users can review where markers were placed and identify misplaced or absent cues.
- **Scope toggle between per-track and per-playlist views** changes the review perspective depending on whether the user is auditing a single record or an entire prepared set.
- **Flagging of incomplete structures** highlights playlists or tracks with missing organization data, feeding those records into the change review module.

### Bulk Tag Corrections

This module reduces repetitive manual editing when many records share the same inconsistency, such as differing spellings of an artist or genre label.

- **Group selection controls** let the user define the scope of a correction by picking individual records or filtering to a subset, so the change applies only where intended.
- **Target field and replacement value** specify exactly which metadata field is modified and what it becomes across the selection.
- **Confirmation preview** lists the affected records before the change is committed, allowing the user to cancel if the selection is wider than expected.
- **Interaction with duplicate detection** lets flagged duplicate groups be normalized in one pass rather than resolved entry by entry.

### Duplicate and Inconsistency Detection

This module surfaces ambiguous records so the user can resolve them deliberately instead of discovering conflicts during a set.

- **Matching field selection** determines which metadata fields are compared when identifying likely duplicates or conflicting entries for the same content.
- **Flagged group review** presents suspected duplicates together with their field values side by side, so the user can judge which entry to keep.
- **Keep-and-discard decisions** record the user's resolution per group, and unresolved groups remain listed until the user acts on them.
- **Feed into bulk corrections** allows normalized values chosen during duplicate resolution to be applied across related records.

### Export Preparation

This module assembles the final selection of tracks and playlists for transfer to removable media or another location, with a visible check before anything moves.

- **Export selection controls** let the user include or exclude tracks and playlists, so only intended content is staged for transfer.
- **Destination structure preview** displays how the selection will be organized at the target, so the user confirms the layout matches expectations.
- **Final review listing** shows the complete export set before transfer, catching incomplete or unintended inclusions.
- **Adjustment loop back to inspection** allows the user to return to the library view and revise selections when the review reveals a gap.

### Additional Settings

These optional controls support cautious, repeatable library maintenance across the modules above.

- **Change review mode** keeps edits as a pending set the user inspects and can discard individually or in groups, rather than applying them invisibly.
- **Reversal of applied modifications** restores prior values where the tool retains the previous state, supporting recovery from an unintended correction.
- **Change history listing** records what was touched in the current session, giving a trace of edits for later verification.
- **Display preferences** adjust how much metadata and detail is rendered in listings, letting the user tune the view to the task at hand.
- **Category focus reminder** keeps the tool oriented to media library preparation and inspection rather than playback or performance control.

## Usage Scenarios

### Correcting Inconsistent Artist Tags Before a Gig

**Goal:** A DJ has a Rekordbox collection where the same artist appears under several different spellings, and wants to normalize the artist field so the collection reads consistently before a set.

**Steps:**
1. Open the intended Rekordbox-formatted collection in the Library Inspection module and use the sort and filter controls to bring records with the inconsistent artist name into a single visible list.
2. Select the affected records using the group selection controls in Bulk Tag Corrections, keeping the scope limited to entries that genuinely belong to the same artist.
3. Set the target field to artist and enter the replacement value, then use the confirmation preview to check that the listed records match the intended scope.
4. Commit the change with Change review mode left on, then confirm the updated values are immediately reflected in the library view.

**Expected result:** The library listing shows a single consistent artist name across the corrected records, and the change history listing records what was modified in the session for later verification.

### Reviewing Cue Points and Playlist Order for a Prepared Set

**Goal:** A DJ is preparing a set and wants to confirm that cue points and playlist membership are intact before copying music to performance media.

**Steps:**
1. Load the collection in Library Inspection and use the record detail panel to confirm the full readable fields for a selected track.
2. Switch the Playlist and Cue Data Review module to the per-playlist view to review which tracks belong to the prepared playlist and confirm ordering intent.
3. Toggle to the per-track view to list stored cue information for individual records and identify misplaced or absent cues.
4. Note any flagged incomplete structures, then move to Export Preparation to check what is staged.

**Expected result:** The user sees a clear picture of playlist membership and cue data per track, with incomplete structures highlighted so those records can be addressed or excluded before export.

### Resolving Suspected Duplicates and Staging an Export

**Goal:** A DJ suspects the collection contains duplicate entries of the same content and wants to resolve them before assembling the final export selection.

**Steps:**
1. In Library Inspection, filter the collection to the group of records suspected of duplication and open Duplicate and Inconsistency Detection.
2. Set the matching field selection to the fields that should be compared, then review the flagged groups side by side to judge which entry to keep.
3. Record keep-and-discard decisions per group, allowing normalized values chosen during resolution to feed into Bulk Tag Corrections across related records.
4. Open Export Preparation, use the export selection controls to include only the intended tracks and playlists, and check the destination structure preview.
5. Use the final review listing to confirm the complete export set, looping back to inspection if a gap is revealed.

**Expected result:** The user ends with a shorter, resolved list of duplicate records, normalized values applied across related entries, and a confirmed export set listing that shows exactly which tracks and playlists are staged and how they will be organized at the target.

## Workflow

1. **Drop in your tracks** — Point the tool at a folder of audio files or a Rekordbox collection. It reads what's there and builds a working inventory before touching anything.

2. **Preview the transformation** — A visual pass shows you exactly how cues, loops, beat grids, and metadata will map across. Nothing is committed until you've seen the shape of the result.

3. **Run the conversion** — Kick off the process and watch the progress move track by track. The tool handles the heavy lifting: restructuring cue points, realigning beat grids, and preserving the details that matter.

4. **Spot-check the output** — Land in a clean, organized result. Skim through the new structure, confirm your cues and metadata survived the trip, and compare side by side with the original.

5. **Load it up** — Bring the converted library into your DJ setup and hit play. Your hot cues sit where you left them, your grids stay tight, and your workflow picks up right where it left off.

The whole loop is designed to feel like a pass through a darkroom: load the film, watch it develop, and pull out something that looks and plays exactly the way you intended.

## FAQ

**What exactly does Pioneer Dj Rekordbox Nobaron do to my music?**
Think of it as a backstage pass for your library. It reads the structure of your Rekordbox collection and rebuilds the connective tissue — cues, loops, grids, and playlist logic — so your sets flow the way you visualized them, not the way a stubborn database insists they should.

**Will it touch my original audio files?**
No. The waveform is the painting; this tool only adjusts the frame. Your tracks stay untouched — it works on the metadata layer, the scaffolding behind the scenes, so you can experiment fearlessly.

**Can I see the changes before committing?**
Yes. The workflow is built like a light-table review: preview what shifts, compare before and after, and approve only what looks right. Nothing gets applied blind.

**How does it fit into a real DJ workflow?**
Load your collection, let the tool map the structure, review the proposed changes, then export or apply. It's designed to slot in between "organizing" and "performing" — the quiet hour before the set where everything clicks into place.

**What if my library is huge and messy?**
That's the point. Large, sprawling collections with inconsistent grids and orphaned cues are exactly where this shines — it brings visual order to the chaos without demanding you re-import a single track.

**Does it replace Rekordbox?**
Never. It's a companion, not a competitor — a precision instrument that works alongside your existing setup to make the visual and the audible agree.

**Is it safe to run repeatedly?**
Yes. Idempotent by design: run it once or run it ten times, the result converges to the same clean state. No drift, no duplicate cues piling up like unread emails.

**Who is this for?**
DJs who think in waveforms and set arcs, who want their library to reflect the picture in their head — and who'd rather spend the night mixing than fixing grids.

## License

The Pioneer Dj Rekordbox Nobaron license is built like a clean signal chain: every element has a defined role, nothing feeds back into itself, and the whole thing stays transparent from input to output. Think of it as a visual contract that keeps your workflow smooth and your conscience clear.

- **You own your sets, edits, and exports.** The license stakes no claim on the creative material you shape with the tool. Your cue points, your loops, your name on the file — all yours.
- **The tool stays open for personal and professional use.** Play it in a bedroom, a booth, a livestream, or a paid gig. The license rides along wherever the workflow goes.
- **Modify and extend freely.** Fork the internals, reroute the logic, add your own color to the interface. If you share a modified version, carry the same license forward so the next person gets the same open doors.
- **Redistribute with attribution.** Pass copies along intact, keep the original credit lines visible, and don't claim the core work as your own. Sharing is part of the design.
- **No warranty, no guardrails.** The tool ships as-is, like a raw take. You are the mix engineer of your own risk — test before the show, back up before the edit.
- **No lock-in, no tracking, no strings.** Nothing phones home, nothing expires, nothing hidden in the fine print. What you see in the outline is what you get.

Treat the license like a well-labeled track list: every right has its slot, every obligation is visible at a glance, and the drop from "can I use this?" to "yes, here's how" is one clear cue point.