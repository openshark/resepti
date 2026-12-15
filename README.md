# resepti
Technical cooking resources - recipes and formatting

Recipes are published two ways:

- **HTML** on GitHub Pages, one folder per recipe (`<slug>/index.html`). Each page embeds
  schema.org `Recipe` JSON-LD, which Safari uses for its cooking view (Apple HomeView
  "Start Cooking"). Pages are self-contained: no external CSS or JS.
- **PDF** in `pdf/<slug>.pdf`, for printing.

## Recipes

| Recipe | Page | PDF |
|---|---|---|
| Brown Butter Miso Gochujang Caramel Cookies | [`gochujang-caramel-cookies/`](gochujang-caramel-cookies/) | [`pdf/gochujang-caramel-cookies.pdf`](pdf/gochujang-caramel-cookies.pdf) |

## Adding a recipe

1. Create `<slug>/index.html` (copy an existing recipe as a template).
2. In the JSON-LD:
   - `recipeIngredient`: plain strings. Prefix each one with its component
     (`Swirl: …`, `Dough: …`), because schema.org has no ingredient groups.
   - `recipeInstructions`: `HowToSection` → `HowToStep`. Put the amounts in each step's
     `text`, since a step card shows only that step.
   - Write times out plainly (`13 to 15 minutes`) so timers can be detected.
3. Add `pdf/<slug>.pdf` and point the page's PDF link (under the title) at `../pdf/<slug>.pdf`.
4. Add the recipe to `index.html` and to the table above.

## Testing on HomeView

Open `https://openshark.github.io/resepti/<slug>/` in Safari on iPhone, hand it off to
HomeView, and tap **Start Cooking**.

## License

[![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

This work is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[cc-by-nc-sa]: https://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg

Full legal text: [LICENSE](LICENSE).
