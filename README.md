# Silvia Bloom — sito web

Sito one-page statico (HTML, CSS e JavaScript senza dipendenze) per Silvia Sogos, doula a Brescia e online.

## Struttura

- `index.html`: tutte le sezioni del sito
- `privacy-policy.html`, `cookie-policy.html`: bozze legali da completare
- `assets/`: logo e fotografie in WebP
- `robots.txt`, `sitemap.xml`: SEO

## Prima della pubblicazione

- Confermare il dominio e aggiornare canonical, Open Graph, `sitemap.xml` e `robots.txt` (ora `www.silviabloom.it`).
- Collegare il modulo contatti a un servizio verificato impostando `FORM_ENDPOINT` in `index.html`.
- Inserire l'indirizzo reale nella sezione "Dove ricevo", se Silvia lo conferma.
- Sostituire il logo nella sezione "Chi sono" con una fotografia autentica di Silvia, quando disponibile.
- Completare i campi evidenziati nelle pagine Privacy e Cookie.
- Ospitare i font in locale (GDPR).

## Fotografie

Unsplash, licenza Unsplash (uso gratuito, anche commerciale). ID: 1585010873004, 1615766553246, 1510154221590, 1767611102585, 1604881988758.

## Deploy

Sito statico: nessun comando di build. Su Vercel usare il preset "Other" con la cartella principale come output.
