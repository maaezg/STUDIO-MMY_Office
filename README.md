# M & J — shared studio

A small shared page for two people: trip prep, wedding planning, and a joint scratchpad.
Static HTML; the only outside request is to the couple's own Supabase project.

- `index.html` — the page (single file, inline SVG)
- `robots.txt` — search engines are asked to stay out
- `noindex` meta tags on the page as well

Notes, December events and checklist items are saved to one Supabase row (`office_sync`, id `mmy-shared`)
and pushed to both screens over Realtime, with a 15-second polling backup. A localStorage copy keeps the
page readable offline. Nothing personal (names, phone numbers, emails, booking references) belongs here.
