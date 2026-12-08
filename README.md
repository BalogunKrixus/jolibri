# Sample Sans

![Sample Sans specimen](documentation/image1.png)

Sample Sans (working name) is a display typeface where two cultures meet on the dance floor. It is designed by Christopher Balogun, a Yoruba designer from Nigeria, and Mateo España Portilla, a designer from Colombia, who set out to bring the boldness and flamboyance of both their cultures into one set of letters. Flared stems, leaning counters and a bouncing rhythm make the letters dance, and diamond punctuation adds a flourish. It is designed for headlines, posters and other large sizes, and is being developed for release on [Google Fonts](https://fonts.google.com).

![Sample Sans character set](documentation/image2.png)

## Status

Early development. Version 1.000 is the first draft: one Regular style covering basic Latin (ASCII) plus common punctuation and currency symbols. Work in progress:

- Extend the character set to [GF Latin Core](https://github.com/googlefonts/glyphsets) (accented letters for about 200 languages, including Spanish)
- Add the extra letters Yoruba needs (Ẹ ẹ Ọ ọ Ṣ ṣ Ḿ ḿ Ǹ ǹ and combining marks)
- Clean up outlines and harmonise the weight of symbols with the letters
- Choose the final family name

## Building

Fonts are built automatically by GitHub Actions on every push; download them from the Actions tab.

To build locally:

```
make build
```

This creates a Python virtual environment, installs the requirements and builds the fonts into `fonts/`. Run `make test` to check them with [Fontspector](https://github.com/fonttools/fontspector) against the Google Fonts profile, and `make proof` for HTML proofs.

## Repository layout

| Path | Contents |
| --- | --- |
| `sources/` | Editable font sources (`SampleSans-Regular.ufo`) and the build config (`config.yaml`) |
| `fonts/` | Built fonts: `ttf/` and `webfonts/` |
| `documentation/` | Specimen images, their scripts, and the Google Fonts article text |

## Changelog

**1.000 (December 2026)**
- First draft, renamed from the working title "Folio Sway"

## License

This Font Software is licensed under the SIL Open Font License, Version 1.1. This license is copied in `OFL.txt` and is also available with a FAQ at <https://openfontlicense.org>.

## Credits

Designed by Christopher Balogun and Mateo España Portilla. See `AUTHORS.txt` and `CONTRIBUTORS.txt`.
