> **Unofficial: set up by a friend, not by Taylor'd Wraps.** It is still finding its fit with what the shop is doing, and becomes the shop's only if the shop takes the keys. The shop's own site,
> <https://taylordwraps.com>, is the real one. One word from the shop hands this home over or takes it down.

<!-- readme-standard: 2026-11-02 -->
<div align="center">

<img src="assets/banner.svg" width="100%" alt="Taylor'd Wraps brand assets: a six-sided figure draws itself, the hexagon from the shop's logo, and its corners arrive one by one.">

# Taylor'd Wraps brand assets

*The shop's logo files, kept ready: the marks as they are, not a redesign. Nothing here is final until Taylor says so.*

[![Marks](https://img.shields.io/badge/Marks-all_rights_reserved-ec4899?style=flat-square)](./LICENSE)
![Wording](https://img.shields.io/badge/Wording-draft-9d174d?style=flat-square)
[![Live](https://img.shields.io/badge/Live-taylordwraps.com-be185d?style=flat-square)](https://taylordwraps.com)
![For](https://img.shields.io/badge/For-The_shop%2C_its_customers_and_press-64748b?style=flat-square)

<img src="assets/icons/map-pin.svg" width="16" height="16" alt=""> **You are here:** Taylor'd Wraps › `brand-assets` · public · `main` is the working branch

</div>

## <img src="assets/icons/compass.svg" width="24" height="24" alt=""> TL;DR

1. <img src="assets/icons/shapes.svg" width="16" height="16" alt=""> **What this is.** The shop's logo and GitHub avatar, two dark-background versions made from the logo, and plain guidance on using them. Kept ready by a friend's lab as a gift; the shop decides what stays here and is welcome to reshape it.
2. <img src="assets/icons/users-round.svg" width="16" height="16" alt=""> **Who it is for.** The shop's own people, its customers and press: anyone who needs to say who did a wrap.
3. <img src="assets/icons/footprints.svg" width="16" height="16" alt=""> **Do this first.** Read [`BRAND-GUIDELINES.md`](BRAND-GUIDELINES.md). Use the files in `logos/` unmodified. Anything under `logos/derived/` is a working version that waits for Taylor's approval.

> **A draft, not the shop's own wording and not legal advice.** The licence and trademark text here
> follows a shape other organisations in the lab's care use and has not been reviewed by a lawyer.
> Nothing here claims the shop's endorsement until the shop says so.

## <img src="assets/icons/tags.svg" width="24" height="24" alt=""> Who owns the marks, and what may be done

**Taylor'd Wraps**, its logo and its taglines belong to **Taylor'd Wraps** (Warminster, PA). No
registration is claimed in these files.

- **You may** use the name factually, for example to say who did a wrap.
- **Customers and press** may use the logo as [`BRAND-GUIDELINES.md`](BRAND-GUIDELINES.md) describes.
- **Everything else needs the shop's permission first:** merchandise, partnerships, commercial use,
  modified versions. Reach the shop through [taylordwraps.com](https://taylordwraps.com).

## <img src="assets/icons/files.svg" width="24" height="24" alt=""> What's here

```
brand-assets/
├── README.md                  ← you are here
├── BRAND-GUIDELINES.md        ← how to use (and not use) the marks
├── LICENSE                    ← all rights reserved (draft wording)
├── TRADEMARKS.md              ← the name, logo and taglines (draft wording)
├── PROVENANCE.md              ← where every picture came from, and its approval status
├── PUBLIC-LANE-MEDIA.txt      ← the folder of pictures this repository publishes on purpose
├── logos/                     ← the shop's own files
│   ├── clear/                 ← the shop's logo with its white ground taken away
│   └── derived/               ← versions made from the logo, pending Taylor's approval
└── assets/                    ← this page's banner and icons, not brand material
```

| File | What it is (verified ✅ / to check ⏳) | Status |
|---|---|---|
| `logos/taylordwraps-logo-full-colour.png` | ✅ Full-colour logo on white, 1037×566, from the shop's Facebook page. ⏳ A social-media save, not a master file | The shop's |
| `logos/taylordwraps-logo-full-colour-redraw.svg` | ⏳ A vector redraw of the full-colour logo, drawn by hand on 2026-12-14 by a helper (Alfred · ClaudeCodeCLI · Anthropic [Opus-5.5]), for Taylor to accept or refuse; **the original stays the mark**. Flat colours, as in the logo; the white page round it is left out | A helper's redraw of the shop's logo |
| `logos/taylordwraps-github-avatar.png` | ✅ Full-colour logo on white, square, 1024×1024: the GitHub organisation's picture | The shop's logo, cropped square |
| `logos/clear/taylordwraps-logo-clear-1024.png`, `-256.png`, `-64.png` | ✅ The full-colour logo with a clear ground, square: only the white outside the logo is gone, so it sits on any plain page, light or dark (2026-12-08) | The shop's logo, ground removed |
| `logos/derived/taylordwraps-logo-dark-mode.png` | ✅ Full-colour logo with a white outline on black, 1254×1254 | **Derived, pending Taylor's approval** |
| `logos/derived/taylordwraps-logo-inverted-white.png` | ✅ One-colour white logo on black, 1254×1254 | **Derived, pending Taylor's approval** |

The four above `logos/clear/` are flattened PNGs with no transparency; the three in `logos/clear/` have a clear ground. The two under `logos/derived/` were made by
Christopher Wilson with ChatGPT on 1 November 2026 from the shop's logo, so the mark reads on dark
backgrounds. They are not the shop's own artwork until Taylor says they are; until then, use them
only where a dark background needs the mark, and say they are working versions. The story of each
file, with its fingerprint, is in [`PROVENANCE.md`](PROVENANCE.md).

## <img src="assets/icons/files.svg" width="24" height="24" alt=""> The phone icon: what is live, and how to pick again

Since 17 December 2026 (Christopher: "shall be applied and we can alway show a history and revert to pick again"),
`taylordwraps.github.io` shows a phone icon of its own, and gives Android a picture to fill its shape (`manifest.webmanifest`).
Both offers are kept here, in [`logos/phone/`](logos/phone/), at 180, 192 and 512 px:

- **live:** `logo-on-white-*.png`: the shop's logo on white, the ground it was designed on (light by default, as Taylor designed it);
- **kept:** `dark-mode-logo-*.png`: the shop's own dark-mode logo (`logos/derived/taylordwraps-logo-dark-mode.png`) on its black.

**To pick again,** copy the other offer over the house's four files, in `taylordwraps.github.io`: its `-180.png` over
`apple-touch-icon.png`, its `-192.png` over `icon-192.png`, and its `-512.png` over both `icon-512.png` and
`icon-maskable-512.png`. Nothing else changes. **What was there before:** before 17 December 2026 the house named no phone icon (a phone showed a screenshot of the page); the tab was, and still is, the car tile (`assets/favicon.svg` in the house), since the logo is too wide to read at 16 px. Every choice here waits on
Taylor's word.

## <img src="assets/icons/layers.svg" width="24" height="24" alt=""> Palette

**The logo.** Sampled from the PNGs above, so close rather than official; a master file or the shop's
print specs would settle them.

| Colour | HEX |
|---|---|
| Cyan | `#26AFEE` |
| Magenta | `#EB278E` |
| Yellow | `#FEF016` |
| Key (the hexagon) | `#363534` |
| Lettering outline | `#292929` |
| Lettering fill | `#FAFBFA` |

**The shop's website,** [taylordwraps.com](https://taylordwraps.com): raspberry `#B00069`, black and
white, set in Helvetica.

The logo's script lettering is part of the drawing; its typeface isn't recorded here.

The magenta on this GitHub organisation's own pages (`#ec4899`, also this page's banner) is a filing
colour from the lab, not a brand colour.

<a id="roadmap"></a>
## <img src="assets/icons/list-checks.svg" width="24" height="24" alt=""> Roadmap

Whenever the shop likes, and only if it likes:

- [ ] Read and correct the wording here.
- [ ] Say yes, no, or "change this" to the two files under `logos/derived/`.
- [ ] Swap the PNGs for the shop's master files, with descriptive names (e.g. `taylordwraps-logo-full-colour.svg`).
- [ ] Confirm official colours and typography.

## <img src="assets/icons/file-text.svg" width="24" height="24" alt=""> License

- **Everything here is all rights reserved**, see [`LICENSE`](LICENSE). Please ask before reproducing or redistributing.
- **Name, logo and taglines:** see [`TRADEMARKS.md`](TRADEMARKS.md).
- Both are drafts kept ready for the shop, which is free to change them. Not legal advice.

## <img src="assets/icons/git-pull-request.svg" width="24" height="24" alt=""> Suggest a change

Noticed something? Open an [issue](../../issues) or a pull request against `main`; a person with the role merges with a merge commit, and the ownership, licence and trademark wording is the shop's to settle. Not on GitHub? Reach the shop through [taylordwraps.com](https://taylordwraps.com).

<sub>This front door follows the living [README standard](https://github.com/drasticstatic/my-template/blob/main/README-STANDARD.md). Copy it, improve it. Icons: Lucide (ISC), see <code>assets/icons/LICENSE</code>. The logo files are all rights reserved, see <code>LICENSE</code>.</sub>
