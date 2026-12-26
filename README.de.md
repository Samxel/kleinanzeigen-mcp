<h1 align="center">kleinanzeigen-mcp</h1>

<p align="center"><sub>Aus derselben Reihe: <a href="https://github.com/Samxel/geizhals-mcp">geizhals-mcp</a> · <a href="https://github.com/Samxel/willhaben-mcp">willhaben-mcp</a> · <a href="https://github.com/Samxel/rabatt-mcp">rabatt-mcp</a></sub></p>

Ein MCP-Server, mit dem eine KI Anzeigen auf
[Kleinanzeigen](https://www.kleinanzeigen.de) durchsuchen und Details zu
Anzeigen und Verkäufern abrufen kann. Er nutzt die API der
Kleinanzeigen-Android-App (`api.kleinanzeigen.de` / `gateway.kleinanzeigen.de`)
und gibt der KI die wichtigen Felder zurück.

<p align="center">
  <a href="https://www.kleinanzeigen.de/"><img alt="Listings" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FSamxel%2Fkleinanzeigen-mcp%2Fcoverage%2Fcoverage.json&query=%24.listings&label=Listings&color=green&suffix=%20live&cacheSeconds=3600"></a>
  <a href="https://themen.kleinanzeigen.de/ueber-uns/"><img alt="Monthly visitors" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FSamxel%2Fkleinanzeigen-mcp%2Fcoverage%2Fcoverage.json&query=%24.visitors&label=Visitors&color=ff7300&suffix=%20%2Fmonth&cacheSeconds=3600"></a>
  <a href="https://themen.kleinanzeigen.de/ueber-uns/"><img alt="Commercial users" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FSamxel%2Fkleinanzeigen-mcp%2Fcoverage%2Fcoverage.json&query=%24.commercial_users&label=Commercial%20users&color=1e6fff&cacheSeconds=3600"></a>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#einrichtung">Einrichtung</a> ·
  <a href="#tools">Tools</a> ·
  <a href="#haftungsausschluss">Haftungsausschluss</a> ·
  <a href="#lizenz">Lizenz</a>
</p>

<p align="center"><sub><a href="README.md">Read this in English</a></sub></p>

## Highlights

- **Anzeigen auch optisch prüfen**  
  Lädt die echten Fotos einer Anzeige herunter, damit eine KI mit Bildverständnis **Zustand, Gebrauchsspuren, Schäden, Vollständigkeit und andere Details** selbst sieht, statt sich nur auf die Beschreibung des Verkäufers zu verlassen. Standardmäßig klein, auf Wunsch scharf genug, um ein Etikett zu lesen.

- **Filter, die die API nicht hat**  
  `title_only`, `require` und `exclude` wendet dieser Server selbst an und lädt dabei automatisch weitere Seiten. So bekommt eine KI **so viele echte Treffer, wie sie angefragt hat**, statt immer wieder neu zu suchen, um Zubehör und falsche Varianten loszuwerden.

- **Vom Fund bis zur genauen Prüfung**  
  Passende Anzeigen finden und dann **vollständige Beschreibungen, Merkmale, Standorte und Verkäuferbewertungen** für bis zu zehn Anzeigen auf einmal abrufen und die **Fotos** jeder Anzeige ansehen.

## Einrichtung

### 1. uv installieren

[uv](https://docs.astral.sh/uv/getting-started/installation/) lädt den Server
herunter und startet ihn, mehr brauchst du nicht. Öffne nach der Installation
ein neues Terminal.

Windows:

```powershell
winget install --id=astral-sh.uv -e
```

macOS / Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 2. Server im Client eintragen

Der Client startet den Server selbst, wenn er ihn braucht.

**Claude Code**

```bash
claude mcp add --scope user kleinanzeigen -- uvx --from https://github.com/Samxel/kleinanzeigen-mcp/archive/main.zip kleinanzeigen-mcp --stdio
```

**Claude Desktop**

Öffne **Settings > Developer > Edit Config**, füg das ein, beende Claude
Desktop vollständig und starte es neu:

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

Steht `mcpServers` schon in der Datei, ergänz nur den Eintrag `kleinanzeigen`. Wird `uvx`
nicht gefunden, trag bei `command` den vollen Pfad ein (`which uvx` unter
macOS, `where.exe uvx` unter Windows).

**Codex**

```bash
codex mcp add kleinanzeigen -- uvx --from https://github.com/Samxel/kleinanzeigen-mcp/archive/main.zip kleinanzeigen-mcp --stdio
```

**Cursor, VS Code und andere Clients**

Trag das JSON von oben in die MCP-Konfiguration des Clients ein. In der
`.vscode/mcp.json` von VS Code heißt der oberste Schlüssel `servers` statt
`mcpServers`.

### 3. Ausprobieren

Sag zum Beispiel: „Such mir ein gebrauchtes iPhone 13 mit 128 GB in der Nähe von Berlin“. Alle Tools lesen nur, du
kannst sie also bedenkenlos immer erlauben.

### Andere Startmöglichkeiten

<details>
<summary>Aus einem Klon</summary>

```bash
git clone https://github.com/Samxel/kleinanzeigen-mcp
```

Ersetz in Schritt 2 alles ab `uvx` durch:

```bash
uv run /pfad/zu/kleinanzeigen-mcp/main.py --stdio
```

Im JSON sind das `"command": "uv"` und
`"args": ["run", "/pfad/zu/kleinanzeigen-mcp/main.py", "--stdio"]`, auch unter Windows
mit normalen Schrägstrichen.

Ohne uv brauchst du Python 3.10+: Führ `pip install -r requirements.txt` im
geklonten Ordner aus und nimm `python` (unter macOS/Linux `python3`) statt
`uv run`.

</details>

<details>
<summary>Über HTTP, für claude.ai und die Mobil-Apps</summary>

Ohne `--stdio` lauscht der Server auf `http://127.0.0.1:8020/mcp`:

```bash
uv run /pfad/zu/kleinanzeigen-mcp/main.py
```

Host, Port und Pfad stehen oben in `kleinanzeigen/server.py`.

claude.ai und die Mobil-Apps erreichen deinen Rechner nicht direkt, dafür
brauchst du eine öffentliche HTTPS-URL, z. B. über cloudflared. Der Server
nimmt nur Anfragen an localhost an, der Tunnel muss also den Host-Header
umschreiben:

```bash
cloudflared tunnel --url http://127.0.0.1:8020 --http-host-header 127.0.0.1:8020
```

Trag die URL des Tunnels mit `/mcp` am Ende unter **Settings > Connectors > Add
custom connector** ein. Jeder, der die URL kennt, kann den Server nutzen, also
stell eine Authentifizierung davor.

</details>

## Tools

Ergebnisse kommen als kompaktes JSON, Felder ohne Wert fallen weg. Jeder
Treffer und jede Anzeige hat eine `url`; die KI soll jede genannte Anzeige
verlinken.

<details>
<summary><code>search_kleinanzeigen(query, ...)</code>: Anzeigen nach Suchbegriff und/oder Kategorie durchsuchen</summary>

Suche per Freitext und/oder Kategorie (ID oder Name; der Name muss nicht exakt
sein: „Handys“ findet „Handy & Telefon“, „Laptop“ findet „Laptops & Notebooks“,
und passt nichts, werden die ähnlichsten Kategorien vorgeschlagen). Filter für
kategoriespezifische Merkmale, Ort mit Umkreis oder Postleitzahl, Preisspanne,
Angebot/Gesuch, privat/gewerblich, Versand und „Direkt kaufen“, dazu Sortierung
und Blättern (`rows` höchstens 30).

Filter, die hier über die Antwort von Kleinanzeigen laufen und weiterblättern,
bis `rows` Treffer gefunden oder 250 Anzeigen durchgesehen sind:
- `title_only`: Jedes Wort aus `query` muss im Titel stehen
- `require`: Begriffe, die in Titel oder Beschreibung vorkommen müssen
  („128gb“ findet auch „128 GB“). Hierher gehören Spezifikationen: Verkäufer
  schreiben dieselbe Speichergröße auf verschiedene Arten und lassen sie oft
  ganz aus dem Titel weg.
- `exclude`: Anzeigen verwerfen, deren Titel diese Wörter enthält („kabel“
  erwischt „Ladekabel“, „pro“ verschont „Prozessor“)

Bezahlte „TOP“-Platzierungen bleiben draußen, außer mit
`include_top_ads=True`. Sie stehen über jeder Sortierung und sind meist
Reparaturdienste und Aufkäufer („Ankauf“), nicht der gesuchte Artikel. Jeder
Treffer sagt, ob er versendet wird (`ships`) und wie viele Fotos er hat
(`image_count`). `total`, `next_offset` und `has_more` sagen, wo es
weitergeht; `next_offset` zeigt genau auf die Anzeige, bei der eine gefilterte
Suche aufgehört hat, zwischen zwei Seiten geht also kein Treffer verloren.

</details>

<details>
<summary><code>get_ad_detail(ad_id | ids)</code>: eine Anzeige, oder bis zu zehn, vollständig abrufen</summary>

Alles zu einer Anzeige: die volle Beschreibung, Merkmale unter der
Bezeichnung, die auch die Anzeigenseite zeigt („Zustand“, „Speicher“, …),
Kategorie, Ort, Versandoptionen, die Bewertung des Verkäufers und wie viele
Fotos sie hat. Statt `ad_id` gehen auch bis zu 10 `ids`, um mehrere in einem
Aufruf zu vergleichen; sie kommen als `{count, ads, failed}` zurück, und eine
Anzeige, die nicht mehr existiert, landet in `failed`, statt den Rest scheitern
zu lassen.

</details>

<details>
<summary><code>get_ad_images(ad_id, max_images=4, offset=0, detail="low")</code>: die Fotos einer Anzeige ansehen</summary>

Lädt die Fotos einer Anzeige herunter (höchstens 10 pro Aufruf, `offset`
blättert durch den Rest) und gibt sie als echte Bilder zurück, damit ein Client
mit Bildverständnis die Fotos sieht statt nur URLs. `detail="low"` (300×400,
rund 160 Tokens pro Foto) reicht für Zustand und Vollständigkeit;
`detail="high"` (720×960, rund 900 Tokens) liest Kleingedrucktes wie ein
Etikett, eine Seriennummer oder einen Bildschirm.

</details>

<details>
<summary><code>get_seller_info(seller_id)</code>: sehen, wer verkauft</summary>

Name, privat oder gewerblich, Mitglied seit, Zahl der Anzeigen, Follower,
Antwortzeit und der Bewertungswert von Kleinanzeigen. Bei VPN- oder
Rechenzentrumsadressen kann Kleinanzeigen die Profildaten blockieren; `partial`
weist dann darauf hin, und die Bewertung kommt trotzdem zurück.

</details>

<details>
<summary><code>search_locations(query, limit=10)</code>: eine Orts-ID finden</summary>

Sucht Orts-IDs für den Filter `location_id` nach dem Namensanfang: Bundesländer,
Städte und Stadtteile (höchstens 50 pro Aufruf; `count` sagt, wie viele
passten). Für eine Postleitzahl gibst du der Suche stattdessen `zip_code` mit.

</details>

<details>
<summary><code>get_category_filters(category, key)</code>: die Merkmalfilter einer Kategorie auflisten</summary>

Die Merkmalfilter, die das Argument `attributes` der Suche für eine Kategorie
annimmt, direkt aus dem Suchschema von Kleinanzeigen, mit den `values` jedes
Filters als Zuordnung von Wert zu Bezeichnung (`{"bmw": "BMW"}`). Sie grenzen
viel besser ein als zusätzliche Wörter in `query`: In „PC-Zubehör & Software“
lässt sich die Suche damit direkt auf `grafikkarten` oder `mainboards`
beschränken. Eine Kategorie mit langen Wertelisten (Autos listen jede Marke)
lässt sich mit `key` auf einen Filter beschränken, per Schlüssel oder
Bezeichnung (`"autos.marke"` oder `"Marke"`).

</details>

<details>
<summary><code>list_categories(query, limit=40)</code>: Kategorie-IDs nachschlagen</summary>

Durchsucht den Kategoriebaum nach den IDs, die die Suche braucht, jeweils mit
Pfad (höchstens 100 pro Aufruf). Der Baum (159 Kategorien) liegt dem Server in
`kleinanzeigen/data/categories.json` bei, das kostet also keine Anfrage. Er
endet recht weit oben: Feinere Einteilungen wie „Grafikkarten“ sind
Merkmalfilter.

</details>

## Haftungsausschluss

Das ist ein unabhängiges, inoffizielles Projekt ohne Verbindung zu
Kleinanzeigen oder Adevinta; beide unterstützen oder empfehlen es nicht.
„Kleinanzeigen“ und alle zugehörigen Marken gehören ihren jeweiligen Inhabern.

Es nutzt eine inoffizielle Schnittstelle der Kleinanzeigen-App, die sich
jederzeit ändern oder wegfallen kann. Du bist dafür verantwortlich, wie du es
nutzt: Halte dich an die Nutzungsbedingungen von Kleinanzeigen und an geltendes
Recht, überlaste die Server nicht und sammle keine personenbezogenen Daten aus
Anzeigen.

Falls du Rechteinhaber bist und Bedenken zu diesem Repository hast, eröffne
bitte ein Issue, ich melde mich umgehend.

## Lizenz

[`MIT LICENSE`](LICENSE). Ohne Gewähr.

<p align="center"><sub><a href="README.md">Read this in English</a></sub></p>
