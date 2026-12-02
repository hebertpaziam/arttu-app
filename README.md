# 🎨 Arttu App

**Landing page and tattoo gallery for Arttu, built with Vue 2, Vuex and Firebase (Auth, Firestore, Storage, Hosting).**
Visitors browse a carousel of tattoos; signed-in users (GitHub) upload new ones. No backend code: the browser talks to Firebase directly and the rules files decide who can write.

🔗 **Live:** https://arttu-web.firebaseapp.com/

> **Status:** 2019 project, not maintained. Kept as a Vue 2 + Firebase reference. Dependencies are the versions of that time and are not updated.

[![Vue](https://img.shields.io/badge/Vue-2.6-4FC08D?logo=vuedotjs&logoColor=white)](https://v2.vuejs.org)
[![Firebase](https://img.shields.io/badge/Firebase-6-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)
[![License](https://img.shields.io/github/license/hebertpaziam/arttu-app)](LICENSE)

---

## ✨ What it does

1. **Home** → full-height banner with the Arttu logo and tagline, a menu in the top-right corner, a **"Novidades"** carousel, a "we are in Brazil and Portugal" block listing Rio de Janeiro, Aveiro, Braga and Porto, and a footer linking to arttu.co and social profiles.
2. **Novidades** → the carousel reads the `tattoos` collection from Firestore (ordered by `created_at`) and autoplays each image with its title, wrapping around.
3. **Sign in** → "Entre" opens the GitHub popup. Once signed in, the menu shows the user's avatar and first name with two actions: **Upload** and **Sair** (sign out).
4. **Upload** (`/upload`, signed-in only) → drag an image onto the drop zone or pick it from the file dialog, see a preview, give it a title and send. The image goes to Firebase Storage, the document to Firestore, and the app returns home.

---

## 🧠 Design decisions

**Firebase is the whole backend.** `src/firebase.js` initialises one app from `VUE_APP_FIREBASE_*` environment variables and the store modules use Auth, Firestore and Storage directly. Access control lives in `firestore.rules`, `storage.rules` and `database.rules.json`: anyone can read, only an authenticated user can write. The rules are versioned next to the code and deployed by the same `firebase deploy` that publishes the site, so a rules change is a normal commit.

**One Vuex module per domain, components never touch Firebase.** `AuthModule` holds the user and exposes `isSignedIn`, `getUserFirstName`, `getUserAvatar`; `TattooModule` holds the list and the `bindTattoos` / `uploadTattoo` actions. Components only use `mapState`, `mapGetters` and `mapActions`, which is what makes them testable with a fake store.

**Auth state is a subscription, not a flag.** `App.vue` dispatches `listenAuthStateChanged` on mount, which wires `firebase.auth().onAuthStateChanged` to the `SET_USER` mutation. Sign-in, sign-out and session restore all flow through that single path, and `Menu` simply re-renders from the getters.

**Route guard on `/upload`.** `router.js` lazy-loads `UploadPage` and its `beforeEnter` reads `AuthModule/isSignedIn` from the store, redirecting to `/` otherwise. The guard reads the store synchronously, so on a hard refresh of `/upload` it runs before Firebase has restored the session and sends the user home; a known limitation of this approach.

**Upload is a two-step write with a public URL.** `uploadTattoo` puts the file under `tattoos/<filename>` in Storage, waits for `getDownloadURL`, strips the `&token` query string (Storage rules already allow public reads, so the token adds nothing) and only then adds the Firestore document with `title`, `source` and `created_at`. The promise resolves after the Firestore write, so the view can navigate home only when both succeeded.

**Drag and drop without hijacking the browser.** The drop zone is a `<label>` wrapping a hidden `<input type="file">`, so click and drop share the same `processFile` handler and a `FileReader` renders the preview. `main.js` registers `dragover` and `drop` listeners on `window` that call `preventDefault`, so a file dropped outside the zone does not navigate the page away.

**ITCSS with settings and tools injected everywhere.** `src/assets/style/` is split into `1-settings` (colour variables), `2-tools` (mixins such as `display-flex`, `btn-config`, `bg-pattern`), `3-generic`, `4-base`, `5-objects` and `6-trumps`. `vue.config.js` prepends settings and tools to every SCSS block through `sass-loader`, so single-file components use `$primary-color` and the mixins without importing anything. Component styles are unscoped and namespaced by a root class (`.component-menu > .sign-in`, variants as `-menu-opened`), RSCSS style.

**Small third-party surface.** The carousel is `vue-flickity`, registered once in `src/flickity.js` and wrapped by `Carousel.vue`, which renders nothing for an empty collection and calls `rerender()` on update. Font Awesome is loaded through `fontawesome-svg-core` with only the nine icons actually used added to the library.

---

## 🧪 Quality

- **Unit tests** with Jest through `@vue/cli-plugin-unit-jest` and `@vue/test-utils` (`shallowMount`), 9 spec files:
  - One per component. `Menu`, `News` and `UploadTattoo` are mounted against `tests/unit/utils/fake-store.js`, a Vuex store whose getters and actions are `jest.fn()`, so no Firebase is loaded. They assert signed-in versus signed-out rendering, greeting text and avatar, menu toggling, `bindTattoos` on mount, drop and file-select handling, and the three submit paths (no image, no title, valid). `Carousel`, `WeAre` and `MainBanner` check props and empty states; `Footer` is a smoke test.
  - `auth.spec.js` and `tattoo.spec.js` cover the modules' getters and mutations. Actions that call Firebase are not unit-tested.
- **Lint** with ESLint (`plugin:vue/recommended` + `@vue/standard` + Prettier), run on staged files by a `yorkie` pre-commit hook through `lint-staged`.
- No end-to-end tests and no CI pipeline.

```bash
npm run lint        # ESLint
npm test            # Jest
```

---

## 🚀 Getting started

No Node version is pinned. The toolchain is Vue CLI 3 with Jest 23 and sass-loader 7 from 2019, so a Node LTS of that era (10 or 12) is the safest choice; recent Node versions may not build these dependencies.

```bash
git clone https://github.com/hebertpaziam/arttu-app.git
cd arttu-app
npm install
```

Firebase configuration is read from a `.env` file at the project root (copy `.env.example` and fill it in; `.env` is git-ignored). Vue CLI exposes every `VUE_APP_*` variable to the client bundle, and `src/firebase.js` expects these seven keys, all taken from the Firebase console under *Project settings > Your apps*:

```
VUE_APP_FIREBASE_API_KEY=
VUE_APP_FIREBASE_APP_ID=
VUE_APP_FIREBASE_AUTH_DOMAIN=
VUE_APP_FIREBASE_DATABASE_URL=
VUE_APP_FIREBASE_MESSAGING_SENDER_ID=
VUE_APP_FIREBASE_PROJECT_ID=
VUE_APP_FIREBASE_STORAGE_BUCKET=
```

Your Firebase project needs the GitHub sign-in provider enabled, a Firestore database and a Storage bucket. Then:

```bash
npm run serve       # http://localhost:8080
npm run build       # production bundle in dist/
npm run deploy      # build + firebase deploy (needs the Firebase CLI, logged in)
```

`.firebaserc` points at the `arttu-web` project; change it to your own before deploying. `firebase.json` deploys `dist/` to Hosting with a catch-all rewrite to `index.html` (the router runs in `history` mode) and publishes the three rules files.

---

## 🗂️ Project structure

```
src/
├── assets/style/     # ITCSS: 1-settings, 2-tools, 3-generic, 4-base, 5-objects, 6-trumps, main
├── components/       # Carousel, Footer, MainBanner, Menu, News, UploadTattoo, WeAre
├── store/            # index + modules/auth, modules/tattoo (namespaced Vuex)
├── views/            # HomePage, UploadPage (routed)
├── firebase.js       # initializeApp from VUE_APP_FIREBASE_* env vars
├── flickity.js       # registers vue-flickity
├── font-awesome.js   # registers the icon subset
├── router.js         # history mode, /upload guard
└── main.js
tests/unit/           # components/, store-modules/, utils/fake-store.js
firebase.json         # hosting, firestore, storage and database rules
firestore.rules, storage.rules, database.rules.json
```

---

## 📋 Origin

Built between August and September 2019 as the public web front for Arttu, a tattoo brand with presence in Brazil and Portugal (the page title reads "Solicite tatuagens e encontre tatuadores", request tattoos and find tattoo artists). It is a client project rather than a challenge: a landing page with a live gallery, plus a small authenticated area for the studio to publish new work. The UI copy is in Portuguese.

## 📄 License

[MIT](LICENSE)
