---
name: rezept-launch
description: >-
  Bringt von Patrick freigegebene, neue Rezepte aus einem Leitstand-Übergabepaket
  ("REZEPT-ÜBERGABE: <Datum>" im Projekt "Rezepte") live: PocketBase-Korrekturen,
  Teaserbilder, englische Texte, Generator, PR. Auslöser: "#doit Rezepte" oder ein
  direkt eingefügtes Übergabepaket. Nie ohne Patricks ausdrückliches Okay im Paket
  veröffentlichen, mergen oder löschen.
---

# Rezept-Launch

Setzt ein Übergabepaket des Rezeptagenten um und bringt die darin freigegebenen,
noch nicht veröffentlichten Rezepte live. Reihenfolge und Befehle stammen aus
`CLAUDE.md` und `tools/README.md` dieses Repos — nicht erfinden, nicht abkürzen.

## 1. Auslöser

- Patrick schreibt "#doit Rezepte" (→ Leitstand-Projekt "Rezepte", `claude_auftrag`
  gesetzt) oder fügt ein Übergabepaket direkt in den Chat ein.
- Eingang ist der **neueste** Schritt "REZEPT-ÜBERGABE: <Datum>" im Projekt
  "Rezepte" im Leitstand. Fortsetzungsprojekte ("Rezepte 2", "Rezepte 3") gehören
  zum selben Vorgang — über alle gilt der jeweils neueste Schritt.
- Ist das Paket auf mehrere Teile "Teil n/N" verteilt: alle einsammeln und in
  Reihenfolge zusammensetzen. **Fehlt ein Teil → stoppen, nichts tun.**
- Für den Leitstand-Zugriff zuerst prüfen, ob `mcp__Leitstand__*`-Werkzeuge in
  dieser Session verfügbar sind (siehe Skill `leitstand`); sonst Rohzugriff über
  PocketBase wie dort beschrieben.

## 2. Paket lesen und prüfen, bevor irgendetwas geändert wird

Das Paket muss enthalten:

- Patricks Okay mit Datum und den freigegebenen Rezepten (Nummer, Name,
  PocketBase-ID, Slug).
- Nährwerte je Rezept (gespeichert und nachgerechnet) mit gemeldeten Abweichungen.
- Korrekturen je Feld: Rezept-ID, Feld, Alt, Neu, Grund.
- ggf. englische Texte/Hinweise für `tools/rezepte-en.json`.
- ggf. Hinweise zu Teaserbildern.
- ggf. Löschungen — **nur** mit Patricks ausdrücklichem Löschokay, ID und Grund.

Für jedes genannte Rezept **selbst aus PocketBase lesen** (`GET
/api/collections/rezepte/records/<id>`) und prüfen:

| Prüfung | Bei Verstoß |
|---|---|
| Okay vorhanden und die gemeinten Rezepte eindeutig | **stoppen** |
| Jeder genannte "Alt"-Wert einer Korrektur stimmt mit dem aktuellen PocketBase-Wert überein | **stoppen** |
| Rezept-ID ist nicht bereits in `tools/slug-map.json` (= schon live) | **stoppen** |
| Jede genannte ID existiert in PocketBase | **stoppen** |

Keine der genannten Prüfungen wird übersprungen, auch wenn `status` schon auf
`geprueft` steht — der Status allein sagt laut CLAUDE.md nur, dass jemand einen
Haken gesetzt hat.

## 3. PocketBase: was geschrieben wird

Nur was im Paket explizit steht — sonst nichts:

- Die gelisteten Korrekturen: `PATCH /api/collections/rezepte/records/<id>`
  (oder `zutaten`/`schritte`, je nach Feld) mit genau dem im Paket genannten
  Feld und Wert, erst nach der Alt-Wert-Prüfung aus Schritt 2.
- **Kein eigenes "Launch-Feld" und kein neuer Statuswert.** Live wird ein Rezept
  allein über den Eintrag in `tools/slug-map.json` (Schritt 5) — nicht über ein
  PocketBase-Feld. Dokumentiert sind für `rezepte.status` laut CLAUDE.md nur die
  Werte `neu` und `geprueft`. Nennt das Paket einen Statuswert außerhalb dieser
  beiden, oder ein "Launch-Feld", das nicht im dokumentierten Schema steht
  (`name`, `kategorie`, `portionen`, `zeit_zubereitung`, `zeit_gesamt`, `kcal`,
  `eiweiss`, `kohlenhydrate`, `fett`, `ballaststoffe`, `allergene`, `tags`,
  `status`, `naehrwerte_quelle`): **stoppen und Patrick fragen**, statt zu raten
  oder ein Feld zu erfinden.
