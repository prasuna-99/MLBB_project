
<h1 align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1000&color=FFD166&center=true&vCenter=true&width=550&lines=Mobile+Legends+Website;Exploring+Code%2C+Design+%26+Creativity" alt="Typing SVG" />
</h1>

**Live demo:** [project-deployment-563514.netlify.app](https://project-deployment-563514.netlify.app/)


A scroll-driven landing page themed on *Mobile Legends: Bang Bang*, built with HTML, CSS and JavaScript.

This is a learning project. The goal is to be able to look at a website, break it into sections, decide what each section needs, and build it independently. That is why this README keeps a full debugging log.

**Status:** all main sections are built. Several bugs are still open (see [Open bugs](#open-bugs)).

## Contents

- [Page sections](#page-sections)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Run locally](#run-locally)
- [How it works](#how-it-works)
- [Roadmap](#roadmap)
- [Open bugs](#open-bugs)
- [Fixed bugs](#fixed-bugs)
- [Debugging method](#debugging-method)
- [Concepts learned](#concepts-learned)
- [Credits and disclaimer](#credits-and-disclaimer)

## Page sections

| # | Section | Class | What happens | Trigger |
|---|---|---|---|---|
| 1 | Loading screen | `.loader` | 0 to 100% counter, then slides up | `setInterval`, 50ms per step (about 5s) |
| 2 | Hero | `.website` | Random video (1 of 3), title rises letter by letter | 500ms after the loader starts leaving |
| 3 | Hero panel and strips | `.second-part` | Glass panel, two endless image strips | Observer: 0.2 (panel), 0.5 (strips, second one 3s later) |
| 4 | Text band | `.third-part` | Moving "Mobile legends Moonton" text | CSS only |
| 5 | Roles | `.fourth-part` | Five lane cards, horizontal scroll, 3D tilt | Observer (cards), mouse (tilt) |
| 6 | Quote | `.fifth-part` | Image with a quotation | None |
| 7 | Role counts | `.sixth-part` | Numbers count up over 2s | Observer: 0.3 |
| 8 | Timeline | `.timeline-section` | Alternating skin and event rows | Observer: 0.25 per row |
| 9 | Spotlight | `.spotlight-section` | Kagura video and letter reveal | Observer: 0.7 |
| 10 | Ranks | `.tenth-section` | Overlapping card collage | Observer: 0.4 |
| 11 | Gallery | `.gallery-section` | Three cards, staggered entrance | Observer: 0.2 |
| 12 | Ending | `.final-part` | "The end." over a background | Observer: 0.4 |

## Tech stack

- HTML5
- CSS3: flexbox, positioning, transitions, `@keyframes`, `backdrop-filter`, masks, `cubic-bezier()`
- Vanilla JavaScript: DOM selection, `classList`, `setInterval`, `requestAnimationFrame`, `IntersectionObserver`
- [Lenis](https://github.com/darkroomengineering/lenis) 1.1.18 (from a CDN) for smooth momentum scrolling

## Project structure

```text
MLBB_project/
├── frontend.html     page structure
├── style.css         layout, animations, transitions
├── script.js         loader, scroll triggers, counters, tilt
├── experiment.html   glowing cursor prototype (not part of the page yet)
├── images/
└── video/
```

## Run locally

1. Clone or download the repository.
2. Open `frontend.html` in a browser, or use the VS Code Live Server extension.
3. Stay connected to the internet, because Lenis loads from a CDN.
4. Test at 100% zoom (Ctrl + 0).

If videos are missing after cloning, run `git ls-files video/`. An empty result means Git is not tracking them.

## How it works

1. `script.js` starts Lenis, selects elements and creates the observers.
2. The loader counts to 100, slides away, unlocks scrolling and starts the hero.
3. As you scroll, each observer adds a class (or starts a function) when its section is visible enough.

Most reveals have three parts:

1. **Start state:** hidden in CSS (`opacity: 0`, shifted with `transform`).
2. **Transition or animation:** how it moves to the visible state.
3. **Trigger:** JavaScript adds a class.

The exceptions, where JavaScript sets values itself, are the counters, the card tilt, the Ranks section and Lenis scrolling.

### Seamless loops

A track holds identical copies of its content and slides by exactly one copy: `-50%` for two copies (image strips), `-33.333%` for three (text band). One copy must be at least as wide as the window.

### 3D tilt

The mouse position inside a card is `clientX - rect.left` and `clientY - rect.top`. Its distance from the card's center, divided by 10, becomes the rotation angle. On a 600 x 400 card this reaches 30 degrees sideways and 20 degrees up and down, so use a larger divisor for a gentler effect.

## Roadmap

- [x] Loading screen
- [x] Hero with video and title reveal
- [x] Image strips and moving text band
- [x] Horizontal role cards (no stat bars yet)
- [x] Animated counters
- [x] Vertical timeline
- [x] Smooth momentum scrolling
- [ ] Sticky navigation
- [ ] Glitch-style headline
- [ ] Parallax titles
- [ ] "Back to top" button
- [ ] Custom cursor (prototype in `experiment.html`)
- [ ] Scroll progress line
- [ ] Responsive layout

## Open bugs

**Reproduced** means the behaviour was recreated in headless Chromium with a small test page using the relevant rules. **Code reading** means it was found in the source and still needs checking in your browser. Neither used the real images and videos.

### O1. Highlighted timeline words are invisible (Reproduced)

- **Symptom:** "Mugen", "tekad" and "Terbatas" show as solid colour bars.
- **Where:** `.gradient-blue`, `.gradient-red`, `.gradient-orange`.
- **Cause:** the text fill is transparent, but the gradient is still painted across the whole box, not inside the letters.
- **Hint:** look up `background-clip`. Think about why it must come *after* the `background` shorthand.

### O2. Page can scroll while the loader is showing (Reproduced)

- **Symptom:** using the wheel during loading moves the page underneath.
- **Where:** `body.loading` in CSS, Lenis setup in `script.js`.
- **Cause:** `overflow: hidden` blocks the user's native scrolling, but not scrolling done by code. Lenis scrolls with code.
- **Hint:** look up `lenis.stop()` and `lenis.start()`. Where in the script does each belong?

### O3. Card tilt feels slow and heavy (Reproduced)

- **Where:** `.tiltcard` and `.lane-card.visible`.
- **Cause:** both set `transition`. `.lane-card.visible` has two classes, so it beats `.tiltcard`, and the tilt takes 2s instead of 0.3s.
- **Hint:** the entrance and the tilt both use `transform` on one element. Could two elements each have one job?

### O4. Ranks cards do not float on hover (Reproduced)

- **Where:** `tenthObserver` in `script.js`, `.collage-card:hover` in CSS.
- **Cause:** JavaScript writes inline `style.transform`, and inline styles beat the `:hover` rule.
- **Related (code reading):** the cards start visible in CSS, then JavaScript hides them and reveals them again, so they can flash.
- **Hint:** follow your gallery section: a start state in CSS and one class from JavaScript. Then check that the new reveal rule does not outrank your `:hover` rule.

### O5. First lane card's entrance is mistimed (Reproduced)

- **Symptom:** on a 1920px window the first card is revealed before you reach the section, so you miss the animation. At 1280px and 1366px it stays hidden until you scroll sideways.
- **Where:** `cardobserver`.
- **Cause:** with `root: fourthContent`, the observer only checks whether a card is inside that scroller. It does not check whether the scroller is on screen.
- **Related (code reading):** `cardobserver.unobserve(fourthContent)` passes the wrong element. It should stop watching the card (`entry.target`).

### O6. Image strips show a gap on wide screens (Code reading)

- **Cause:** one copy is 16 images x 106px = 1696px. On a 1920px window, 224px of empty space appears at one end of each lap.
- **Hint:** how many images would one copy need? What else in the script assumes 16?

### O7. Adamina and Poppins are never loaded (Code reading)

- **Cause:** there is no font `<link>` in the HTML and no `@font-face` in the CSS. Visitors without these fonts installed see fallbacks.
- **Hint:** add them from Google Fonts in `<head>`.

### O8. Mouse users may not reach cards 2 to 5 (Code reading)

- **Cause:** the horizontal scrollbar is hidden, and a normal wheel scrolls the page down.
- **Check:** try the section with a plain mouse, without a trackpad.

### O9. `.fourth-content` is never closed (Code reading)

- **Cause:** one `</div>` is missing before the fourth section's `</section>`. The browser closes it for you, which hides the mistake.

### O10. Loader can freeze at 0% (Code reading)

- **Cause:** if the Lenis CDN fails, `new Lenis()` throws an error near the top of `script.js` and nothing after it runs.
- **Hint:** should a scrolling extra be able to stop the whole page?

### O11. Strip hover zoom is clipped (Code reading)

- **Cause:** images grow with `scale(1.2)` inside a wrapper with `overflow: hidden` and too little space above or below.

### O12. Second video may not autoplay on iPhone (Code reading)

- **Cause:** `.second-background-video` has no `playsinline` attribute.

### O13. No responsive layout (Code reading)

- There are no media queries. The Ranks collage has a fixed width, the counters do not wrap, and below about 1270px the third gallery card is cut off with no way to scroll to it.

## Fixed bugs

History from earlier sessions.

### Loader and hero

| Problem | What solved it or was investigated |
|---|---|
| Loader and progress bar not centered | Parent positioning, flexbox and sizing |
| Website appeared too early | Timing between loader exit and website reveal |
| Video played under the loader | Start playback inside a `setTimeout` after the loader leaves |
| Video covered content | `position` and `z-index` |
| Title letters appeared together | One `<span>` per letter with its own `animation-delay` |
| Page reopened mid-scroll after refresh | `history.scrollRestoration = "manual"` |

### Reveals and strips

| Problem | Cause | Fix |
|---|---|---|
| "Hero" animated before it was visible | Class added when the loader finished | Add it from the observer |
| "Hero" letters flashed | No hidden start state; inline elements ignore `transform` | `opacity: 0` and `display: inline-block` |
| `<marquee>` left gaps | Obsolete tag with little control | Track with `@keyframes` |
| Strip snapped each lap | Halves were not identical | Duplicate content and match delays |
| Strip 2 restarted halfway | Wrong direction, too few images, no start state | `0` to `-50%`, 16 images, hidden start state |
| Strip 1 never appeared | Section was 3544px tall, so thresholds of 0.4 and 1 were unreachable (maximum about 0.19) | Section is now `100vh` |
| Strip 2 hidden by video | Positioned video painted above static content | Originally `position: relative`. It is now `static` again, and the `transform` on the track and images keeps them on top |
| Second animation broke the slide | Both used `transform` on `.track` | Animate the wrapper and spans instead |
| JavaScript reached only one strip | `querySelector` returns the first match | Separate class for strip 2 |

### CSS and layout

| Problem | Fix |
|---|---|
| `display: flexbox` | `display: flex` |
| Third section measured 0 x 0 | The rule is now valid. `height: 100%` has no effect here, so the band is as tall as its text |
| Lane cards entered sideways (`translate(80px)`) | `translateY()` for vertical movement |

### Git

| Message | Meaning |
|---|---|
| fetch first | The remote had commits the local copy did not |
| nothing to commit, working tree clean | No new changes |
| Push rejected | Histories had to be reconciled before pushing |

## Debugging method

1. Find the HTML element responsible.
2. Find the CSS rule or JavaScript line that controls it.
3. Measure before guessing, using DevTools (F12): Elements, Styles, Computed and Console.
4. Change one thing and test again.

**Element not showing?** Check the selector spelling, unclosed braces or comments, `opacity`, size, `overflow`, and what is painted above it.

**Scroll trigger not firing?** Log `entry.intersectionRatio`. The highest possible ratio is limited by the window size compared with the element size.

**Style ignored?** In the Styles panel, look for the crossed-out line, then see which rule beat it.

## Concepts learned

| Area | Concepts |
|---|---|
| HTML | Parents and children, classes and IDs, data attributes |
| CSS layout | Flexbox, `position`, `inset`, `overflow`, `object-fit`, `clamp()` |
| CSS animation | Transitions, `@keyframes`, delays, easing, `transform` |
| CSS layering | `z-index`, paint order, stacking contexts, `isolation` |
| JavaScript | Arrays, random selection, timers, callbacks, `forEach`, template literals, IIFE |
| Browser APIs | `IntersectionObserver`, `requestAnimationFrame`, `getBoundingClientRect` |
| Git | Commit, fetch, pull, push, branches, stash |

## Credits and disclaimer

- Layout and effects are inspired by an Akaza (Demon Slayer) themed website shown in a TikTok video by @mie_ayamm__3. This project is a learning exercise built around Mobile Legends content.
- *Mobile Legends: Bang Bang* and its characters, art and videos belong to Moonton. This is an unofficial, non-commercial fan project.
