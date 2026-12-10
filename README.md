# Glow

Site en ligne : https://glow-collyre.github.io/Glow/

Site statique : calcul de la quantité de chlorure de benzalkonium (BAK) apportée par une ordonnance de collyres antiglaucomateux, et alternatives sans conservateur.

## Contenu

- `index.html` : la page entière (HTML, CSS et JavaScript), routage par ancres (`#...`), sans serveur ni base de données.
- `img/` : illustrations et figures (WebP).
- `ocr/` : lecture des ordonnances photographiées, entièrement sur l'appareil (Tesseract.js et modèle français) ; rien n'est envoyé.
- `fonts/` : polices IBM Plex Sans et IBM Plex Mono, hébergées avec le site (aucun appel à Google Fonts).

## Mise en ligne

Aucune étape de construction : le dossier se publie tel quel sur n'importe quel hébergeur de sites statiques (Cloudflare Pages, GitHub Pages, Netlify). Avec un dépôt Git relié à l'hébergeur, chaque modification poussée sur `main` est mise en ligne automatiquement ; une autre branche donne un lien d'aperçu (Cloudflare Pages, Netlify).

## Licences des éléments tiers

- Tesseract.js : licence Apache 2.0 (`ocr/LICENSE-tesseract.js.txt`).
- IBM Plex : SIL Open Font License 1.1 (`fonts/OFL.txt`).
- Figures d'histologie : Ali et al., Folia Morphol 2022 (© Via Medica), sous licence CC BY-NC-ND 4.0 : reproduites sans modification, usage non commercial, crédits affichés sous les figures.
