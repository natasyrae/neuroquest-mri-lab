# Website Architecture

NeuroQuest is a static, client-side web application.

## Main layers

1. index.html provides the application shell and language controls.
2. app.js manages routes, progress, sound effects, and shared dialogs.
3. content.js stores the missions, research questions, and glossary data.
4. game.js renders the five interactive research missions.
5. lab.js renders the hands-on laboratory.
6. bench.js renders the Macro-F1 experiment bench.
7. journal.js renders the thesis research journal.
8. multi.js manages the four-language interface.
9. style.css contains the pixel-art medical-tech visual system.

The application has no backend and stores player progress locally in the browser.
