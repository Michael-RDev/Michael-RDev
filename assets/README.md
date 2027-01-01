# Profile assets

The work experience logos are stored here so the profile does not depend on a third-party image service.

| Original asset | Source |
| --- | --- |
| `logos/nasa.svg` | [NASA insignia from NASA’s Horizon Design System](https://github.com/nasa/hds-core/blob/c313377e4b681d291aa6fd3b7cf0cbee9ffcfad8/src/assets/img/nasa-branding/nasa-logo.svg) |
| `logos/nasa.png` | [NASA insignia from NASA’s website](https://www.nasa.gov/wp-content/themes/nasa/assets/images/nasa-logo@2x.png) |
| `logos/lockheed-martin.svg` | [Lockheed Martin logo on Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Lockheed_Martin_logo_(2011%E2%80%932022).svg), matching the star and wordmark in the supplied reference |
| `logos/scc-soft-computer.svg` | [SCC Soft Computer's official website SVG](https://www.softcomputer.com/wp-content/uploads/2024/07/logo-scc.svg) |

The README uses NASA’s full-color SVG unchanged in both themes. The original PNG remains available for existing links.

The Lockheed Martin and SCC Soft Computer source SVGs were retrieved September 21, 2026 and are preserved unchanged. Logos belong to their respective owners; Wikimedia labels the Lockheed Martin artwork as a public-domain text logo.

The four SVGs in `experience/` contain only the company logos. These variants use blue artwork (`#79b8ff` on dark backgrounds, `#2463a6` on light backgrounds), centered positioning, and transparent backgrounds. They contain no external images, fonts, or scripts. The README selects a variant using GitHub-supported `<picture>` elements.

When replacing a logo with theme variants, update both theme variants and the corresponding image's `alt` text in the main README.
