# sunshine-art-ferruginea

Artwork of **Ferruginea**, the Sun of [SunshineOS](https://github.com/tak0dan/SunshineOS) whose command-line tools are written in Rust.
Identity: red, rusted orange, orange, gray and rust.

| File | What |
|---|---|
| `logo.svg`, `logo.png` (512), `logo-256.png`, `logo-mono.svg`, `logo-mono.png` | the mark: an iron unit cell seen along its diagonal (three faces, nodes at the corners). Not the Rust project's logo or mascot |
| `wallpaper-1..5-{3840x2160,1920x1080}.jpg` | 1 patina, 2 the Gate (an arch opening; this is the one set as login and default wallpaper), 3 orbits, 4 emblem, 5 dawn |
| `fastfetch.txt` | the logo as truecolor half blocks for fastfetch |
| `palette.json` | hue anchors, the five tonal ramps (50 to 950) and the Sun's colour and accent |

Everything is procedural and deterministic: no stock art, no external service.
Regenerate with `tools/make-ferruginea-art.py OUTDIR` from the SunshineOS repository (Python with Pillow and numpy, `rsvg-convert`,
and the design maths).
Hue anchors are measured rather than chosen: red is the hue of sRGB red, orange of CSS orange, rust of the iron-oxide pigment `#b7410e`,
rusted orange is half way between rust and orange; ramps come from the design maths, sizes from one ratio, the square root of two.
The child Sun Sangvinius overrides the anchors, not the generator.

Images: [SunshineOS Image License](LICENSE). The package `sunshine-art-ferruginea` in SunshineOS installs these files.
