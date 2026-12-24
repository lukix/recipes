# Recipe rules

## Source and personal changes

- Write concise original Polish instructions. For external recipes, link the original author and URL in the footer. For video, verify spoken details and visual cues against the description when available.
- Preserve ingredients, quantities, optionality, timing, temperatures, texture cues and food safety. Flag ambiguities. Label estimates explicitly.
- Apply personal changes only to the recipe they concern. Record each difference in `zmiany` with `składnik`, `oryginał`, `moja_wersja` and an optional `powód`. Keep the original value across later edits. Summarize actual changes in a short, initially closed “Zmiany względem oryginału” list above the source. Omit the list if empty.
- A suggestion under discussion is not an edit. Preserve confirmed preferences when updating a source.

## Quantities and nutrition

- Record the final ingredient list in `składniki` with `nazwa`, `ilość` and boolean `opcjonalny`. Show required items first and “Opcjonalne” below in both views. Keep tap water in the relevant step only.
- Repeat quantities at the point of use. Include grams alongside cups, spoons, volumes and counts where practical. Show whole eggs by count only (e.g. “1 szt.”), without grams. Small seasonings can stay in teaspoons or pinches. Use the source's cup size and ingredient-specific density. Mark approximate conversions “ok.” and record assumptions in `miary_orientacyjne`.
- Record the agreed yield in `porcje`. For countable items, show the piece count alongside servings (e.g. “1 porcja · 48 ciasteczek”). Keep the serving count as the divisor for per-serving nutrition. State whether weights refer to dry, raw or prepared food. Keep energy and macros per ingredient for the entire dish in `szacunkowe_kcal_całości` and `szacunkowe_makroskładniki_g_całości`, using matching keys. Use product labels or documented estimates. Explain optional ingredients, cooking losses, fat content and garnishes where relevant.
- Sum before dividing by servings. Round for display only. Show kcal, protein, fat and carbohydrates for one serving and the whole dish. Recheck all values after changes. Keep editorial notes in `uwagi` and source URL or home recipe label in `źródło`.

## Home recipes and step order

- For a personal recipe without an external original, set `źródło` to “Przepis domowy” and `zmiany` to []. Omit the source link and comparison section. Publish only the agreed version. Leave out trial batches, discarded timings and the history of experiments.
- Start with all ingredient preparation. Show what to wash, peel, chop, grind and measure before frying, boiling or baking. Reorder the source accordingly while preserving cooking times and the order in which ingredients go into the dish.
- Give a sequence one cook can follow without multitasking. For example, write “Pokrój cebulę i paprykę” before “Podsmaż cebulę”. Never rely on the cook chopping peppers while the onion fries.
