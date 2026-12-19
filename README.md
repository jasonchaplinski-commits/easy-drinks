# Easy Drinks — launch guide

Easy drink recipes: cocktails, shots, mocktails, coffee and smoothies. It works in any phone browser, installs to the home screen like a real app, and keeps working with no signal.

- **Nicknames:** every drink has an "Also called" line; search forgives typos, learns names you teach it, and links online lookups to drinks it already has.

- **Bartender Academy:** quick quiz, flashcards, build the drink, bar basics, bar tools with pictures, pours cheat sheet (1 shot = 1½ oz), bar terms, and a timed test (pick drinks, set questions, timer and pass score, test-mode lock, results by drink). Saved on the phone; hidden in under-21 mode.

- **"What can I make with ___?"** Bartender Cat understands any ingredient or brand (Kahlua, Fireball, Malibu…), forgives spellings (lemon chello → limoncello), checks My Bar, and looks up online when the app has none.

- **Drinks with dinner:** pick a meal (or ask Bartender Cat "what goes with salmon?") for wine, cocktail, beer and no-alcohol picks.
- **Spirits 101:** vodka, gin, rum, tequila, whiskey, brandy, liqueurs, wine — styles and how to drink them.

- **Popular drinks:** Top 10 (live from TheCocktailDB) and local favorites by state + world; pick your state on the age screen or in the footer.
- **Bar apps:** ?bar=slug loads a bar's branded menu, splash, icon and manifest from bars/. Sample: ?bar=rusty-lantern. Bars build theirs from "Build your bar's app" in the footer and send the bar file to publish.

- **Animated bartender (option):** tap "🎬 Animated bartender" in Bartender Cat to turn on an animated Cat that waves, shakes and reacts, with an optional read-aloud voice; she also shakes along in Bartender mode. Off by default; respects Reduce Motion.

- **Releases:** bump BOTH `VERSION` in sw.js and `APPV`/`APPDATE` in index.html together — the footer "Check for updates" button compares them.

## What's in this folder

| File | What it does |
|---|---|
| index.html | The whole app |
| manifest.json | App name, colors and icons for "Install app" |
| sw.js | Offline support: saves the app on the phone after the first visit |
| icon-192.png, icon-512.png, icon-maskable-512.png | App icons (Android, Chrome) |
| apple-touch-icon.png | Home screen icon on iPhone |
| icon.svg | Icon source, in case you want to change it |

## Put it online with GitHub Pages (about 5 minutes)

1. On GitHub, click **New repository**. Name it `easy-drinks`, set it to **Public**, and click **Create repository**.
2. Click **uploading an existing file** (or **Add file → Upload files**).
3. Unzip this folder on your computer and drag **all** the files in, not the folder itself. Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then click **Save**.
5. Wait 1–2 minutes. Your app is live at:
   `https://jasonchaplinski-commits.github.io/easy-drinks/`

## Install it on a phone

- **Android (Chrome):** open the link and tap **Install app** at the top, or use the ⋮ menu → **Add to Home screen**.
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.

## Updating the app later

1. Upload the new `index.html` the same way. It replaces the old one.
2. Open `sw.js` on GitHub, click the pencil, and change `easy-drinks-v1` to `easy-drinks-v2` (then v3, and so on). Commit.
   That tells phones there's a new version. People get it the next time they open the app with signal.

## Launch checklist

- [ ] Upload the files and turn on Pages (steps above)
- [ ] Open the link on your Galaxy and on an iPhone: check the age screen, a recipe, and favorites
- [ ] Install it to your home screen, turn on airplane mode, and make sure it still opens
- [ ] Text the link to a few friends to try it
- [ ] Optional: buy a domain (like easydrinks.app) and connect it in Settings → Pages → Custom domain

## Optional: Google Play Store later

1. Go to pwabuilder.com, paste your GitHub Pages link, and choose **Package for stores → Android**. It builds the Play Store file for you from this same app.
2. You need a Google Play developer account ($25 one time).
3. In Play Console, rate the app for **alcohol references** in the content rating questionnaire and set the target audience to **adults (18+)**. Apps that show alcohol must not target kids.

## Built in

- Smart search: type in plain words ("fruity tequila", "hot drinks", "for 20 people") plus quick filters
- Bartender Cat: describe what you have and the mood, get picks from the app. If a drink isn't in the app, it looks it up in TheCocktailDB online and offers to save it to My recipes.
  - Uses TheCocktailDB Premium V2 key (lifetime, bought Dec 15, 2026) in CDB_KEY in index.html.
- Add your own drink: save, edit and delete your own recipes (saved on each phone)
- Measure in oz, shots or ml: shots show liquor as 1 shot = 1½ oz with ounces beside it; sodas say "Fill glass" or "Splash"
- Splash screen with "Created by Jason Chaplinski"
- Watch-how video links (YouTube) and a pour meter on every recipe
- Bartender mode: one big step at a time, shake timer, screen stays on
- My Bar: saved bottles, "what to buy next", "almost there" drinks
- Party mode: pitcher amounts for any number of guests plus a shopping list
- Flavor finder: mood presets and sweet/sour/strong/fizzy sliders
- Party section: vodka seltzer cooler (vodka + 2-liter seltzer + MiO or store-brand enhancer), jungle juice, red sangria, spiked pink lemonade, rum punch, jello shots, alcohol-free party punch
- Seasonal picks and a shareable "I made a…" picture
- iPhone install guide (Add to Home Screen) shown once on iPhone, and from the footer

- 134 drinks. An age check on first open: 21+ sees everything, under 21 sees the 26 alcohol-free ones. Change it in the footer.
- No accounts, no tracking, no ads. Favorites and settings stay on each person's phone.
- "Drink responsibly" note in the footer.
