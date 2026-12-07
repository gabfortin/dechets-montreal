# Repères dans le code

Le code (pages et scripts) n'a pas de commentaires : tout ce qui est servi se
lit dans le code source, et le dépôt est public (règle du 5 décembre 2026, voir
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
- `const darkQuery = window.matchMedia("(prefers-color-scheme: dark)");` : Le thème suit l'appareil, sans bouton : les graphiques lisent leurs couleurs dans le CSS et sont redessinés si l'appareil change de thème.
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

# Scripts, tests et automatisation

Ancien texte d'en-tête de chaque fichier, puis les repères rattachés à une fonction
ou à une ligne de code.

## `genTables.py`

```text
Génère data/bilan-massique.json à partir du CSV de la Ville de Montréal.

La page (index.html + css/ + js/) est statique : elle lit ce fichier JSON.
Relancer ce script seulement quand le CSV change.

    python3 genTables.py

Bibliothèque standard seulement.
```

- `MESURES = {` : Deux mesures, jamais additionnées entre elles : la page passe de l'une à l'autre. Clé → (colonne de la source, libellé, zéros gardés ?). La quantité collectée est la seule publiée pour cinq catégories (ordures ménagères et CRD éliminés, textiles, électroniques, RDD et PE) ; ses « 0 » sont gardés tels quels.
- `EXCLUDED = {` : Territoires agrégés (pas des arrondissements ni des villes liées) : exclus
- `NAME_MAP = {` : Le CSV écrit certains noms de deux façons selon l'année (trait d'union entouré d'espaces ou tiret demi-cadratin, « (Le) » à la fin) : on harmonise.
- `DEFAULT_VISIBLE = {"crd", "recyclables", "organiques", "rdd"}` : Catégories cochées au chargement (clés courtes) ; les autres sont décochées
- `MATIERES = {` : Nom dans la source → clé courte, libellé affiché et jeton de couleur CSS (couleurs définies dans css/style.css, section « Catégories »).
- `parse_quantity()` : Retourne la quantité en tonnes, ou None si la source n'en publie pas (« NA »). En 2024, la source écrit les milliers avec une espace insécable (« 15 523 ») : on retire tous les types d'espaces, sinon la valeur serait perdue. En 2025, la quantité collectée les écrit avec une virgule (« 8,916 ») : une virgule n'est acceptée que dans cette forme (groupes de trois chiffres), pour ne jamais prendre une décimale pour des milliers.
- `data = defaultdict(lambda: defaultdict(lambda: defaultdict(float)))` : data[territoire][annee][matiere] = quantité
- `matieres_csv = set()` : toutes les catégories présentes, avec ou sans quantité
- `with open(CSV_FILE, newline="", encoding="utf-8-sig") as f:` : utf-8-sig : la version de juin 2026 commence par un BOM (sans lui, la colonne « annee » serait mal nommée)
- `doublons = [k for k, n in seen.items() if n > 1]` : Garde-fou : deux variantes d'un même nom la même année seraient additionnées
- `matieres = sorted(matieres_seen, key=lambda m: (` : CRD & encombrants en premier, puis par volume total décroissant
- `"sans_donnees": [{"libelle": MATIERES[m][1], "nom_source": m} for m in` : catégories de la source sans aucune valeur de cette mesure par territoire
- `"territoires": [` : null = aucune valeur publiée cette année-là (« NA » dans la source)
