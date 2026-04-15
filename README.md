# How Old Is My Piano?

A client-side web application that estimates a piano's year of manufacture and current age from its manufacturer name and serial number. Serial number data is sourced from the [Blue Book of Pianos](https://www.bluebookofpianos.com/serial1.htm).

## Usage

1. Open `index.html` in a browser (or visit the deployed URL).
2. Type your piano's manufacturer name into the **Manufacturer** field. An autocomplete dropdown will filter the 144 supported brands as you type — select your manufacturer from the list.
3. Enter the **Serial Number** from your piano (usually stamped on the plate inside the lid, or on the soundboard).
4. Click **Look Up My Piano**.

The app will display the estimated year of manufacture, the piano's approximate age, and a link to the manufacturer's Wikipedia page.

**Note:** Year estimates are approximate. The Blue Book data records the serial number at the *start* of each year, so the result reflects the closest documented year — typically accurate to within a year or two for well-documented brands, and within a decade for sparser datasets.

## Deployment

This is a fully static site — no server, build step, or dependencies required. Both files must be served together:

```
index.html
pianoSerials.js
```

### GitHub Pages

```bash
git init
git add index.html pianoSerials.js
git commit -m "Initial commit"
gh repo create how-old-is-my-piano --public --source=. --push
# Then enable Pages in the repo settings: Settings → Pages → Deploy from branch → main
```

### Netlify / Vercel

Drag and drop the project folder onto [netlify.com/drop](https://app.netlify.com/drop), or connect the repository for automatic deploys on push.

### Any static host (S3, Cloudflare Pages, etc.)

Upload `index.html` and `pianoSerials.js` to the same directory. No server-side configuration needed.

## Development

### Prerequisites

None. The app uses vanilla JavaScript with no build tooling or package dependencies.

### Running locally

Because `pianoSerials.js` is loaded as a separate script, you need a local HTTP server (browsers block `file://` cross-origin script loads in some configurations):

```bash
# Python (built-in)
python3 -m http.server 8080

# Node.js (npx, no install required)
npx serve .

# Then open http://localhost:8080
```

### Updating the serial number data

`pianoSerials.js` exports a single constant `PIANO_SERIAL_DATA`. Each key is an uppercase manufacturer name; each value has a `serials` array of `[year, serialNumber]` pairs sorted by serial number ascending.

```js
const PIANO_SERIAL_DATA = {
  "STEINWAY & SONS": {
    serials: [
      [1856, 1000],
      [1857, 1800],
      // ...
    ]
  },
  // ...
};
```

To add or correct a manufacturer, edit `pianoSerials.js` directly and follow the same format. Serial numbers may be integers or strings (for alphanumeric serials like Kawai's `"A6904"` format).

### Adding Wikipedia links

Known manufacturers have curated Wikipedia slug mappings in `WIKI_SLUGS` near the top of the `<script>` block in `index.html`. For manufacturers not in the map, the app falls back to a Wikipedia search URL. To add a precise link, append an entry:

```js
"MANUFACTURER NAME": "Wikipedia_Article_Title",
```

Use underscores and percent-encode special characters (`&` → `%26`).
