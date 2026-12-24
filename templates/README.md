# خزانة الفلاير — bibliothèque de gabarits flyer A5

Source unique des gabarits du générateur de flyers (`index.html` de casa-prospects).
Chaque fiche de la page prend un gabarit ici au lieu d'être dessinée de zéro.

## Ce qu'il y a dedans

| Fichier | Contenu |
| --- | --- |
| `index.json` | le manifeste : les 12 gabarits, les polices, les sources et leurs licences, les sources refusées et pourquoi |
| `palettes.json` | 6 palettes (or, cuivre, champagne, zellige, indigo, ivoire) |
| `patterns.json` | 4 fonds paramétriques (zellige 8, moucharabieh, rayons art déco, trame de points) |
| `icons.json` | 21 pictogrammes en tracés SVG 24×24 (Lucide ISC + Tabler MIT) |
| `fonts.json` (dans `index.json`) | 4 familles Google Fonts sous OFL 1.1 |
| `LICENSES/` | le texte de chaque licence utilisée |
| `previews/` | une vignette JPEG par gabarit (générée depuis le code) |

## Comment le générateur s'en sert

1. `index.html` fait `fetch('templates/index.json')` (+ `icons`, `palettes`, `patterns`) au chargement.
2. Pour chaque fiche : `profileFor(row).key` donne le sous-type (coiffure, cabinet, diagnostic…), on garde les gabarits dont `goodFor` contient cette clé, et l'ordinal de la fiche parmi les fiches du même sous-type choisit lequel. Deux fiches du même métier ne tombent donc pas sur le même gabarit.
3. Le gabarit impose : composition (`layout` A–F), palette, fond, serif, sans.
4. Si `templates/` manque ou si le JSON est illisible, le générateur retombe silencieusement sur ses compositions internes A–D : la page ne casse pas.

Tester un gabarit seul : `index.html?tpl=salon-or` (idem depuis `khozna.html`).

## Règles de provenance

- **Compositions, palettes, fonds : travail propre (own work).** Aucune restriction, aucune attribution.
- **Icônes : Lucide (ISC) + Tabler (MIT).** Usage commercial et redistribution autorisés ; le texte de licence reste dans `LICENSES/`.
- **Polices : Google Fonts, SIL OFL 1.1.** Usage commercial et intégration libres ; le texte OFL de chaque famille est dans `LICENSES/`.
- **Rien d'autre.** Pas de Canva, Freepik/Magnific, Pixabay, Vecteezy, template.net : leurs licences interdisent de constituer une bibliothèque de modèles à partir de leur contenu (clauses citées dans `index.json`, `rejected_sources`).

## Ajouter un gabarit

1. Écrire la composition dans `index.html` (`function layoutX(ctx,row,p,acc,photos)`), en respectant la zone utile : x 90–1410, y 150–1470 ; le bloc nom/adresse/téléphone est dessiné après, à partir de y 1500.
2. Ajouter une entrée dans `templates/index.json` → `templates` avec `id`, `layout`, `palette`, `pattern`, `serif`, `sans`, `goodFor`, `purpose`.
3. Régénérer la vignette (`previews/<id>.jpg`).
4. Vérifier à l'œil : `index.html?tpl=<id>`.
