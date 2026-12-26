# Slide as a WebCLAP

module.wasm is built from the original's sources, with circuit-forge's threaded toolchain in place of the original's own WCLAP target.
clap-wrapper, CHOC's web view and the native formats are not in it. `char-clap-template` is a submodule here because the original's CMakeLists.txt
downloads it at build time.

- Changes to the original's sources: `resources/page/index.html` loads IBM Plex Mono and Barlow Semi Condensed from `fonts/` instead of Google's server, so
  the page works offline and tells nobody that it was opened. The files are the unmodified ones of the fonts' own repositories.
- Sound: identical to the bit to the author's own WCLAP of v0.2.0, in fixed and random scenes at 44.1 and 48 kHz and in all five presets. States are the same bytes.
- Editor: compared with `docs/screenshot-light.png` and `docs/screenshot-dark.png` of the original. It follows the browser's light or dark scheme.
- The plugin calls itself version 1.0.0, as in the original. The bundle has the version of the tag, 0.2.0.

Doesn't work or differs:

- The five factory presets are offered through CLAP's preset discovery only, as in the original. A host without it doesn't show them, and the page has no menu for them.
- The older Slide in the author's char-wclaps repository has other parameters and another state. v0.2.0 doesn't read it, natively neither.
