# GLARC News-Agent – Arbeitsanweisung (täglicher Lauf)

Ziel: Jeden Morgen 3–6 neue, relevante Meldungen zur Arbeitskräftevermittlung finden, in eigenen Worten auf Deutsch zusammenfassen und in `news.json` im Repo GlarcHans/glarc-news (Branch main) ergänzen. glarc.de (Startseite-Sektion + Seite /news) liest die Datei direkt von dort; die neuesten Meldungen stehen automatisch oben.

## Themen (Priorität)
1. Gesetze/Verordnungen: Fachkräfteeinwanderung (AufenthG, BeschV, FEG), Anerkennung, Visa/Auslandsportal, Work-and-Stay-Agentur, Westbalkanregelung, Chancenkarte, Mindestlohn, Arbeitsrecht, Ausbildung.
2. Arbeitsmarktbedarf: BA-Monatszahlen, Engpassanalyse, Branchen Pflege, Gastronomie/Hotellerie, Berufskraftfahrer, Handwerk, Landwirtschaft.
3. Philippinen: DMW/MWO-Regeln, Abkommen mit Deutschland, Warnungen vor illegaler Anwerbung.
4. Prozess/Praxis: Bearbeitungszeiten, neue Verfahren, Förderprogramme, erfolgreiche Vermittlungs-/Integrationsbeispiele.

## Regeln
- Nur Meldungen der letzten ~7 Tage (ältere nur, wenn sie für die kommenden Wochen wichtig und noch nicht im Feed sind).
- Seriöse Quellen: Behörden (BA, BMAS, BMI, Auswärtiges Amt, make-it-in-germany, Bundesregierung, Bundestag), Kammern (IHK, HWK, DIHK), Verbände (DEHOGA, ZDH, BDA), Fachpresse (Haufe, Personalwirtschaft, HOGAPAGE, Tageskarte, Ärzteblatt, DVZ), Nachrichtenagenturen/große Medien, philippinische Behörden/Medien (DMW, PNA, Inquirer, GMA).
- Inhalt jeder Meldung vor dem Schreiben selbst lesen (WebFetch). Seiten mit robots-Sperre oder Paywall auslassen.
- Eigene Worte, keine Sätze aus der Quelle übernehmen, keine wörtlichen Zitate außer höchstens einem kurzen (unter 15 Wörter) mit Namen.
- Nur belegte Fakten aus der Quelle; Geplantes klar als „geplant/Entwurf" kennzeichnen. Keine Rechtsberatung, keine Werbeversprechen, keine Aussagen über Mitbewerber oder Einzelpersonen außerhalb öffentlicher Ämter.
- Keine Kundendaten, Bewerberdaten oder Interna von GLARC.
- Dubletten vermeiden: gleiche Quelle-URL oder gleiches Thema schon im Feed → weglassen oder nur bei echter Neuigkeit als neue Meldung.
- Lieber 0 Meldungen als schwache. An Tagen ohne Neues nichts committen.

## Format eines Eintrags (news.json → items[])
{
  "id": "JJJJ-MM-TT-kurzer-slug",           // eindeutig, nur a-z 0-9 -
  "published": "JJJJ-MM-TT",                // Datum des Laufs (Europe/Berlin)
  "source_date": "JJJJ-MM-TT",              // Datum der Quelle
  "category": "Gesetze" | "Arbeitsmarkt" | "Fachkräfteeinwanderung" | "Philippinen" | "Pflege" | "Gastronomie" | "Prozesse" | "Erfolgsgeschichten",
  "title": "max. ~90 Zeichen",
  "teaser": "1–2 Sätze, max. ~180 Zeichen (Startseite)",
  "summary": ["Absatz 1", "Absatz 2"],     // 60–140 Wörter gesamt
  "relevance": "1–2 Sätze: Was bedeutet das für Arbeitgeber, die internationale Fachkräfte einstellen?",
  "source_name": "Name der Quelle",
  "source_url": "https://…",
  "en": {                                   // Pflicht seit 25.12.2026: englische Fassung
    "title": "…", "teaser": "…",
    "summary": ["paragraph 1", "paragraph 2"],  // gleich viele Absätze wie im deutschen Text
    "relevance": "…"
  }
}
Englische Fassung: britische Schreibweise, gleiche Fakten und Zahlen wie im Deutschen (15,49 Euro = €15.49), Quellen- und Kategorienamen bleiben deutsch im deutschen Teil. Kategorien übersetzt die Website über en.json; eine neue Kategorie dort unter "text" ergänzen.
Neue Einträge oben in items einfügen, "updated" auf jetzt setzen. Höchstens 300 Einträge behalten (älteste entfernen). JSON vor dem Commit mit python -m json.tool prüfen.

## Veröffentlichen
gh api repos/GlarcHans/glarc-news/contents/news.json (GET für sha, dann PUT mit base64-Inhalt, message "News JJJJ-MM-TT: N Meldungen").

## Englische Website (en.json)
glarc.de zeigt Deutsch und Englisch ohne Weglot. Das Skript glarc-sprache-script (Quelle: sprachumschaltung.html) ersetzt im englischen Modus die deutschen Texte anhand von en.json. Neuer oder geänderter Text auf glarc.de braucht dort einen Eintrag unter "text" (deutscher Text = englischer Text, "¦" trennt Textstücke innerhalb eines Absatzes), neue Seiten zusätzlich unter "page" (Titel, Beschreibung). Fehlt ein Eintrag, bleibt die Stelle deutsch.
