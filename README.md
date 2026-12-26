<h1 align="center">kleinanzeigen-mcp</h1>

<p align="center"><sub>From the same series: <a href="https://github.com/Samxel/geizhals-mcp">geizhals-mcp</a> · <a href="https://github.com/Samxel/willhaben-mcp">willhaben-mcp</a> · <a href="https://github.com/Samxel/rabatt-mcp">rabatt-mcp</a></sub></p>

An MCP server that lets an AI search [Kleinanzeigen](https://www.kleinanzeigen.de)
listings and pull ad and seller details. It wraps the Kleinanzeigen Android
app's API (`api.kleinanzeigen.de` / `gateway.kleinanzeigen.de`) and returns the
important fields to the AI.

<p align="center">
  <a href="https://www.kleinanzeigen.de/"><img alt="Listings" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FSamxel%2Fkleinanzeigen-mcp%2Fcoverage%2Fcoverage.json&query=%24.listings&label=Listings&color=green&suffix=%20live&cacheSeconds=3600"></a>
  <a href="https://themen.kleinanzeigen.de/ueber-uns/"><img alt="Monthly visitors" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FSamxel%2Fkleinanzeigen-mcp%2Fcoverage%2Fcoverage.json&query=%24.visitors&label=Visitors&color=ff7300&suffix=%20%2Fmonth&cacheSeconds=3600"></a>
  <a href="https://themen.kleinanzeigen.de/ueber-uns/"><img alt="Commercial users" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FSamxel%2Fkleinanzeigen-mcp%2Fcoverage%2Fcoverage.json&query=%24.commercial_users&label=Commercial%20users&color=1e6fff&cacheSeconds=3600"></a>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#setup">Setup</a> ·
  <a href="#tools">Tools</a> ·
  <a href="#disclaimer">Disclaimer</a> ·
  <a href="#license">License</a>
</p>

<p align="center"><sub><a href="README.de.md">Diese Anleitung auf Deutsch</a></sub></p>

## Highlights

- **Visual Listing Analysis**  
  Downloads and analyzes the actual ad photos, allowing vision-capable AI to inspect an item's **condition, wear, damage, completeness, and other visual details** instead of relying only on the seller's description. Small by default, sharp enough to read a label when asked.

- **Filters the API doesn't have**  
  `title_only`, `require` and `exclude` are applied by this server, which loads further pages on its own, so an AI gets **the number of real matches it asked for** instead of re-searching to work around accessories and wrong variants.

- **From discovery to full inspection**  
  Find relevant ads, then retrieve **complete descriptions, itemised attributes, locations and seller reputation** for up to ten ads at once, and look through each ad's **photos**.

## Setup

### 1. Install uv

[uv](https://docs.astral.sh/uv/getting-started/installation/) downloads and
runs the server, you need nothing else. Open a new terminal after installing it.

Windows:

```powershell
winget install --id=astral-sh.uv -e
```

macOS / Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 2. Add the server to your client

The client starts the server by itself when it needs it.

**Claude Code**

```bash
claude mcp add --scope user kleinanzeigen -- uvx --from https://github.com/Samxel/kleinanzeigen-mcp/archive/main.zip kleinanzeigen-mcp --stdio
```

**Claude Desktop**

Open **Settings > Developer > Edit Config**, add this, then quit Claude Desktop
completely and start it again:

```json
{
  "mcpServers": {
    "kleinanzeigen": {
      "command": "uvx",
      "args": ["--from", "https://github.com/Samxel/kleinanzeigen-mcp/archive/main.zip", "kleinanzeigen-mcp", "--stdio"]
    }
  }
}
```

If the file already has `mcpServers`, add only the `kleinanzeigen` entry. If `uvx` isn't
found, put its full path in `command` (`which uvx` on macOS, `where.exe uvx` on
Windows).

**Codex**

```bash
codex mcp add kleinanzeigen -- uvx --from https://github.com/Samxel/kleinanzeigen-mcp/archive/main.zip kleinanzeigen-mcp --stdio
```

**Cursor, VS Code and other clients**

Put the JSON from above in the client's MCP config. In VS Code's
`.vscode/mcp.json` the top-level key is `servers` instead of `mcpServers`.

### 3. Try it

Ask "Find me a used iPhone 13 with 128 GB near Berlin". Every tool is
read-only, so you can safely set them to always allow.

### Other ways to run it

<details>
<summary>From a clone</summary>

```bash
git clone https://github.com/Samxel/kleinanzeigen-mcp
```

In step 2, replace everything from `uvx` on with this:

```bash
uv run /path/to/kleinanzeigen-mcp/main.py --stdio
```

In JSON that is `"command": "uv"` and
`"args": ["run", "/path/to/kleinanzeigen-mcp/main.py", "--stdio"]`. Use forward slashes
on Windows too.

Without uv you need Python 3.10+: run `pip install -r requirements.txt` in the
cloned folder and use `python` (`python3` on macOS/Linux) instead of `uv run`.

</details>

<details>
<summary>Over HTTP, for claude.ai and the mobile apps</summary>

Without `--stdio`, the server listens on `http://127.0.0.1:8020/mcp`:

```bash
uv run /path/to/kleinanzeigen-mcp/main.py
```

Host, port and path are at the top of `kleinanzeigen/server.py`.

claude.ai and the mobile apps can't reach your own machine, so they need a
public HTTPS URL, e.g. through cloudflared. The server only accepts requests
addressed to localhost, so the tunnel has to rewrite the Host header:

```bash
cloudflared tunnel --url http://127.0.0.1:8020 --http-host-header 127.0.0.1:8020
```

Add the tunnel's URL with `/mcp` at the end under **Settings > Connectors > Add
custom connector**. Anyone who has the URL can use the server, so put
authentication in front of it.

</details>

## Tools

Results come as compact JSON, and fields without a value are left out. Every
hit and ad carries its `url`; the AI is told to link every ad it names.

<details>
<summary><code>search_kleinanzeigen(query, ...)</code>: search listings by keyword and/or category</summary>

Search by free-text keyword and/or category (id or name; the name doesn't have
to be exact: "Handys" finds "Handy & Telefon", "Laptop" finds "Laptops &
Notebooks", and if nothing matches, the closest categories are suggested).
Filters for category-specific attributes, location/radius or postcode, price
range, offer/wanted, private/commercial, shipping and "Direkt kaufen", plus
sorting and paging (`rows` up to 30).

Client-side filters, applied here over what Kleinanzeigen returns, paging on
until `rows` matches turn up or 250 ads were scanned:
- `title_only`: every word of `query` must be in the title
- `require`: terms that must appear in title or description ("128gb" matches
  "128 GB" too). This is where specs belong: sellers write the same storage
  size several ways and often leave it out of the title.
- `exclude`: drop ads whose title carries these ("kabel" catches "Ladekabel",
  "pro" spares "Prozessor")

Paid "TOP" placements are left out unless `include_top_ads=True`. They sit
above any sort order and are mostly repair shops and buyers ("Ankauf"), not
the item. Each hit says whether it `ships` and how many photos it has
(`image_count`). `total`, `next_offset` and `has_more` say where to continue;
`next_offset` points at the exact ad a filtered search stopped at, so no match
is skipped between pages.

</details>

<details>
<summary><code>get_ad_detail(ad_id | ids)</code>: get one ad, or up to ten, in full</summary>

Everything about one ad: full description, attributes by the label the ad page
shows ("Zustand", "Speicher", ...), category, location, shipping options, the
seller's rating and how many photos it has. Pass up to 10 `ids` instead of
`ad_id` to compare several in one call; they come back as `{count, ads,
failed}`, and an ad that is gone lands in `failed` instead of failing the rest.

</details>

<details>
<summary><code>get_ad_images(ad_id, max_images=4, offset=0, detail="low")</code>: look at an ad's photos</summary>

Download an ad's photos (at most 10 per call, `offset` pages through the rest)
and return them as real image content, so a vision-capable client sees the
pictures instead of just URLs. `detail="low"` (300×400, about 160 tokens per
photo) is enough for condition and completeness; `detail="high"` (720×960,
about 900 tokens) reads small print such as a label, a serial number or a
screen.

</details>

<details>
<summary><code>get_seller_info(seller_id)</code>: see who is selling</summary>

Name, private vs commercial, member-since date, ad counts, followers, reply
speed and Kleinanzeigen's reputation score. Kleinanzeigen may block the profile
data for VPN or datacenter addresses; `partial` then says so, and the
reputation still comes back.

</details>

<details>
<summary><code>search_locations(query, limit=10)</code>: find a location id</summary>

Look up location ids for the `location_id` filter by name prefix: states,
cities and districts (at most 50 per call; `count` says how many matched). For
a postcode, pass `zip_code` to the search instead.

</details>

<details>
<summary><code>get_category_filters(category, key)</code>: list a category's attribute filters</summary>

The attribute filters the search's `attributes` argument takes for one
category, straight from Kleinanzeigen's own search-options schema, with each
filter's `values` as a value-to-label map (`{"bmw": "BMW"}`). They narrow far
better than extra words in `query`: in "PC-Zubehör & Software" they cut a
search down to `grafikkarten` or `mainboards` outright. A category with long
value lists (cars list every make) can be narrowed to one filter with `key`,
by key or label (`"autos.marke"` or `"Marke"`).

</details>

<details>
<summary><code>list_categories(query, limit=40)</code>: look up category ids</summary>

Browse the category tree for the ids the search takes, each with its path (at
most 100 per call). The tree (159 categories) ships with the server in
`kleinanzeigen/data/categories.json`, so this costs no request. It stops fairly
high up: finer cuts like "Grafikkarten" are attribute filters.

</details>

## Disclaimer

This is an independent, unofficial project and is not affiliated with, endorsed
by, or connected to Kleinanzeigen or Adevinta. "Kleinanzeigen" and all related
trademarks belong to their respective owners.

It uses an unofficial interface of the Kleinanzeigen app, which can change or
go away at any time. You are responsible for how you use it: respect
Kleinanzeigen's Terms of Service and applicable law, don't hammer their
servers, and don't collect personal data from listings.

If you're a rights holder and have a concern about this repository, please open
an issue and I'll respond promptly.

## License

[`MIT LICENSE`](LICENSE). Provided "as is", without warranty.

<p align="center"><sub><a href="README.de.md">Diese Anleitung auf Deutsch</a></sub></p>
