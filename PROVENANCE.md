# Provenance

*Where every picture in this repository came from, who put it here, and whether the shop has approved it.
Kept so that nobody has to guess later. Fingerprints are SHA-256 of the committed bytes.*

## The shop's own files (`logos/`)

| File | Came from | Original name | Put here | Status |
|---|---|---|---|---|
| `logos/taylordwraps-logo-full-colour.png` | The shop's public Facebook page: the logo as the shop shows it | `361242735_771522771641024_7265629706370527582_n.png` (the name a Facebook save produces) | Saved by Christopher Wilson, 1 Nov 2026 | **The shop's own mark.** A web-sized save, 1037×566, not a master file |
| `logos/taylordwraps-logo-full-colour-redraw.svg` | Measured from `logos/taylordwraps-logo-full-colour.png` and drawn as vector paths on 2026-12-14 by a helper (Alfred · ClaudeCodeCLI · Anthropic [Opus-5.5]) | none (a new file) | 2026-12-14 | **A redraw for Taylor to accept or refuse.** The original stays the shop's mark |
| `logos/taylordwraps-github-avatar.png` | The shop's logo, cropped square for the `taylordwraps` GitHub organisation's picture | `taylordwraps-github-avatar.png` | Made by Christopher Wilson, 1 Nov 2026 | The shop's own mark, unchanged apart from the square crop, 1024×1024 |

```
574a0be67bc6fabadf1d7db6c0c2f4b5abdc4a3d0f91f88125e3e870013fe211  logos/taylordwraps-logo-full-colour.png
d8538c8eed73f422ec422cd0e6a6074ce90e0e8a3faf3a8eb45352e10c121f53  logos/taylordwraps-github-avatar.png
```

## Derived versions, pending Taylor's approval (`logos/derived/`)

Both were made by **Christopher Wilson with ChatGPT on 1 November 2026**, from the shop's logo above,
so the mark reads on a dark background. The brief to the tool was a dark-mode version with no redesign
and no distortion of the mark. **Taylor has not seen or approved them.** They are working versions,
kept here so they are not lost, and they become the shop's only if she says so. Until then they are
not to be presented as the shop's own artwork.

| File | Made from | Original name | Status |
|---|---|---|---|
| `logos/derived/taylordwraps-logo-dark-mode.png` | The full-colour logo, given a white outline and placed on black, 1254×1254 | `Dark Mode Taylor’d Wraps Logo.png` | **Pending Taylor's approval** |
| `logos/derived/taylordwraps-logo-inverted-white.png` | The logo reduced to one colour, white on black, 1254×1254 | `Taylord Wraps Inverted Logo.png` | **Pending Taylor's approval** |

```
335460b07f954b07f25c0594b32570f673f1a28a3b561df1a1842c53f604a52e  logos/derived/taylordwraps-logo-dark-mode.png
9d329c177969d76e42fcf8281db77e8f56fe2665d6f2b886cc31dc3510932fff  logos/derived/taylordwraps-logo-inverted-white.png
```

## The shop's logo with a clear ground (`logos/clear/`)

Made on **8 December 2026 by a helper (Alfred · ClaudeCodeCLI · Anthropic [Opus-5.5])**, for Christopher Wilson,
so the logo can sit at the foot of a printed page or on any plain page without a white box behind it. **Only the white
ground outside the logo was taken away**, filled in from the picture's edges; the white inside the letters, which the
logo's dark outline encloses, stays. The thin rim where the ground met the logo was eased so the edge stays smooth.
Nothing was redrawn or recoloured, so it reads on light and on dark pages alike. It is the shop's own mark with its
ground removed, made from the web-sized save above (not a master file).

| File | Made from | Status |
|---|---|---|
| `logos/clear/taylordwraps-logo-clear-1024.png`, `-256.png`, `-64.png` | `logos/taylordwraps-logo-full-colour.png`, its white ground taken away, cut to the logo, made square and scaled | The shop's own mark with a clear ground; the 1024 px file is a little larger than the source, so a little soft |

```
4164ae54727d8c34e6c0b81d87d6ea624ef341c9c7962653e06eed47b2170722  logos/clear/taylordwraps-logo-clear-1024.png
913142b18927bb61b66b79b5cecb14ef0938d1fc8d2e70c57f601a45893cd94a  logos/clear/taylordwraps-logo-clear-256.png
bffea747f2bc66e127749077f569b693dd9d90c8ab35cce1ec59f09ce947b487  logos/clear/taylordwraps-logo-clear-64.png
```

## This page's own pictures (`assets/`)

Not brand material. `assets/banner.svg` was drawn by the lab's `make-banner.py` on 4 November 2026
(a six-sided figure, after the hexagon in the logo, in the lab's magenta filing colour). The icons
in `assets/icons/` are [Lucide](https://lucide.dev) (ISC), see `assets/icons/LICENSE`.

## How to read this file

- **The shop's own mark** means the picture is the logo as the shop itself shows it, unaltered beyond a crop.
- **Pending Taylor's approval** means a person at the lab made it and the shop has not yet said yes.
  It can be removed, replaced or approved at the shop's word; nothing is built on it until then.
- Renamed on 4 November 2026 from the original names in the tables above; the bytes were not touched
  (the fingerprints are the same as the originals).
- A new picture gets a row here before it gets a commit. The folder of pictures this repository
  publishes on purpose is named in `PUBLIC-LANE-MEDIA.txt`.
