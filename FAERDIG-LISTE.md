# Før en ny besøgende møder siden

1. Gør ansøgningsformularen synlig, også hvis JavaScript ikke kører. Den har klassen `reveal`, som starter med nul opacitet. Se `coaching.html:282`, `style.css:201` og `main.js:7`.
2. Giv mobilbesøgende adgang til menuen uden JavaScript. De almindelige links skjules på små skærme, og menuknappen kræver et klik håndteret i JavaScript. Se `style.css:101`, `style.css:232` og `main.js:40`.
3. Gør også programvalg, tilmelding og artikeloversigt synlige uden JavaScript. De bruger samme `reveal` som formularen. Se `programmer.html:111`, `programmer.html:166`, `artikler.html:77` og `style.css:201`.
4. Tilføj de tre introfiler i `assets/intro/`. Brug videoens sidste billede i samme billedformat til slutbilledet. Kontrollér overgangen og knappens placering ved 390 px med introen slået til i kladden. Se `index.html:274`, `index.html:589` og `index.html:596`.
5. Giv tastaturbrugere et link direkte til indholdet på afklaringssiden ligesom på forsiden. Se `afklaring.html:47`, `afklaring.html:62` og `index.html:237`.
6. Ret den ugyldige tekstfarve `#edeæ2` på artikeloversigten. Se `artikler.html:42`.
