# Picky Tots

Little meals, big first tastes — a free recipe finder, weekly meal planner and
weaning guide for babies, toddlers and picky little eaters.

Picky Tots is a progressive web app (PWA): open the link in a phone browser,
then add it to the home screen and it opens full-screen with its own icon,
like a normal app. No app store, no account, nothing to pay.

## Features

- **26 starter recipes** with photos, searchable by recipe or ingredient,
  with favourites, full ingredients and instructions, and the option to add
  or edit your own recipes.
- **Filters that matter to picky-eater parents**
  - Age: 6–8, 8–10 and 10–12 months, then one Toddler / Child button
  - Mains or Snacks
  - Dietary: gluten free, dairy free, egg free, nut free, soy free
  - Hidden veg (vegetables blended, mashed or grated in — no visible pieces)
  - 30 mins or less (prep plus cooking), freezer friendly, reheat friendly
  - Texture: smooth or lumpy
- **Likes & dislikes** — add your child in Your family with the foods they
  like and don't like, then switch on their likes & dislikes filter: recipes
  narrow to foods they like, and recipes containing a disliked food (including
  hidden veg) carry a warning instead of being hidden, so you can leave the
  ingredient out or skip the recipe.
- **Weekly meal plan** — breakfast, lunch, dinner and snacks, Monday to
  Sunday, with recipes editable straight from the planner.
- **Weaning guide** — introducing common allergens one at a time from
  6 months (with a tracker), weaning stages with foods to try and foods to
  avoid, a First 100 Foods challenge, a baby-led weaning guide with links to
  NHS and Solid Starts guidance, a new-foods exposure tracker
  (touch → smell → lick → mouth → eat), iron-rich foods with vitamin C
  pairings, and balanced meal examples. Sections you don't need can be hidden.
- **Your family** — child profiles (name, likes and dislikes), favourite
  recipes, an NHS-style child BMI calculator, and reminder preferences.

## Privacy

There is no login and no server. Everything you save — child profiles,
favourites, meal plans, trackers and your own recipes — stays in your own
phone's browser storage and is never sent anywhere. A backup can be
downloaded from the app and restored on a new phone. Clearing your browser
data will remove your saved information, so keep a backup if it matters.

Picky Tots is a family recipe and weaning companion, not medical advice.
Guidance is based on NHS weaning advice — always check allergens, textures
and food shapes for your own child, and talk to your health visitor, GP or
paediatrician with any concerns.

## Deploying on GitHub Pages

1. Create a new **public** repository on GitHub, for example `picky-tots`.
2. Upload every file in this folder to the repository root:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`,
   `icon-512.png`, `apple-touch-icon.png` and this `README.md`.
   (On GitHub: **Add file → Upload files**, drag them in, then commit.)
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to
   **Deploy from a branch**, choose the `main` branch and the `/ (root)`
   folder, then **Save**.
5. After a minute or two the app is live at
   `https://YOUR-USERNAME.github.io/picky-tots/`.
6. Open that link on a phone: Android Chrome will offer **Install app**;
   on iPhone, tap **Share → Add to Home Screen**.

All paths in the app are relative, so it works under any repository name or
custom domain with no changes.

### Updating the app

Replace `index.html` with the new version and bump `CACHE_VERSION` in
`sw.js` (for example `picky-tots-v2`). The version bump is what tells
installed copies to fetch the update instead of serving the cached page.
