# Inhalte der Seiten bearbeiten

Jede Seite liegt in **einem eigenen MongoDB-Dokument**:

- Datenbank: die Datenbank aus `MONGODB_URI` (aktuell `inwo`)
- Collection: `pages`
- Startseite: `_id: "home"` (Seed aus `src/content/*.json`)
- Geld-Unterseite: `_id: "geld"` (Seed aus `src/content/geld.json`)
- Redaktioneller Zeitstempel: `updatedAt`

Navigation und Footer werden auf allen Seiten aus dem `home`-Dokument
geladen.

## Ablauf

1. `GET /` liest das Dokument bei **jedem** Seitenaufruf und baut die Seite
   daraus (kein Serverneustart nach Änderungen nötig).
2. Jeder bearbeitbare Text trägt `data-edit-path="…"` und ein kleines
   Bleistift-Icon. Ein Klick öffnet einen Dialog mit Textfeld.
3. Speichern ruft `PATCH /api/content` mit
   `{ "page": "geld", "path": "hero.title", "value": "…" }` auf
   (`page` ist optional, Standard `home`). Serverseitig wird per `$set`
   genau dieses Textfeld im passenden Dokument aktualisiert.
   `GET /api/content?page=geld` liefert das Dokument zum Lesen.
4. Die JSON-Dateien in `src/content/` sind nur der **Seed** für den ersten
   Start und der **Fallback**, falls MongoDB nicht erreichbar ist. Sie
   werden nie zurückschrieben.

## Dokumentstruktur

```
{
  _id: "home",
  title, description,          // Seitentitel & Meta-Description
  updatedAt,
  nav:      { brand, brandSub, anchors[], ctaLabel, blogLabel, blogHref, overlayLinks[] },
  footer:   { contact{}, spenden{}, newsletter{}, social{}, links[], … },
  facts:    { … },             // Quellenangaben zu Statistiken
  hero:     { eyebrow, headline, subline, intro, primaryCta, secondaryCta },
  zins:     { title, intro, scenes[], faq[], faqHeading, readMore },
  boden:    { title, intro, statusNote, scenes[], readMore, callRef },
  zukunft:  { title, intro, stations[], schluss, sourceNote },
  inwo:     { title, intro, pitchVideo, theories[] },
  stimmen:  { enabled, title, intro, testimonials[] },
  aktuell:  { title, events, posts, videos },
  mehr:     { title, intro, tiles[] },
  mitmachen:{ title, intro, paths[], calls[], newsletter, foerdermitglied, spenden },
  events:   [ { id, titel, start, ort, link, … } ],
  posts:    [ { id, titel, slug, teaser, veroeffentlicht_am, … } ],
  videos:   [ { id, kanal, titel, … } ]
}
```

Pfade für den Editor sind Dot-Pfade mit Array-Indizes, z. B.
`zins.scenes.0.text`, `mitmachen.calls.2.ctaLabel` oder
`events.0.ort`. Auch die in der Aktuell-Sektion angezeigten Termine und
Beiträge liegen damit im selben Dokument; `/api/events`, `/api/posts`
und `/api/videos` liefern dieselben Listen aus dem Dokument.

### Dokument der Geld-Seite (`/geld`)

```
{
  _id: "geld",
  title, description,
  updatedAt,
  hero:      { eyebrow, title, subline, lead, text },
  grundlagen:{ title, items[ { label, href } ] },
  wissen:    { title, items[ { title, date, href, teaser } ], allLabel, allHref },
  blog:      { title, items[ … ], allLabel, allHref },
  artikel:   { title, items[ … ] },
  sidebar:   { cta { eyebrow, title, text, label, href },
               issues { title, items[ { title, date, href } ] } },
  sourceNote
}
```

Die Unterseite nutzt dieselben Bleistift-Icons; ihre Felder tragen
zusätzlich `data-edit-page="geld"`, damit der Editor das richtige
Dokument anspricht. Die Links selbst (`href`) bleiben wie überall unter
Code-Kontrolle.

## Erlaubte Felder

Nur Textfelder aus einer festen Whitelist (Überschriften, Fließtexte,
Labels, Fragen/Antworten, Kontakt-/Footer-Texte, Faktenwerte) sind
änderbar. Struktur, Links (`href`), Theme-Flags, `enabled`, `_id` und
dergleichen bleiben unter Code-Kontrolle. Zusätzlich gilt:

- maximal 5.000 Zeichen pro Feld
- nur existierende String-Felder im Dokument
- 120 Änderungen pro IP und 10 Minuten
- HTML wird beim Rendern durch Nunjucks escaped (kein Markup-Injection)

## Sicherheit / nächster Schritt

Wie gewünscht ist Bearbeiten in dieser Phase **für alle offen** – es gibt
noch keine Anmeldung. Das ist bewusst nur ein Zwischenstand; sobald das
UserManagement steht, wird `PATCH /api/content` hinter Login und Rollen
gelegt (Editor/Admin). Bis dahin sollte die Seite nicht breit beworben
werden.

## Dokument neu aufsetzen (Reset)

Dokument löschen und Seite neu aufrufen – der Seed aus
`src/content/*.json` wird dann neu eingespielt:

```bash
docker exec mongodb mongosh -u inwo -p "$MONGO_PASSWORD" \
  --authenticationDatabase inwo --quiet \
  --eval 'db.getSiblingDB("inwo").pages.deleteOne({_id:"home"}); db.getSiblingDB("inwo").pages.deleteOne({_id:"geld"})'
curl -s http://127.0.0.1:4100/ > /dev/null
curl -s http://127.0.0.1:4100/geld > /dev/null
```

(Passwort nicht im Klartext in Shell-History schreiben; `MONGODB_URI`
aus `.env` nutzen.)
