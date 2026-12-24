# Moje przepisy

[Otwórz książkę kucharską](https://lukix.github.io/recipes/)

Aby dodać przepis, udostępnij repozytorium agentowi AI i napisz „Przeczytaj AGENTS.md i dodaj przepis z tego linku”. [Instrukcja pracy](AGENTS.md) odsyła do [zasad opracowania przepisów](RECIPE_RULES.md) i [stylu ilustracji](VISUAL_STYLE.md).

- `index.html` zawiera menu.
- `assets/` zawiera wspólne style i ilustracje składników.
- `przepisy/<nazwa>/` zawiera stronę dania, jego style, grafiki i dane w `recipe.json`. Przepisy w przygotowaniu mają tylko stronę zastępczą.

HTML działa samodzielnie ze statycznymi zasobami. Dane z JSON trzeba odzwierciedlić w HTML przy każdej zmianie. Przykład to [penne bolognese](przepisy/penne-bolognese/recipe.json).

Uruchom `python3 -m http.server 8080` w katalogu repozytorium i otwórz http://localhost:8080/. GitHub Pages publikuje zawartość gałęzi `main`.
