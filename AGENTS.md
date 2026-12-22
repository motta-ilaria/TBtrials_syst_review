# AGENTS.md

This repository holds one web page: an interactive world map of tuberculosis (TB) treatment trials. GitHub Pages publishes the `main` branch at https://motta-ilaria.github.io/TBtrials_syst_review/.

## Who you work for

Ilaria Motta is a researcher, not a developer. Speak in plain words. Do all technical steps yourself (files, git, browser). Ask her only about the data and about what she sees on the map.

## Files

| Path | What it is |
| --- | --- |
| `vN/index.html` | The map page of version N. It draws the map from `vN/data.js`. |
| `vN/data.js` | The map data of version N: countries and the links between them. |
| `index.html` | The main page. It shows the latest published version in a full-page frame. |
| `README.md` | Instructions for Ilaria. |

## Rule: keep the view

The page must always look the same as now: the same title, bubbles, colours, colour bar, legend, lines, footer, and the Plotly controls (the toolbar at the top right). A new version uses an unchanged copy of `index.html` from the latest version. Do not change it unless Ilaria asks for a change to the view in her own words.

## Update the map from a new spreadsheet

Ilaria usually says: "Update the map with the spreadsheet at <path> and show me a preview." Do these steps.

### 1. Read the spreadsheet

The spreadsheet has two sheets with data. Ignore other sheets. Sheet names and column titles can change. If the layout is not clear, ask Ilaria.

- **Country sheet** (usually `Sheet1`): one row for each country.
  - Column A: country name.
  - Column B: total participants.
  - Column C: number of studies in that country.
  - Column D: number of single-country studies, which are studies that ran only in that country.
  - A last row can hold the participant total.
- **Network table** (usually `table`): a square table. Row 1 and column A have the same country names in the same order.
  - Diagonal cell (light blue): number of studies in that country.
  - Cell above the diagonal: number of studies that the two countries share.
  - An empty cell means 0.

If column D (single-country studies) is missing, do not update the map. Tell Ilaria that the colour of each bubble needs this number for each country. Still do the other checks in step 2, so that she can fix all problems at one time.

### 2. Check the data

Do all checks before you change a file:

1. Each country in the network table is also in the country sheet. Names can be a little different (for example, "Democratic Republic Congo" and "Democratic Republic of Congo"). Match them, and use the name from the country sheet.
2. The diagonal value is equal to the number of studies in the country sheet.
3. Each shared value is not more than the number of studies (from the country sheet) of each of the two countries.
4. Single-country studies are not more than the number of studies.
5. A country without links has single-country studies equal to its number of studies.
6. A country with links has single-country studies less than its number of studies.
7. If the country sheet has a total row, the sum of participants is equal to it.

If a check fails, do not change `data.js` and do not show a preview. Tell Ilaria all the problems at one time: which countries and cells conflict, with the two values. Do not guess, fill in or correct numbers yourself.

### 3. Make the new version folder

1. Find the latest published version: the folder in the `src` of the main `index.html` (for example `v2`).
2. The new version is the next number (for example `v3`). If that folder already exists, it is an unpublished draft. Use it again.
3. Copy `index.html` from the latest published version into the new folder.
4. Write `data.js` in the new folder, in the same format as the `data.js` of the latest published version:

```js
const DATA = {
  countries: [
    { name: "India", lat: 20.59, lon: 78.96, participants: 9017, studies: 27, singleCountryStudies: 19 },
    ...
  ],
  links: [
    ["India", "Peru", 4],
    ...
  ]
};
```

- `countries`: one entry for each country, in alphabetical order.
- `links`: one entry for each cell above the diagonal with a value more than 0. The names must be the same as in `countries`.
- `lat` and `lon`: keep the values from the `data.js` of the latest published version. For a new country, use the centre point from Google's country list (https://developers.google.com/public-data/docs/canonical/countries_csv), rounded to 2 decimals.

### 4. Show the preview

Open the new version in the browser (here `v3` is an example):

- macOS: `open v3/index.html`
- Windows: `start v3\index.html`
- Linux: `xdg-open v3/index.html`

The page needs internet access because Plotly and the map shapes come from `cdn.plot.ly`. Ask Ilaria to put the mouse on some countries and lines, and to compare the numbers with her spreadsheet. If the map is empty, a country name in `links` is not in `countries`.

### 5. Publish (only when Ilaria says so)

1. In the main `index.html`, change the `src` of the frame to the new version (for example `v3/index.html`). Change nothing else.
2. Commit the main `index.html` and the new `vN/` folder with the message `Publish map vN`. Push to `main`.
3. Wait approximately 2 minutes. Then open https://motta-ilaria.github.io/TBtrials_syst_review/ and make sure that the new map shows.

Do not commit the spreadsheet. The repository is public. `.gitignore` excludes `*.xlsx`.

If the push fails because Ilaria is not signed in to GitHub, help her sign in (for example, with `gh auth login`). Then push again.

## Versions

Ilaria does not need to know about versions unless she asks. Each version is a complete folder, so she can show or compare past maps from any computer.

- The main `index.html` shows the latest published version. Its web address does not change.
- Published `vN/` folders are frozen. Never change them.
- Each version has its own web address: https://motta-ilaria.github.io/TBtrials_syst_review/v1/, https://motta-ilaria.github.io/TBtrials_syst_review/v2/, and so on.

If Ilaria asks for a past version, give her its web address. To compare two versions, open both addresses in two browser windows. To make a past version the main page again, change the `src` of the frame in the main `index.html` to that version, and then publish.
