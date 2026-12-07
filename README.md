# Matières résiduelles Montréal — bilan massique

Tableau de bord des tonnes de matières résiduelles **générées** et
**collectées** dans chacun
des 33 arrondissements et villes liées de l'agglomération de Montréal, de 2012
à 2025, par catégorie. Pour les citoyen·nes, les élu·es et les journalistes
qui veulent comparer les territoires ou suivre l'évolution d'un arrondissement.

**En ligne :** [dechets.gabfortin.com](https://dechets.gabfortin.com)

## Contenu

| Section | Ce qu'elle montre |
|---|---|
| **En-tête** | Chiffres clés du Plateau-Mont-Royal pour la dernière année publiée, date des données |
| **Mesure** | Choix « Collectée » (9 catégories, par défaut) ou « Générée » (4 catégories) pour toute la page ; lien direct `?mesure=generee`. CRD & encombrants, Recyclables, Organiques et RDD cochés au chargement |
| **Catégories affichées** | Boutons qui affichent ou masquent une catégorie dans **tous** les graphiques |
| **Le Plateau-Mont-Royal** | Graphique en vedette (barres empilées par année) |
| **Tous les arrondissements et villes liées** | Un graphique par territoire, ordre alphabétique |
| **Sources et limites** | Source, colonnes utilisées, correspondance des catégories, limites |

Chaque graphique a sa version en tableau (« Voir les données en tableau »).

## Données

### Sources

| Source | Producteur, licence | Utilisée pour |
|---|---|---|
| [Matières résiduelles — bilan massique](https://donnees.montreal.ca/dataset/matieres-residuelles-bilan-massique) | Ville de Montréal, CC BY 4.0 | Tout le site. Fichier `matieres-residuelles-bilan-massique.csv` ; colonnes `annee`, `matiere`, `territoire`, `quantite_generee_donnees_agglo` (quantité générée) et `quantite_collectee_donnees_agglo` (quantité collectée), en tonnes |

### Mise à jour

**À la main**, quand la Ville publie un nouveau fichier (pas de robot : la
source change environ une fois par année) :

```bash
# 1. remplacer matieres-residuelles-bilan-massique.csv par la nouvelle version
python3 genTables.py          # régénère data/bilan-massique.json
python3 -m http.server 8000   # vérifier la page sur http://localhost:8000
```

Le script s'arrête avec une erreur, plutôt que de publier un chiffre faux, si
une quantité est illisible, si une nouvelle catégorie apparaît sans être
déclarée dans `MATIERES`, ou si deux variantes d'un même nom de territoire se
retrouvent la même année.

### Mises en garde

- **Deux mesures, jamais additionnées** (`MESURES` du script, novembre 2026) :
  quantité générée et quantité collectée, au choix pour toute la page. La
  quantité collectée est la seule publiée pour les ordures ménagères et les
  CRD éliminés (tonnes envoyées à l'élimination), les textiles, les
  électroniques et les RDD et PE. Ses « 0 » (textiles, électroniques) sont
  gardés tels quels ; les tonnes des écocentres (territoire agrégé exclu) ne
  sont réparties nulle part. Taux de récupération et données CMM : non
  affichés.
- **« NA » dans la source** = aucune valeur : rien dans le graphique, « — »
  dans le tableau. Les RDD ne sont publiés par territoire que de 2012 à 2019 ;
  cinq catégories n'ont aucune quantité générée par territoire et
  n'apparaissent qu'en quantité collectée. La liste est calculée par le script
  (`mesures.<mesure>.sans_donnees`) et affichée dans la page.
- **Territoires agrégés exclus** (`EXCLUDED`) : Agglomération de Montréal,
  Ville de Montréal, Écocentres, Écocentres et collectes itinérantes.
- **Noms harmonisés** (`NAME_MAP`) : la source écrit certains noms de deux
  façons selon l'année (« Rosemont - La Petite-Patrie » /
  « Rosemont–La Petite-Patrie »).
- **Séparateur de milliers** : en 2024, la source écrit les milliers avec une
  espace insécable (« 15 523 »). Avant novembre 2026, le script ne retirait
  que les espaces ordinaires et ces 84 valeurs étaient affichées à 0
  (recyclables, organiques et CRD de 2024). Corrigé dans `parse_quantity()`.
- **Version de juin 2026** (ajoute 2025) : le fichier commence par un BOM
  (lu en `utf-8-sig`). Les quantités générées de 2012 à 2024 n'ont pas changé
  ; seules des colonnes non affichées ont été retouchées (ratios arrondis,
  quantités collectées). En 2025, la quantité collectée s'écrit avec une
  virgule pour les milliers (« 8,916 », vérifié : même ordre de grandeur que
  les 9 388 t de 2024) ; `parse_quantity()` n'accepte une virgule que dans
  cette forme et s'arrête sinon. Le taux s'écrit en fraction (« 0.67 ») :
  colonne non affichée.
- **Échelle propre à chaque graphique** : comparer les tonnes, pas la hauteur
  des barres.
- Initiative indépendante : ni produite ni approuvée par la Ville de Montréal.

## Utilisation locale

```bash
python3 -m http.server 8000   # http://localhost:8000
```

Un serveur est nécessaire : la page charge `data/bilan-massique.json` par
requête réseau.

## Architecture

```
matieres-residuelles-bilan-massique.csv → genTables.py (stdlib) → data/bilan-massique.json → index.html + css/ + js/ (statiques)
```

`data/bilan-massique.json` est le seul fichier régénéré : la page se modifie
sans relancer le script.

| Fichier | Rôle |
|---|---|
| `index.html` | Page (statique) |
| `confidentialite.html` | Politique de confidentialité |
| `genTables.py` | Agrégation (Python, bibliothèque standard seulement) |
| `matieres-residuelles-bilan-massique.csv` | Source (Ville de Montréal) |
| `data/bilan-massique.json` | Généré par `genTables.py` : ne pas modifier à la main |
| `css/style-d.css` | Base commune du style D (copie de `outils/communs/style-d.css`, ne pas modifier ici) |
| `css/style.css` | Propre au site : palette des catégories (`--mat-*`), barre des catégories, grilles |
| `css/hybride.css` | Habillage du style D (copié d'artm-data) et blocs communs |
| `js/chargement.js`, `css/chargement.css` | Animation d'attente : base commune (copie de `outils/communs/`) |
| `css/chargement-bac.css` | Scène d'attente : bac de tri qui se remplit |
| `js/style-d.js` | Utilitaires communs du style D (copie de `outils/communs/style-d.js`) |
| `js/main.js` | Graphiques Chart.js, filtres, tableaux |
| `js/apropos.js`, `js/titre-barre.js` | Composants communs (bouton « i », titre dans la barre) |
| `img/gabriel-fortin.jpg`, `img/apercu.jpg` | Photo de la barre du haut, aperçu de partage (1200 × 630) |
| `favicon.svg`, `favicon.png`, `apple-touch-icon.png` | Icônes du site (bac de tri par couches), dessinées par `~/Developer/outils/icones/icones_sites.py` |

Style D de [DESIGN-PAGES.md](../DESIGN-PAGES.md) (référence : artm-data).
Mode sombre selon l'appareil ; les graphiques lisent leurs couleurs dans les
variables CSS et se redessinent au changement de thème et à l'impression.
Composants communs : `.communs.json`.

### Catégories et couleurs

Définies une seule fois : clé et libellé dans `MATIERES` (`genTables.py`),
couleur dans `css/style.css` (jetons `--mat-*`).

| Catégorie | Jeton | Couleur |
|---|---|---|
| CRD & encombrants | `--mat-crd` | `#f97316` |
| Recyclables | `--mat-recyclables` | `#3b82f6` |
| Organiques | `--mat-organiques` | `#22c55e` |
| RDD | `--mat-rdd` | `#a855f7` |
| Ordures ménagères | `--mat-ordures` | `#ef4444` |

## Publication

GitHub Pages, branche `main`, domaine dans `CNAME`. Version x.y.z et `?v=`
écrits par le hook de commit (`version.txt`, `.version.json`).

## Confidentialité

Aucun cookie, aucun stockage local.

| Quand | Ce qui est envoyé | À qui |
|---|---|---|
| Chaque visite | Page, site d'origine, appareil, pays | GoatCounter (mesure d'audience anonyme) |
| Chaque visite | Requêtes ordinaires du navigateur | GitHub Pages (Chart.js et la police Inter sont hébergés avec le site) |

Détails : [confidentialite.html](confidentialite.html), à mettre à jour (avec
sa date) si un service externe est ajouté.

## Crédits

- [Chart.js](https://www.chartjs.org) 4.4.4 (MIT), hébergé dans `vendor/chartjs/` (modèle commun `outils/communs/chartjs/`)
- Police [Inter](https://rsms.me/inter/) (SIL OFL 1.1), hébergée dans `fonts/` (modèle commun `outils/communs/polices/`)
- Données © Ville de Montréal (CC BY 4.0)

Repères dans le code : [`CODE.md`](CODE.md) (le code publié n'a pas de commentaires ; les fichiers communs sont expliqués dans `outils/communs/CODE.md`).

## Auteur

Développé par [Gabriel Fortin](https://gabfortin.com), via qui passer pour
toute question.
