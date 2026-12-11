# Fret / Forma — guitar practice trainer

A bilingual (English / Portuguese fixed-do) static guitar trainer for standard tuning, with CAGED as the starting tab. Runs locally in the browser; no login, backend, dependencies, or third-party audio tracks.

## Updating an existing GitHub Pages site

**Only `index.html` has to be replaced** if your repository already contains the original Fret / Forma export. The existing relative web manifest, Home Screen icons, and `.nojekyll` file can stay in place. Upload the new `index.html` at the repository root and commit it. The Pages deployment will update automatically. Refresh your browser after the deployment finishes.

For a fresh deployment, extract the ZIP and upload the individual files at your repository root, not the ZIP itself. In GitHub, set Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save. Use the Visit site link in Pages settings once deployment finishes.

The file paths are relative, so the app works both at a GitHub Pages project subpath and at the root of a static host. All styles, chord data, fretboard logic, quiz logic, and sound synthesis are embedded in `index.html`. The manifest and icons support an iPhone Home Screen shortcut. A network connection is needed to load the hosted page; this export does not install an offline service worker.

## What's new

- Four tabs, CAGED first: CAGED, Explore notes, Practice quiz, Improvise. The reference notes are shown only in Explore notes. The original hero and branding text have been removed from the practice screen.
- 49 chord types, organized into nine families, in all 12 roots. 217 base grips / 2,604 transposed first-position grips. Major/minor retain all five CAGED forms. Other qualities use selected movable voicings located around two to five CAGED areas. The list is not an exhaustive catalog of all possible inversions or fingerings.
- Choose both enharmonic root names, sharp roots, flat roots, or conventional spellings. Chord tones retain correct interval spellings. Tap a fret to see its alternate common name when both root spellings are selected.
- Each selected grip has an exact play/mute marker on every string: × mute, ○ open, number = fret. Select one grip rather than All grips to see these indicators. The string-by-string panel gives the actual sounded notes (including duplicates) in both languages and has a Hear grip button. Extended voicings disclose omitted degrees rather than implying all formula notes are played. All-grips maps are comparative overlays, not a single fingering.
- The four quizzes remain intact; All chord types includes the expanded library. Note sounds are generated with Web Audio. The Note sound on/off button controls individual note clicks, not the explicit Hear grip or backing-loop controls.
- The new Improvise tab contains six original harmonic exercises: major pop (I–V–vi–IV), minor pop (i–VI–III–VII), 12-bar blues, major jazz (ii7–V7–Imaj7), Dorian vamp (i7–IV7), and minor jazz (iiø7–V7♭9–i(maj7)). All can be transposed and looped at adjustable tempos. Choose a bar, hear the progression, and switch between a key scale, pentatonic, chord-by-chord modes, or chord tones only. The current chord tones are green, recommended scale notes pale green, and chord tones outside the selected scale amber. A ring marks the current chord root. Tap Play to start; playback stops when leaving Improvise or hiding the page. These are synthesized exercises, not recordings; the scale suggestions are starting points, not rules that every note must sound consonant.

## Validation and limitations

Automated note checks verified all 2,604 transposed grips against their formulas, including required notes and disclosed optional omissions, with no duplicate grips within the same root/quality. They also checked all four root-spelling choices, the six progressions' key/mode pitch sets (blues deliberately uses expressive tensions), and the four quiz flows. The interactive page, playback state, chord transitions, and phone-sized touch controls were tested in Chromium. Real iPhone Safari, actual audio listening quality, and the live GitHub deployment were not tested. Generated movable voicings are selected with reach/finger-count heuristics; hand comfort and fingerings can vary. Some grips require a barre, a stretch, or plucking selected strings instead of strumming all six.
