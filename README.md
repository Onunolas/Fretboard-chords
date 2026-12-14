# Fret / Forma — V3

Bilingual English / European Portuguese guitar practice for standard tuning (E A D G B E). Static, client-side app: no login, backend, dependencies or third-party audio tracks.

## Update your existing GitHub Pages site

Only **index.html** needs replacing if you already uploaded a previous Fret / Forma GitHub package. The manifest, icons and `.nojekyll` can stay in place.

1. Open the repository on GitHub.
2. Select Add file → Upload files, and upload the new `index.html` to the repository root.
3. Commit changes. Wait for the Pages deployment to complete, then refresh your website in Safari or your browser.

For a fresh deployment, extract this ZIP and upload all seven individual files to the repository root (not the ZIP or a containing folder). In Settings → Pages, select Deploy from a branch → `main` → `/(root)` and Save. Open the address shown under Visit site when deployment completes.

The app uses relative paths and works at a GitHub Pages project subpath. The manifest and icons support an iPhone Home Screen shortcut. A network connection is needed to load the hosted page; no offline service worker is installed.

## V3 chord tools

- **62 named chord types**, in nine families and all twelve roots. The original 49 types remain and 13 common combined alterations / extensions were added. All 27 previously empty chord/area combinations now have note-valid grips, yielding 310 primary area entries and 3,720 transpositions.
- CAGED remains first, with the original five major/minor forms and existing voicings retained. Choose C, A, G, E or D, then the **Voicing / posição** dropdown for alternatives. All areas is an overlay of the primary grip for each area, not a single fingering. The same grip may legitimately appear in overlapping areas. Fifteen primary entries use a lower-string-root D-area extension instead of a literal D shape, and are labelled accordingly.
- **More voicings & chord tools** is collapsed by default. It contains inversions / slash chords with chord-tone bass, triads on each of the four adjacent three-string groups, and rootless voicings for seventh and extended chords. Choose the bass interval in inversions and triads. Rootless voicings deliberately omit the root; use with a bassist or accompaniment providing it.
- **Show suggested fingers and barres** adds numbers to the selected grip and fretboard. Fingers 1–4 mean index, middle, ring and little finger. The suggestions use a simple four-finger / barre feasibility heuristic, not a hand-specific fingering prescription. No difficulty ratings.
- **Custom chord builder** supports two to six distinct pitch classes including the root. Select intervals and Apply custom formula, then choose any root. All selected notes are required; if no compact grip is found, the app says so rather than silently dropping a tone. The custom formula lives in the current page session.
- The original bilingual note labels, enharmonic spelling selector, open/muted-string markers, sounded-note list, omitted-degree notices, and synthesized Hear grip playback remain. Solid markers are actual played frets; nearby scale or chord notes are pale green.

## Other practice sections

- Explore notes: English and Portuguese fixed-do labels, note sounds, note-location filters.
- Practice quiz: find, name, translate and CAGED recognition. Ambiguous overlapping grips and D-area extensions are excluded from recognition questions. The expanded shape quiz includes only chord types that have at least two unambiguous default shapes; all 62 types remain in the chord library. The quiz's All recognizable chord types option uses 57 eligible types.
- Improvise: the six original synthesized backing exercises are preserved: major pop, minor pop, 12-bar blues, major jazz, Dorian vamp and minor jazz. Transpose, adjust tempo, loop and choose key scales, pentatonics, chord-by-chord modes or chord tones. Green highlights follow the current chord, pale green marks suggested scale notes, amber indicates chord tones outside the selected scale. The scale suggestions are starting points, not guarantees of consonance. Playback stops when leaving Improvise or hiding the page.

## Validation and limitations

Automated checks verified all 3,720 primary transpositions and 166,044 generated grip transposition checks (including alternate, slash, rootless, triad and representative custom formulas). The checks verify actual pitch classes, required tones, optional omissions, actual bass or absent root, string group for triads, and fret limits. Counts are tested instances, not counts of unique fingerings. The library is not an exhaustive catalog of every possible chord name, inversion, altered tension or fingering.

Phone-sized and desktop Chromium in-memory browser tests passed for the original E7 C form, a newly filled Dadd9 form, alternate selection, inversions, all four triad groups, finger overlays, rootless grips, the custom builder, all four quiz flows, all six backing exercises and advancing Web Audio playback. These checks were performed on the packaged release before deployment. Actual hand comfort and physical iPhone Safari behavior have not been verified.
