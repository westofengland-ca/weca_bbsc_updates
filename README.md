# Project updates embed

A small, self-hosted widget that shows project updates from a Google Sheet. It is embedded on the Mayoral Combined Authority website with an iframe.

It has two views:

- latest (default): the newest updates as cards. Up to 4 across on desktop, a swipe carousel with previous and next buttons on mobile.
- all: every update, with project and location filters and pagination. Use this on an "all updates" page.

Updates are not indexed by search engines or site search. The project team has accepted this.

## 1. Set up the Google Sheet

1. Create a Google Sheet and import `sheet-template.csv` (File > Import > Upload).
2. Keep the column headings exactly as they are. The order doesn't matter.
3. Format the `date` and `end_date` columns as dates in `yyyy-mm-dd` format (Format > Number > Custom date and time). The widget also accepts `dd/mm/yyyy`.
4. Publish it: File > Share > Publish to web > choose the sheet tab > Comma-separated values (.csv) > Publish. Copy the link.
5. Paste the link into `SHEET_CSV_URL` near the top of the script in `index.html`.

Only people with edit access to the sheet can change what appears on the website, so keep that list short.

Changes take up to about 5 minutes to appear, because Google caches the published CSV.

### Columns

| Column | Required | What it does |
|---|---|---|
| title | Yes | Card heading |
| date | Yes | Publish date. Updates dated in the future stay hidden until that date. |
| summary | Yes | Card text. Keep it under about 250 characters. If there's no link, the full summary is shown. If there is a link, it's cut to 5 lines. |
| link | No | Full URL to more detail. The card title becomes the link (the only link on the card). Links on the main site open in the same window. Other links open in a new tab, with the site's new-tab icon. |
| link_text | No | Not used. Each card's only link is its title, so there is no separate "Read the news story" link. You can leave the column or delete it. |
| image | No | Full image URL, for example from Dash. Leave blank for a text-only card. Use images on all cards or none, so the cards line up. |
| image_alt | No | Alt text. Leave blank if the image is decorative. |
| project | No | One or more project names, separated by commas, for example `B&NES sections 4 to 6` |
| location | No | One or more locations, separated by commas, for example `Saltford, Bath` |
| end_date | No | After this date the update drops out of the latest view. It stays in the all view, labelled "Ended". |
| status | No | Put `draft` to hide a row. Anything else, or blank, is live. |

Tip: add data validation to the project and location columns (Data > Data validation > Dropdown) so names are always spelt the same way.

## 2. Host it on GitHub Pages

1. Add `index.html` to a folder in a public repo, for example `project-updates/` in a `weca_web_embeds` repo under the westofengland-ca organisation.
2. In the repo, go to Settings > Pages > Deploy from a branch > `main` / root.
3. The widget will be at `https://westofengland-ca.github.io/weca_web_embeds/project-updates/`.

## 3. Embed in WordPress

WordPress strips scripts from the block, so the iframe needs a fixed height. Start with the heights below, check the page at desktop and mobile widths, and adjust.

Latest updates for one project:

```html
<iframe
  src="https://westofengland-ca.github.io/weca_web_embeds/project-updates/?project=bnes-sections-4-to-6&more=https://www.westofengland-ca.gov.uk/what-we-do/transport/transport-corridor-projects/bristol-bath-strategic-corridor/updates/"
  title="Latest updates for Keynsham to Oldfield Park"
  style="width:100%; height:520px; border:0;"
  loading="lazy"></iframe>
```

All updates page:

```html
<iframe
  src="https://westofengland-ca.github.io/weca_web_embeds/project-updates/?view=all"
  title="All project updates"
  style="width:100%; height:1500px; border:0;"
  loading="lazy"></iframe>
```

Put the section heading and intro text in WordPress above the iframe, not inside it, so editors can change them.

### Settings in the embed URL

| Setting | Example | What it does |
|---|---|---|
| view | `view=all` | `latest` (default) or `all` |
| project | `project=bnes-sections-4-to-6` | Show only these projects. Separate several with commas. |
| location | `location=saltford,bath` | Show only these locations. Separate several with commas. |
| limit | `limit=3` | Number of cards in the latest view (default 4, maximum 12) |
| cols | `cols=3` | Columns on desktop (default 4) |
| more | `more=https://…` | Adds a "View all updates" button linking to this URL |
| moretext | `moretext=See all works updates` | Changes the button text |

Filter values are the names in lower case, with `&` removed and spaces and other characters replaced by hyphens. For example, `B&NES sections 4 to 6` becomes `bnes-sections-4-to-6`, and `Hicks Gate` becomes `hicks-gate`.

Several projects or several locations match any of them. A project and a location together must both match.

In the all view, `project` and `location` set the starting filters, so you can link to a pre-filtered page by changing the iframe `src`.

## Testing locally

Run `python3 -m http.server` in this folder and open `http://localhost:8000/?src=sheet-template.csv`. The `src` setting only works on localhost, so nobody can point the live widget at a different sheet.
