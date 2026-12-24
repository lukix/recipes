# Visual style

The cook should find the next action at a glance on a phone or laptop.

- Use the warm ivory background, dark type, red numbered steps and bold amounts from penne. Prefer short Polish action headings. Keep times, heat and key warnings next to the operation.
- Use realistic natural lighting, lightly textured wood for preparation and a plain background for isolated ingredients. Show the whole ingredient and the final cut with a clear arrow. Include natural irregularities and realistic scale. Skip intermediate cutting stages unless needed to explain a technique.
- Keep Polish text, numbers and arrows separate from images. Use original or authorized artwork. Avoid decorative food that could be mistaken for an ingredient. Check the depicted ingredients, consistency and doneness. Provide text for essential visual information.
- Choose a composition for each action. Ingredients can converge on a bowl, a timeline can mark additions, and parallel tasks can sit side by side. Keep the reading order clear when stacked on mobile. Use local CSS for custom arrangements.
- Load ../../assets/base.css, ../../assets/recipe.css and then the dish's recipe.css. Shared ingredients use named classes such as `<i class="ingredient marchew"></i>` from assets/recipe.css. The shared WebP is a fixed grid. Keep existing positions stable. Add new reusable assets as named files in assets/ and dish-specific images beside their recipe.
- Keep Przepis selected initially. Składniki offers Zdjęcia and Lista. Porcje shows estimates. Preserve native controls and keyboard access. Keep the page easy to scan without checklists or shopping tools.
