# Werbe-Kit: Praxis-Websites über bezahlte Ads verkaufen

> Diese Datei ist startklar. Claude kann die Kampagne nicht selbst aktivieren
> (das ist euer echtes Geld und euer Werbekonto) — aber hier ist alles, was ihr
> zum Launch braucht: Texte, Zielgruppen, Budget-Logik und die Funnel-Mathematik.
> Ihr drückt „Aktivieren", ich liefere die Websites.

## Das Funnel-Bild (so fließt Geld)

```
Bezahlte Ad  →  Landingpage (index.html)  →  Formular: Strategiegespräch
   (Google/Meta)        (Lead-Capture)              ↓
                                            Anruf/Call (ihr verkauft)
                                                     ↓
                                         Auftrag €4.900  →  Claude baut in 7 Tagen
                                                     ↓
                                      optional €290/Mt Betreuung (MRR stapelt)
```

## Die Mathematik bis 10k (ehrlich gerechnet)

Annahmen sind **Faustwerte** — die echten Zahlen liefert euch die erste Woche Ads.

| Größe | Vorsichtige Annahme |
|---|---|
| Kosten pro Lead (Formular) | 30–80 € |
| Lead → Strategiegespräch | ~50 % |
| Gespräch → Auftrag | ~25–35 % |
| ⇒ Kosten pro Auftrag (CAC) | ~300–900 € |
| Auftragswert | 4.900 € (+ optional 290 €/Mt) |

**Ziel €10.000/Monat:** ~2 Aufträge/Monat aus Projekten allein. Bei o. g. Quoten
sind dafür grob **10–20 Strategiegespräche** und ein Ad-Budget von **~1.000–2.500 €**
nötig. Jede Betreuung à 290 € baut zusätzlich planbaren MRR auf — nach ~35 aktiven
Betreuungskunden trägt allein die Betreuung die 10k, unabhängig vom Projektgeschäft.

> Realistische Erwartung: Monat 1 ist Lernen (CAC messen, Texte optimieren).
> Ab Monat 2–3 ist das System auf Kurs, wenn die Quoten halten. Kein 7-Tage-Wunder,
> aber ein belastbarer Pfad.

## Google Search (höchste Kaufabsicht — hier zuerst starten)

**Kampagnentyp:** Search · Standorte AT (+ DE optional) · Sprache Deutsch
**Tagesbudget Start:** 30–50 € · Gebotsstrategie: „Conversions maximieren" erst nach
den ersten ~15 Conversions; davor „Klicks maximieren" mit Klick-Limit.

**Keywords (Phrase/Exact):**
- „website arztpraxis", „homepage zahnarzt", „webdesign arztpraxis"
- „website für ärzte", „praxis website erstellen", „zahnarzt homepage erstellen"
- „webdesign zahnarztpraxis [stadt]", „website ästhetik klinik"
- Auszuschließen (negativ): „kostenlos", „job", „vorlage", „selbst erstellen", „praktikum"

**Responsive Search Ad — Überschriften (15, je ≤30 Zeichen):**
1. Praxis-Website in 7 Tagen
2. Mehr Patienten-Anfragen
3. Website für Ärzte & Kliniken
4. Festpreis, keine Stunden
5. Zahnarzt-Website vom Profi
6. Fertig in einer Woche
7. Conversion statt Visitenkarte
8. Design-Garantie inklusive
9. Mobil, schnell, Google-fit
10. Kostenloses Strategiegespräch
11. Spezialist für Praxen
12. Mehr Termine, weniger Aufwand
13. Ästhetik- & Zahnkliniken
14. DSGVO-konform & fertig
15. Ihre Praxis online überzeugend

**Beschreibungen (4, je ≤90 Zeichen):**
1. Conversion-Website für Ihre Praxis. Festpreis, in 7 Tagen live. Jetzt Gespräch sichern.
2. Mehr Terminanfragen statt veralteter Website. Spezialisiert auf Ärzte & Kliniken.
3. Wir schreiben Texte, bauen Design & Technik. Sie behandeln Patienten. Design-Garantie.
4. Kostenloses 30-Min-Strategiegespräch. Unverbindlich. Antwort in einem Werktag.

## Meta (Facebook/Instagram — für Reichweite & Retargeting)

**Zielgruppe:** Standort AT/DE · Detailliertes Targeting: Interessen „Praxismanagement",
„Zahnmedizin", „Ästhetische Medizin" + berufliche Titel (Arzt, Zahnarzt, Praxisinhaber).
Plus **Retargeting** der Landingpage-Besucher (Pixel nötig).

**Primärtext (Variante A):**
> Ihre Patienten googeln Sie — bevor sie anrufen. Wenn Ihre Website dann veraltet
> wirkt, ist der nächste Arzt einen Klick entfernt. Wir bauen Praxis-Websites, die
> Vertrauen schaffen und Termine bringen — in 7 Tagen, zum Festpreis.
> 👉 Kostenloses Strategiegespräch sichern.

**Primärtext (Variante B, kürzer):**
> Neue Website für Ihre Praxis — fertig in einer Woche, Festpreis, mehr Anfragen.
> Spezialisiert auf Ärzte, Zahn- & Ästhetikkliniken. Jetzt unverbindlich anfragen.

**Überschrift:** Praxis-Website in 7 Tagen · **Button:** „Mehr dazu" → Landingpage.
**Creative:** Vorher/Nachher-Mockup oder eine der Demo-Seiten als Screen-Video.

## Tracking-Setup (Pflicht vor dem ersten Euro)

Die Landingpage feuert bereits Events in `dataLayer`/`gtag`:
`generate_lead` (Formular), `cta_hero`, `cta_final`, `demo_zahnarzt`, `demo_aesthetik` u. a.
Ihr müsst nur noch:
1. **GA4** + **Google-Ads-Tag** über den Google Tag Manager einbinden (1 Snippet im `<head>`).
2. **Meta-Pixel** einbinden für Retargeting.
3. `generate_lead` in Google Ads & Meta als **Conversion** definieren.
Dann seht ihr ab Tag 1 den echten Cost-per-Lead — die einzige Zahl, die zählt.

## Reihenfolge zum Launch
1. Landingpage live schalten (Netlify) + eigene Domain.
2. Tracking einbinden (Punkt oben).
3. Google Search starten, kleines Budget, 5–7 Tage messen.
4. CAC prüfen → skalieren oder Texte/Keywords nachschärfen.
5. Meta-Retargeting dazuschalten, sobald Traffic da ist.
