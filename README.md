# hue / match

A single-file web tool that finds the closest UK paint colours to a CIELAB (L\*a\*b\*) value.

- **Libraries:** 1,016 Dulux UK colours and 1,968 B&Q GoodHome mixing colours (catalogue snapshot: 27 August 2026).
- **Method:** official hex swatches are treated as sRGB, converted to CIELAB (D65, or D50 via Bradford adaptation, 2° observer) and ranked against your input with CIEDE2000.
- **Private:** runs entirely in the browser, with no network requests.

Open `index.html` in a browser. No build step is needed.

> Results are digital estimates from on-screen swatches, not measured paint data. Always check a physical tester. This project is independent of Dulux and B&Q.