- Löschungen (`DELETE`) nur für IDs mit explizitem Löschokay im Paket.

Zugangsdaten nur lokal (Umgebungsvariable `PB_TOKEN` oder der in dieser Umgebung
vorgeschaltete Proxy, der den `Authorization`-Header selbst setzt — PocketBase
erwartet den Token ohne `Bearer`-Präfix). Niemals ein Token/Passwort in Chat,
Leitstand oder Repo schreiben.

**Wichtig:** Dieser Schritt läuft vor dem Prüfskript und dem Generator (Schritt
6/7) — ein nachfolgender Stopp ändert nichts mehr an den hier geschriebenen
PocketBase-Werten zurück. Das ist in Ordnung, weil Patrick die Korrekturen im
Paket freigegeben hat, muss aber vollständig im Stopp-Bericht stehen (siehe
Abschnitt 7) — nichts selbst zurückdrehen.

## 4. Dateigrenze

Der Skill ändert **nur**:

- `rezepte.html`, `rezepte-en.html` — nie von Hand, nur über den Generator
- `rezept-*.html`, `rezept-*-en.html` — nie von Hand, nur über den Generator
- `rezept-*.jpg`, `rezept-*.png`, `rezept-*-og.png` — über `tools/rezept-bilder.py`
- `tools/rezepte-en.json`
- `tools/slug-map.json` — **nur neue Einträge anhängen**, bestehende nie ändern
  (sonst brechen Live-URLs)
- `tools/reihenfolge.json` — nur den neuen Slug ganz oben einsetzen (nicht
  anhängen)
- `sitemap.xml` — nie von Hand, nur über den Generator

`tools/pruefe-rezepte.py`, `tools/build-rezepte.py` und `tools/rezept-bilder.py`
werden nur **ausgeführt**, nie bearbeitet.

Alles andere (Wissen-Seiten, `index.html`, Vorlagen, übrige Dateien) gehört dem
Marketing-Agenten. Würde der Generator etwas außerhalb dieser Grenze ändern:
**vor dem Commit stoppen und Patrick fragen.**

## 5. Ablauf

```bash
# 1. Je Rezept-ID den aktuellen Stand lesen und gegen das Paket prüfen (Abschnitt 2)

# 2. PocketBase-Korrekturen schreiben (Abschnitt 3) — vor dem Generator-Lauf,
#    sonst backt build-rezepte.py die alten Werte in die Seite ein

# 3. ID + Slug in tools/slug-map.json eintragen (anhängen),
#    Slug in tools/reihenfolge.json ganz oben einsetzen (nicht anhängen) --
#    neue Rezepte stehen oben. Mehrere neue Rezepte aus einem Paket: alle an
#    den Anfang, in Paketreihenfolge (das zuerst genannte Rezept = Position 1),
#    bereits veröffentlichte Rezepte bleiben darunter in ihrer Reihenfolge.
#    -- erst danach kann der Teaserbild-Schritt das Rezept finden --

# 4. Teaserbilder, nur für die neu eingetragenen Slugs:
python3 tools/rezept-bilder.py <slug1> <slug2> ...
#    nutzt den n8n-Webhook "Rezept-Teaserbild". Nennt das Paket eigene Hinweise
#    zum Bild, die davon abweichen: Patrick fragen statt stillschweigend zu
#    übergehen.

# 5. Englische Fassung in tools/rezepte-en.json ergänzen: unter "rezepte" den
#    Slug mit "name" und "schritte", fehlende Zutaten/Einheiten/Tags/Allergene/
#    Kategorien in die jeweiligen Wörterbücher

# 6. Prüfskript über die freigegebenen Rezepte:
python3 tools/pruefe-rezepte.py --json
#    Befund für genau diese Rezept-IDs durchsehen (per rid in "befund"-Einträgen).
#    Jeder Treffer für eines der freigegebenen Rezepte → STOPP, kein Merge.

# 7. Generator:
python3 tools/build-rezepte.py --check     # Vorschau
python3 tools/build-rezepte.py             # schreibt die Seiten
#    Meldet er "OHNE ENGLISCHE FASSUNG" für eines der freigegebenen Rezepte:
#    STOPP, Übersetzung in tools/rezepte-en.json nachtragen.
#    Danach prüfen: stehen die ersten n Einträge in tools/reihenfolge.json
#    genau den n neu veröffentlichten Rezepten, in Paketreihenfolge? Wenn
#    nicht: STOPP, Patrick fragen.

# 8. Dateigrenze prüfen:
git status --short
git diff --stat
#    Jede Datei außerhalb der Liste aus Abschnitt 4 → STOPP, Patrick fragen.

# 9. Branch, Commit, Push, Pull Request öffnen.
#    Merge NUR mit Patricks Okay aus dem Paket (Entscheidung 11.12.2026) und nur
#    für genau die im Paket genannten Rezepte — es deckt nichts anderes.

# 10. Nach dem Deploy: jede neue Seite (DE + EN) und rezepte.html abrufen
curl -sSI https://ascensus.fit/rezept-<slug>.html | head -1      # 200
curl -sSI https://ascensus.fit/rezept-<slug>-en.html | head -1   # 200 (falls EN existiert)
#    Titel und Nährwerte/Portion gegen das Paket vergleichen.
#    rezepte.html und rezepte-en.html zeigen die neuen Rezepte als erste
#    Kacheln. Das Ergebnis steht im Schritt REZEPT-LAUNCH.
```

