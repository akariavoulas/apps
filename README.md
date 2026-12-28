# apps
Andreas Kariavoulas - apps &amp; games showcase page: https://akariavoulas.github.io/apps/

## One link for every phone

Every app and game has one small page here, and one link that works for everybody:

- iPhone and iPad go straight to the App Store.
- Android phones and tablets go straight to Google Play.
- A computer sees both buttons.
- If the app is not in that store yet, the page says that it is coming soon.

The «Send to a Friend» button inside each app sends this link and no store link.

| App | Link | File |
|---|---|---|
| Game Runner: Prism Trails | https://akariavoulas.github.io/apps/game-runner | `game-runner.html` |
| Talking Drums: Rhythm Words | https://akariavoulas.github.io/apps/talking-drums | `talking-drums.html` |
| Anansi Weaver | https://akariavoulas.github.io/apps/anansi-weaver | `anansi-weaver.html` |
| Beacon Isles: Light the Way | https://akariavoulas.github.io/apps/beacon-isles | `beacon-isles.html` |
| Aegean Taxi: Island Rides | https://akariavoulas.github.io/apps/aegean-taxi | `aegean-taxi.html` |
| Medusa’s Gaze: Mirror Puzzle | https://akariavoulas.github.io/apps/medusa | `medusa.html` |
| Animal Harbor: Island Puzzle | https://akariavoulas.github.io/apps/animal-harbor | `animal-harbor.html` |
| Ikaros: Aegean Flight | https://akariavoulas.github.io/apps/ikaros | `ikaros.html` |
| Adinkra Spirits | https://akariavoulas.github.io/apps/adinkra-spirits | `adinkra-spirits.html` |
| Sekondi Surf | https://akariavoulas.github.io/apps/sekondi-surf | `sekondi-surf.html` |
| Lumen Pulse: A Light Journey | https://akariavoulas.github.io/apps/lumen-pulse | `lumen-pulse.html` |
| ZIGZAGO: Cargo Truck Sim | https://akariavoulas.github.io/apps/zigzago | `zigzago.html` |
| Stone Verdict: Statue Fighter | https://akariavoulas.github.io/apps/stone-verdict | `stone-verdict.html` |
| DeltioScan | https://akariavoulas.github.io/apps/deltioscan | `deltioscan.html` |

### An app came out in a store

Open its file and write the public store address in the second line, inside `data-play` (Google Play) or `data-apple` (App Store). Do it on the day that it comes out. Nothing else changes, and the app does not need a new build. The file is the only place that holds the store status: an empty address means «coming soon».

### A new app

1. Copy one of the files and give it the short name of the new app.
2. Change the store addresses, the name, the two sentences (Greek and English) and every place that holds the old short name.
3. Add two pictures in `img/`: `<name>.jpg` (1024 x 500, shown by the chat apps under the link) and `<name>-icon.jpg` (256 x 256).
4. Add the app to the table above.

Do this before the first build of the app, so that its «Send to a Friend» button already has a working link.

### Never

- Never rename or delete one of these files. The link is written inside apps that people have on their phones.
- Never put another redirect or a second page in front of it.

Add `?src=youtube` (or another word, up to 24 letters) at the end of a link that goes under a video or a post. Both stores then count the installs that came from there: Google Play as a UTM source, the App Store under Analytics, Campaigns (from 5 installs up). Without it the source is `friend`.
