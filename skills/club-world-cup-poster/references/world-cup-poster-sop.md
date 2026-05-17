# World Cup Club Poster SOP

## 1. Intake

Input may be only a club name. Infer the target World Cup from the user context or current date. If ambiguous, use the upcoming men’s FIFA World Cup unless the user says otherwise.

Create:

- `clubName`: display name in Chinese and/or original language.
- `clubSlug`: lowercase ASCII slug for filenames.
- `theme`: club colors and editorial tone.
- `timezone`: default to the user’s locale. For Chinese-language posters, use Beijing time.

## 2. Source Hierarchy

Use sources in this order:

1. Official club squad/player pages.
2. Official FIFA tournament pages and PDFs.
3. Official national federation squad announcements.
4. Confederation pages.
5. Reputable sports databases or news wires for gaps.

Do not rely on memory for current players, squads, fixtures, or kickoff times.

## 3. Club Squad Verification

Build a table of club-relevant players:

- current first-team players,
- loaned-out players,
- newly signed players,
- recently departed players that might appear in stale data.

For each player record:

- English name,
- Chinese display name,
- position or role,
- club status: current / loaned / departed,
- source URL,
- confidence.

Rules:

- Current first-team players may enter the main candidate pool.
- Loan players can be included only with an explicit loan label.
- Departed players must not be counted as club players; include only in notes if needed.

## 4. National Team and Qualification Verification

For each player:

1. Verify football nationality/national team.
2. Verify whether that national team qualified for the World Cup finals.
3. If not qualified, mark as `国家未晋级` and remove from match storyline.
4. If qualified, continue to squad-status verification.

Use FIFA’s qualified-team list as the primary source.

## 5. Squad Status Verification

Priority:

1. Official final 26-player national team squad.
2. Official preliminary squad.
3. Recent national team call-ups.
4. Player form, club minutes, injury status, and role competition.

Use one of these labels:

- `官宣26人`
- `入初选/预测高`
- `预测高`
- `候选/待官宣`
- `低概率/风险`
- `国家未晋级`
- `已离队`
- `外租`

Never state a player is officially selected unless an official final squad source confirms it.

## 6. Fixture Verification

Use FIFA official schedule pages/PDFs where possible.

For each fixture:

- group,
- teams,
- kickoff local/official time,
- converted user-facing time,
- date after timezone conversion,
- relevant club players,
- highlight flag: must-watch / internal matchup / qualification decider.

For China-facing posters, convert ET/local tournament times to Beijing time carefully. If a match crosses midnight, use the Beijing date.

## 7. Template Requirement

Always start from:

```text
skills/club-world-cup-poster/assets/poster-template.html
```

Copy it to the target output path and then edit the copy.

Preserve:

- the single classic-guide poster structure,
- PNG/SVG export buttons,
- inline SVG rendering approach,
- the classic editorial long-guide layout,
- country-flag fixture formatting,
- shared data model feeding the classic guide.

Allowed changes:

- club name, nickname, slogan, and translated display names,
- club colors and theme palettes,
- player/team/fixture data,
- squad-status labels,
- source/cutoff notes,
- output filename.

Do not add extra theme variants unless the user explicitly asks for them.

## 8. Poster Content Model

Build a single shared data model used by the poster:

- header metadata,
- squad/team list,
- legend/status labels,
- matchdays and fixtures,
- focus items,
- data cutoff and source policy note,
- flag map for all countries/regions in fixtures.

Keep the poster driven by this shared model.

## 9. Required Variant

### Classic Editorial Guide

Closest to the reference image:

- warm paper background,
- long vertical information design,
- large club-themed headline,
- participant list,
- three matchday sections,
- focus section,
- footer date range.

## 10. Layout QA

Check before final response:

- No overlapping text.
- No title or badge overlays covering fixture rows.
- No giant unused blank lower half.
- Each SVG `viewBox` height matches the actual content.
- PNG export uses the SVG’s own width/height, not hard-coded classic size.
- Long names are shortened, wrapped, or sized down.
- Match country names include flags.
- Old intermediate files are deleted or clearly not referenced.

If browser tooling is available, inspect in the browser. If not, run script syntax checks and grep for known failure strings.

## 11. Final Response

Return:

- clickable path to the HTML file,
- list of generated variants,
- brief data caveats,
- verification performed.