## 6. Stopp-Punkte (kein Merge, Meldung an Patrick, `claude_auftrag` bleibt gesetzt)

- Okay fehlt oder unklar, ein Teil des Pakets fehlt.
- Ein Alt-Wert stimmt nicht, ein Rezept ist schon veröffentlicht, eine ID ist
  unbekannt.
- Das Paket nennt einen Statuswert oder ein Feld, das nicht zum dokumentierten
  Schema passt (Abschnitt 3).
- `tools/pruefe-rezepte.py` meldet einen Fehler für eines der freigegebenen
  Rezepte.
- `tools/build-rezepte.py` meldet eine fehlende englische Fassung für eines
  der freigegebenen Rezepte.
- Die ersten Einträge in `tools/reihenfolge.json` sind nach dem Generator-Lauf
  nicht genau die neu veröffentlichten Rezepte in Paketreihenfolge.
- Eine Datei außerhalb der Dateigrenze (Abschnitt 4) wäre betroffen.
- Ein Befehl aus CLAUDE.md/`tools/README.md` schlägt fehl oder ein Zugang fehlt.

## 7. Ausgang (Leitstand)

Schritt im Projekt "Rezepte", als Antwort (`antwort_auf`) auf die
REZEPT-ÜBERGABE. Zählt das Projekt schon 28 Schritte: erst "FORTSETZUNG in
Rezepte 2" anlegen. Höchstens 5.000 Zeichen je Schritt, sonst Teile unter 4.500
Zeichen.

- **Erfolg** — Schritt "REZEPT-LAUNCH: <Datum>": neue Seiten (DE/EN, mit URL),
  Commit/PR-Link, geänderte PocketBase-Felder (Alt → Neu), Ergebnis des
  Prüfskripts, Ergebnis des Abrufs, betroffene `-en`-Seiten, offene Punkte.
  Danach `claude_auftrag` im Projekt "Rezepte" leeren, Projektstatus
  `in_arbeit`.
- **Stopp** — Schritt "REZEPT-LAUNCH GESTOPPT: <Datum>" mit Grund **und** einer
  vollständigen Liste von allem, was vor dem Stopp schon passiert ist, damit
  nichts halb erledigt unbemerkt liegen bleibt:
  - jedes bereits geschriebene PocketBase-Feld, mit Alt und Neu
  - Name des angelegten Branches, falls schon vorhanden
  - bereits erzeugte Teaserbilder (Dateinamen)
  - bereits gepushte Commits (Hash, Branch)
  Nichts davon wird vom Skill selbst zurückgedreht — das entscheidet Patrick.
  `claude_auftrag` bleibt gesetzt.

## 8. Rote Linien

- Nichts veröffentlichen, mergen oder löschen ohne Patricks Okay im Paket.
- Keine Rezepte erfinden, keine Nährwerte schätzen, keine Gesundheits- oder
  Abnehmversprechen.
- Keine Kundendaten, keine Gesundheitsdaten Dritter.
- Keine Schlüssel im Chat, Leitstand oder Repo.
