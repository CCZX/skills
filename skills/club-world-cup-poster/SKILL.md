---
name: club-world-cup-poster
description: Create a verified classic World Cup viewing guide poster for a football club from only a club name, using the bundled classic HTML/SVG poster template. Use when the user asks to generate, update, or reproduce a club World Cup poster, match guide, fan guide, or downloadable HTML/SVG squad schedule poster for any football club while preserving the established classic guide style.
---

# Club World Cup Poster

Use this skill to turn a club name into a verified classic World Cup viewing poster.

The expected user input can be as short as:

```text
为曼联生成世界杯观战海报
```

## Required Output

Create one HTML file in the project, normally:

```text
posters/<club-slug>-world-cup-guide.html
```

The HTML must contain:

- One classic editorial guide poster using [assets/poster-template.html](assets/poster-template.html).
- Buttons to export PNG and SVG.
- Verified player, national team, qualification, squad-status, and fixture data.
- Match titles with each country/region flag before the country name.

Do not redesign the theme from scratch. Preserve the bundled classic guide layout language, section order, export controls, and SVG drawing model. Adapt only the data, club name, club palette, headline copy, relevant fixtures, and final file names.

## SOP

Follow the full SOP in [references/world-cup-poster-sop.md](references/world-cup-poster-sop.md).

## Workflow Summary

1. Parse the club name and choose a slug, colors, and fan-facing title.
2. Browse current official sources to verify the club squad and recent transfers.
3. For every relevant player, verify:
   - current club status,
   - football nationality/national team,
   - whether that national team qualified for the World Cup finals,
   - whether a final World Cup squad has been officially announced,
   - if not announced, predicted inclusion status.
4. Browse official FIFA or federation sources for World Cup dates, groups, fixtures, and kickoff times.
5. Convert all fixture times to the user-facing timezone. For Chinese posters, use Beijing time.
6. Build the poster HTML as editable inline SVG plus export-to-PNG/SVG buttons.
7. Start from `assets/poster-template.html` and update the shared data/model functions while preserving the classic guide renderer.
8. Validate layout:
   - no overlapping text,
   - no section collisions,
   - export canvas size matches each SVG viewBox,
   - deleted/old files do not leave broken browser URLs.
9. Report the final HTML path and the key data assumptions.

## Data Rules

- Always browse. Club squads, transfers, national squads, and World Cup schedules are time-sensitive.
- Prefer official club, FIFA, confederation, and national federation sources.
- Use reputable sports data/news sources only as fallback or cross-checks.
- If official final national-team squad is not published, mark player status as prediction, not fact.
- Remove or clearly label players who left the club.
- Label loan players separately.
- Exclude players whose national teams did not qualify from the main viewing storyline.
- Keep a visible note explaining the data cutoff date and prediction policy.

## Implementation Notes

- Use inline SVG in HTML for crisp poster text and deterministic layout.
- Avoid relying on generated raster images for text-heavy information posters.
- Use one shared dataset for the classic guide.
- Include fixtures, squad notes, and focus items.
- Copy `assets/poster-template.html` as the starting point for every new club poster.
- Preserve function names and behavior for `drawPoster`, export buttons, and `flagFixtureTitle` unless a local bug requires a targeted fix.
- Use `rg` to inspect existing poster files and local patterns before editing.
- Run a JavaScript syntax check on the embedded script after edits.

Example syntax check:

```bash
node -e "const fs=require('fs'); const html=fs.readFileSync('posters/<file>.html','utf8'); const m=html.match(/<script>([\\s\\S]*)<\\/script>/); new Function(m[1]); console.log('script syntax ok')"
```
