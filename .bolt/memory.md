# Project memory

## Product intent & audience

- Site: One-page German-language website for Melanie Eberhard, Coachin/Wirtschaftsmediatorin aus Köln (Coaching · Mediation · Führungsentwicklung).
- Dual audience: B2B (Unternehmen, Behörden, Mittelstand) und B2C (Einzelpersonen, Führungskräfte).
- User goal this turn: reproduce the site's *content* elsewhere via a reusable prompt — layout/design may vary, content (texts, offerings, testimonials, credentials, client list) must be complete and portable.
- Key page sections (fixed order): sticky Nav, Hero, Über mich, Stärken (6 cards), Angebote (6 cards, expandable, B2B/B2C tags), Kunden & Zahlen (animated counters + client logos/marquee), Testimonials (5, anonymized), Philosophie (voice work focus), Kontakt (form + slot booking), Footer.

## Brand personality & voice

- Warm, klar, wertschätzend, "sensible Konfrontation"; ganzheitlich (Kopf, Körper, Stimme, Meditation).
- Tone: professionell aber menschlich; Deutsch, Du/Sie-Mischung eher Sie-orientiert im B2B, angebotsbezogen direkt.
- Signature themes: "Klar in die Führung. Stimmig im Leben.", "Die Stimme als Kompass innerer Stimmigkeit", recurring quote „Wer keinen Mut hat zum Träumen, hat keine Kraft zum Kämpfen."

## Visual design & UX direction

- Ästhetik: ruhiges, hochwertiges Coaching-Studio-Feeling — Salbeigrün, Creme, Sand, dezente Gold-Akzente; keine aggressiven Farben, kein purpur/blau.
- Typografie: elegante Serifenschrift für Headlines, saubere Sans-Serif für Body; großzügiger Whitespace, weiche Verläufe/Schatten, runde Buttons.
- Interaktionen: smooth scroll, Scroll-Einblend-Animationen, hochzählende Statistiken (20+ Jahre, 500+ Teamleiter, 200+ Mediatoren, 50+ Organisationen), aufklappbare Angebotskarten, Termin-Slot-Buchung mit Bestätigung.
- Bilder: echte Stockfotos (erfahrene Frau als Porträt, ruhige Natur-/Stimmungsbilder); Kontaktbereich dunkel abgesetzt.

## Decisions, constraints & rationale

- Prompt zur Reproduktion erstellt, der alle Inhalte vollständig beschreibt, Layout aber frei lässt — Nutzer will Inhalt, nicht das exakte Fablo-Layout, woanders wiederverwenden.
- Tech: vite-react template (JSX, Tailwind, lucide-react, `@/` alias); keine zusätzlichen UI-/Icon-Pakete ohne Notwendigkeit (siehe `.bolt/prompt`).
- Testimonials bewusst anonymisiert (Initialen + Rolle + Branche).
- Kundenliste enthält reale Institutionen (u. a. Deutsche Bundesbank, Boehringer-Ingelheim, Roland Berger); Kontaktdaten/URLs wurden von der bestehenden Seite übernommen — Nutzer wurde darauf hingewiesen, diese vor Weiterverwendung anzupassen.
- Keine echten Zugangsdaten/Tokens im Projekt; Kontakt per E-Mail/Telefon/LinkedIn-Angaben im Footer/Kontaktbereich.

## Open questions & assumptions

- Unklar, ob E-Mail-Adressen, Zitat und reale Kundennamen in der neuen Version übernommen oder geändert werden sollen (Nutzer soll vor Nutzung anpassen).
- Annahme: Buchungs-Slots sind exemplarisch/Platzhalter ohne echte Kalenderanbindung.
- Annahme: Kontaktformular zeigt nur Validierung + Dankeschön-Meldung, kein echtes Backend.
- Offen, ob der Prompt in englischer oder deutscher Sprache für andere Tools optimal ist (aktuell deutsch gehalten).