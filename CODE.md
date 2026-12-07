# Repères dans le code

Le code publié (HTML, CSS, JS, SVG) n'a pas de commentaires : tout ce qui est
servi se lit dans le code source (règle du 5 décembre 2026, voir
`~/Developer/CLAUDE.md`). Les explications qui étaient en commentaires sont
ici, par fichier ; chacune est rattachée à la ligne de code qu'elle précédait
(entre accents graves). Les fichiers communs sont expliqués dans
`outils/communs/CODE.md`.

## `css/chargement-bac.css`

- `.ch-bac .ch-scene { border-radius: 28px; }` : Scène d’attente « bac de tri » (base : css/chargement.css, modèle outils/communs/) Des déchets aux couleurs des catégories (--mat-*) tombent et rebondissent dans le bac, qui se remplit par couches ; le couvercle s'ouvre et claque.

## `css/hybride.css`

- Style « dashboard détaillé » (hybride), copié d ancien style sobre d Inter, fond uni, plus de pastille devant les titres de section.Chargé APRÈS style.css (qui porte la mise en page et les couleurs de séries). --surface-1 reste OPAQUE : fond des infobulles des graphiques. Mode sombre : suit l'appareil uniquement (pas de bouton de thème).
- `canvas { font-variant-numeric: tabular-nums; }` : Propre à dechets-montreal (après le bloc commun)
- `.toggle-btn {` : Boutons des catégories : pilules comme .table-toggle, teintés par --cat-color
- `.filter-bar {` : Barre des catégories en verre léger, comme la barre du haut
- `:root {` : Couleurs du bouton « i » et de la modale « À propos » (bloc commun ci-dessous)
- `.site-header .brand, .site-header .topbar-droite { flex: 1 1 0; }` : Barre en trois zones, comme compteurvelo.com : marque à gauche, menu centré, groupe « Faire un don » + « i » + photo collé à droite (8 px entre chacun). Les deux côtés prennent la même largeur pour que le menu reste au centre.
- `footer.site-footer p { margin: 0; }` : Bas de page en trois lignes : données, indépendance, signature et version (DESIGN-PAGES.md)

## `css/style.css`

- `--mat-crd: #f97316;            /* CRD & encombrants — orange */` : Matières résiduelles Montréal — feuille de style Style D « dashboard détaillé » (hybride) : seulement ce qui est propre au site. La base commune est dans css/style-d.css (modèle outils/communs/style-d.css), chargée avant ; l origine du projet)
- `--mat-crd: #f97316;` : CRD & encombrants — orange
- `--mat-recyclables: #4f8ff7;` : un peu éclairci : contraste sur fond sombre
- `:root:not(.print-light):where([data-theme="dark"]) {` : Thème sombre forcé (<html data-theme= >), mêmes règles que ci-dessus.
- `--mat-recyclables: #4f8ff7;` : un peu éclairci : contraste sur fond sombre
- `Collante sous l'en-tête sur grand écran ; sur mobile, elle défile avec` : Spécifique au bilan massique
- `.toggle-btn::before {` : Barre des catégories : agit sur tous les graphiques de la page. Collante sous l état ne repose pas sur la couleur seule
- `.segment-mesure { display: inline-flex; border: 1px solid var(--border` : Sélecteur de mesure (générée / collectée) : deux boutons collés, celui choisi plein
- `.boroughs-grid {` : Grille des arrondissements

## `js/main.js`

- `const tonnes = (n) => ${fr(n)} t;` : Matières résiduelles Montréal — lit data/bilan-massique.json (produit par genTables.py) et dessine un graphique par territoire. Utilitaires communs (minus, fr, fetchJSON, cssVar, el, initNavEnhancements) dans js/style-d.js (modèle outils/communs/style-d.js), chargé avant.
- `function frList(items) {` : « 2012 à 2019 », « Agglomération de Montréal, Ville de Montréal et Écocentres »
- `const darkQuery = window.matchMedia("(prefers-color-scheme: dark)");` : Le thème suit l'appareil, sans bouton : les graphiques lisent leurs
- `const darkQuery = window.matchMedia("(prefers-color-scheme: dark)");` : couleurs dans le CSS et sont redessinés si l'appareil change de thème.
- `window.addEventListener("beforeprint", () => {` : Impression : toujours en clair (papier blanc), tableaux construits et dépliés.
- `let mesure = "collectee";` : clé de DATA.mesures affichée (« generee » ou « collectee »)
- `const visible = new Set();` : clés des catégories affichées
- `const MOT = { generee: "générées", collectee: "collectées" };` : « générées » / « collectées » : la mesure dans les phrases
- `function latestVisible(t) {` : Dernière année où au moins une catégorie affichée a une valeur
- `function renderMesures() {` : Sélecteur de mesure (générée / collectée) : jamais les deux dans un même graphique
- `if (n >= 4) break;` : les quatre premières catégories (CRD, puis par volume)
- `if (i < 0 || annees[i] !== annees.at(-1)) continue;` : seulement les catégories publiées la dernière année
- `function renderTextesMesure() {` : Textes qui dépendent de la mesure
- `const list = document.getElementById("categories-list");` : Toutes les catégories de la source (union des deux mesures)
- `const gardees = [...visible].filter((c) => M.matieres.some((m) => m.cl` : Garde les catégories affichées qui existent dans cette mesure ; sinon celles par défaut
- `card.wrap.textContent = "";` : tableau refait à la demande
- `const SCENE_BAC = '<span class="b-objet b-o1"></span><span class="b-ob` : Animation d'attente (base commune js/chargement.js, scène css/chargement-bac.css) : des déchets aux couleurs des catégories tombent dans le bac de tri.

## Repris tels quels

Commentaires qui décrivent une structure de données, schémas en texte et code mis en commentaire : retirés des fichiers publiés, repris ici mot pour mot.

`js/main.js`, avant `const cards = [];` :

```
{ nom, chart, sub, wrap, toggle, titre, canvas, build }
```
