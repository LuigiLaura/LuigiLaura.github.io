# Nuovo sito statico luigilaura.com

Copia statica in HTML del sito WordPress, con nuova grafica. Nessun CMS, nessun cookie, nessuna risorsa di terze parti (i font sono inclusi).

## Struttura
- `index.html` e cartelle (`ricerca/`, `olimpiadi-di-informatica/`, ...): pagine italiane
- `en/`: pagine inglesi
- `assets/`: CSS, JavaScript (solo il menu mobile), font e immagini
- `CNAME`: dominio personalizzato per GitHub Pages (`luigilaura.com`)
- `en/luigi-laura/` e `en/privacy-policy-2/`: redirect dai vecchi indirizzi
- `sitemap.xml`, `robots.txt`, `404.html`

Gli indirizzi delle pagine sono gli stessi del sito WordPress, così i link esistenti continuano a funzionare.

## Pubblicazione su GitHub Pages
1. Crea un repository (es. `luigilaura.com`) e carica il contenuto di questa cartella nella radice del branch `main`.
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, cartella `/ (root)`.
3. Nel pannello DNS del dominio (oggi su GreenGeeks) punta `luigilaura.com` ai record A di GitHub Pages
   (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153) e `www` con un CNAME verso `<utente>.github.io`.
4. Quando il dominio risulta verificato, attiva "Enforce HTTPS".

## Rigenerare il sito
Lo script `_build/build.py` rigenera tutto dall'export JSON di WordPress (`_build/src/pages.json`) e dalle immagini originali.
