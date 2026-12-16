# Dismantle website

The website of Dismantle, which dims everything except what you're reading. It comes as
[an app for Windows](https://github.com/dismantle-app/dismantle-windows) and
[an extension for Chrome](https://chromewebstore.google.com/detail/madpminiehellgphmgigjhpnglcecdfn). The page works like
the app: visitors turn the dimming on themselves and try the app's real profiles before they install anything.

Address: https://dismantle-app.github.io/ (the repo is named `dismantle-app.github.io`, so GitHub Pages serves it
at the root of the `dismantle-app` organization). It used to be at `kamilkozera.github.io/dismantle-website`.

## Files

| File | What |
|---|---|
| `index.html` | the page; the English text lives here |
| `privacy.html` | the privacy policy (English and Polish in the page itself), linked from the footer and from the extension's store listings |
| `assets/strings.js` | Polish texts and the messages the demo shows |
| `assets/dismantle.js` | the dimming demo |
| `assets/style.css` | styles |
| `assets/logo.svg`, `assets/logo-32.svg` | the logo (copied from the app repo, `docs/brand/`); the 32 px pixel design is used in the header on standard screens |
| `assets/*.png` | favicons (16 and 32 px pixel designs), the iPhone icon, social preview, settings screenshots |

No build step, no external requests, no cookies, no tracking. The language, the last profile and whether the
first-visit hint was shown are remembered in the browser's `localStorage`.

## Texts

- English lives in `index.html`, Polish in `assets/strings.js`. Each is written from scratch, not translated word for
  word, and sounds like a person talking.
- Headings ask what the visitor is asking ("What should stay bright?", "Extension or app?"), they don't name features.
- One whole sentence per action, with all the keys in it: "Hold Right Ctrl and keep tapping M."
- Profile and mode names and the on-screen messages are the app's own words, so don't reword them only here.
- Nothing is promised that isn't true for both versions: if the app and the extension differ, the text says which is
  which, by name: "The Windows app works everywhere", not "The app works everywhere".
- In Polish, `dismantle.js` ties one-letter words ("w", "z", "i") to the next word, so they don't hang at the end of a
  line.

## The demo

`assets/dismantle.js` follows the app closely:

- like the app, nothing dims by itself: the page starts undimmed, and the visitor turns dimming on with the
  "Dim this page" button or Right Ctrl. On the first visit a still, one-time hint dims the page a little and keeps
  only that button bright; any click, key or scroll removes it for good;
- a WebGL overlay with the same math as the app's shader (`Overlay.hlsl`): rounded rectangles with a soft edge,
  the dim color, the outline and the glow. Without WebGL it falls back to Canvas 2D, and in Windows high contrast
  mode it stays off;
- the app's six default profiles with their values (`AppConfig.CreateDefaultProfiles`): outlined spotlight
  1000 x 360 (the one you start with), spotlight 760 x 200, ruler 96 px high, paragraph under mouse, element under
  mouse, active window (here: the section under the mouse);
- sentence rectangles built like `TextLayout.MakeSentence` (at most three per sentence, no gaps between lines);
- the line under the "Dim this page" button says what to do next: how to start, and once the page is dimmed, how to
  make it bright again. Both versions are equally long, so nothing below them moves;
- the Dismantle key: tap Right Ctrl to toggle, hold to peek, Right Ctrl + M for the next mode, Right Ctrl + arrows
  for the next or previous piece, Right Ctrl + wheel for bigger or smaller, Right Ctrl + drag to stretch the
  spotlight or ruler. Like in the app, these combinations only work while the dimming is on. Right Ctrl + 1…6
  usually doesn't reach the page because browsers use Ctrl + number for tabs, so the bar switches profiles;
- the on-screen messages use the app's texts (`Localization/en.json`, `pl.json`);
- on touch screens the piece at the reading line stays bright while you scroll; a tap moves the line;
- keyboard focus stays bright while dimming is on; `prefers-reduced-motion` turns off the animations.

When app defaults, mode names, shortcuts or OSD texts change, update `dismantle.js` and `strings.js` too.

## Design principles

The page is written for people with ADHD. These rules come from guidance and from what users say about apps and
sites they find calm and clear:

| Principle | Where it comes from | On this page |
|---|---|---|
| One clear purpose and one main action per screen | DfE: one thing per page; St Andrews: don't put several tasks or options in one view; COGA pattern: Make the Purpose of Your Page Clear; a Tiimo reviewer praised its purposeful, easy-to-navigate UI | The top says what Dismantle does in two sentences and has one main button, "Dim this page". "Add to Chrome" and "Download for Windows" sit below it, with one line on the difference |
| Nothing moves or changes unless you ask | COGA patterns: Let Users Control When the Content Moves or Changes, Limit Interruptions; DfE: no autoplay, support reduced motion; Kirklees: avoid many things moving at once | The page starts undimmed; the first-visit hint is still and disappears on any click, key or scroll; reduced motion is respected |
| Show less at once, details on demand | COGA pattern: Avoid Too Much Content; St Andrews: break content into small chunks; a Structured reviewer praised planning without clutter | Five short sections; answers in collapsible questions; two cards answer one question: where do you read the most? |
| Short, plain sentences; headings that say what's inside | DfE: short sentences in plain language; Kirklees: short paragraphs, clear headings; COGA pattern: Keep Text Succinct | Headings ask the visitor's question; the key list starts with the goal and gives one whole sentence with the keys in it |
| Icons always come with words | A Tiimo reviewer found a new icon-only view unhelpful | Profile cards have names and descriptions; the bar shows the active profile's name |
| Honest, no surprises | goblin.tools keeps its tools small, free and open about their limits; a Tiimo reviewer complained about paywalls that appeared after signing in | The two cards say what each version isn't good at before you click; the questions cover screen sharing, requirements, the unknown publisher warning and what hasn't been tested yet; the demo uses the app's real defaults and says where the page differs |
| Don't rely on memory | St Andrews: offer reminders instead of expecting people to remember earlier steps; COGA objective: processes should not rely on memory | The bar shows the key; the line under the main button says what to do next; every action shows a short hint, as in the app |
| Calm look with room to breathe | Kirklees: plenty of white space; Tiimo says it aims for an experience that feels gentle and easy to trust | The calm palette stays; grey text now meets WCAG AA contrast (4.8:1) |

Sources:

- Department for Education, [Cognitive accessibility guidelines](https://deliver-good-services.education.gov.uk/guides/cognitive-accessibility-guidelines)
- University of St Andrews, [Designing for users with ADHD](https://digitalcommunications.wp.st-andrews.ac.uk/2025/02/12/designing-for-users-with-adhd/) (2025)
- W3C, [Making Content Usable for People with Cognitive and Learning Disabilities](https://www.w3.org/TR/coga-usable/)
- Kirklees Council, [Cognitive overload](https://www.kirklees.gov.uk/beta/website-standards/cognitive-overload.aspx)
- Tiimo (Apple's iPhone App of the Year 2025): [App Store reviews](https://apps.apple.com/us/app/tiimo-to-do-list-planner/id1480220328), [award page](https://www.tiimoapp.com/resource-hub/tiimo-winner-2025-app-store-awards)
- goblin.tools: [About](https://goblin.tools/About), [Product Hunt reviews](https://www.producthunt.com/products/goblin-tools/reviews)
- Structured: [App Store page with reviews](https://apps.apple.com/app/1499198946)

## Try it locally

```powershell
python -m http.server 8000
```

Then open http://localhost:8000. To see the first-visit hint again, clear the site's data in the browser
(or run `localStorage.clear()` in the console) and reload.

## Publishing on GitHub Pages

Settings > Pages > Build and deployment: Deploy from a branch, `main`, `/ (root)`. The empty `.nojekyll` file
turns off Jekyll. If the address changes, update `og:url`, `og:image` and `canonical` in `index.html`.

## Screenshots

`assets/settings-profiles-en.png` and `-pl.png` come from the app:
`dismantle ui snapshot <folder> --lang en --theme light` (and `--lang pl`).
