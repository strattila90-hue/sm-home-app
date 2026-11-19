# Contributing / Közreműködés

## English

Thanks for helping out! This is a small static web app: plain HTML, CSS and JavaScript, no build step and no package manager.

**Run it locally**

1. Set `supabaseUrl` and `supabaseAnonKey` in `config.js` to `""` so the app runs in local mode (do not commit that change, and never commit real keys).
2. `python3 -m http.server 8000`, then open <http://localhost:8000>.

**Checks before a pull request**

There is no automated test suite. Please check by hand:

- Syntax: `node --check app.js` and `node --check sw.js`.
- Open the app in the browser, click through the main views (Home, Calendar, New, Inventory, Menu and its pages) and make sure the browser console shows no errors. Try both a phone-sized and a desktop-sized window.
- If you change cached files, bump the `CACHE` version at the top of `sw.js` so installed apps pick up the update.

**Style**

- Keep it dependency-free vanilla JS; follow the style of the surrounding code.
- The UI language is Hungarian; keep user-facing texts in Hungarian.
- Never put a Supabase `service_role` key or any personal or business data into the repo or into screenshots.

**Pull requests**

Fork, create a branch, keep the change small and focused, describe what and why (screenshots help), and open a pull request against `main`.

## Magyar

Köszönjük a segítséget! Kis statikus webapp: sima HTML, CSS és JavaScript, nincs build lépés és csomagkezelő.

**Helyi futtatás**

1. A `config.js`-ben állítsd a `supabaseUrl` és a `supabaseAnonKey` értékét `""`-re, így az app helyi módban fut (ezt ne commitold, valódi kulcsot pedig soha).
2. `python3 -m http.server 8000`, majd nyisd meg: <http://localhost:8000>.

**Ellenőrzés pull request előtt**

Automata tesztek nincsenek, kézzel ellenőrizz:

- Szintaxis: `node --check app.js` és `node --check sw.js`.
- Nyisd meg az appot, kattints végig a fő nézeteken (Főoldal, Naptár, Új, Árukészlet, Menü és aloldalai), és nézd meg, hogy a böngészőkonzolon nincs hiba. Telefon- és asztali méretben is.
- Ha gyorsítótárazott fájlt módosítasz, emeld a `CACHE` verziót a `sw.js` elején, hogy a telepített app frissüljön.

**Stílus**

- Maradjon függőségmentes, sima JS; igazodj a környező kód stílusához.
- A felület nyelve magyar, a felhasználónak szóló szövegek magyarul legyenek.
- `service_role` kulcsot, személyes vagy üzleti adatot soha ne tegyél a repóba vagy képernyőképre.

**Pull request**

Forkolj, nyiss ágat, tartsd a változtatást kicsinek és egy témára összpontosítónak, írd le mit és miért (képernyőkép jöhet), és nyiss PR-t a `main` ágra.
