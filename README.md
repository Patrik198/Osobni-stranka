# Osobní stránka

Osobní webová prezentace s podporou responzivního rozvržení a přístupnosti pomocí CSS media queries.

Živá verze na GitHub Pages: https://patrik198.github.io/Osobni-stranka/

## Media rules

| Pravidlo | Co se mění a proč |
| :--- | :--- |
| `min-width` (`40em`, `60em`, `80em`) | Navigace jde na mobilu pod sebe a šířka roste se zlomem, aby stránka nepřetékala do boku. |
| `prefers-color-scheme: dark` | Přepne barvy i posuvníky do tmavého režimu, aby zůstal dobrý kontrast ve tmě. |
| `prefers-contrast: more` | Zvýší kontrast na WCAG AAA, zesílí okraje a podtržení odkazů a zruší obrázky na pozadí pro lepší čitelnost. |
| `prefers-reduced-motion: reduce` | Vypne animace, přechody i plynulé rolování, aby nedocházelo k závratím nebo rušení pohybem. |
| `prefers-reduced-transparency: reduce` | Nahradí průhledné pozadí karet a rozostření plnou barvou, aby byl text lépe čitelný. |
| `forced-colors: active` | Použije systémové barvy a výrazné okraje/fokus místo stínů pro viditelnost ve vysokém kontrastu Windows. |
| `prefers-color-scheme: dark and (prefers-contrast: more)` | Spojí tmavé pozadí s maximálním kontrastem textu a okrajů pro čitelnost v obou režimech najednou. |