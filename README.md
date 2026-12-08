# glass.js

Drop-in "liquid glass" for any element. One small script, no dependencies, no build step.

Add `data-glass` to an element and it gets a glass panel with real edge refraction, a soft blur, and optional extras: a pointer-following highlight and prism-like colour fringing. Your markup is left untouched.

By [Reload Mode](https://reloadmode.com/).

## Quick start

Load the script from jsDelivr, then mark any element:

```html
<script
  src="https://cdn.jsdelivr.net/gh/maantanas/glass@v1.2.0/glass.min.js"
  integrity="sha384-KJugNojaRY4VxS4JFSLi6v+c9jX8rmFwRs7KZvahccZ+sZHuiHeXyhqoLEqlgBgk"
  crossorigin="anonymous"
  defer
></script>

<div data-glass>Liquid glass (default)</div>
<div data-glass="frosted">Heavier blur</div>
<div data-glass="clear">No blur, strongest bend</div>
```

Give the element a `border-radius` in your CSS; the curved edge follows it.

The `integrity` hash belongs to v1.2.0 only. If you load a different version, use that version's hash, or leave out `integrity` and `crossorigin`.

## Presets

| Preset                                | Look                                   |
| ------------------------------------- | -------------------------------------- |
| `data-glass` or `data-glass="liquid"` | Light blur, strong edge bend (default) |
| `data-glass="frosted"`                | Heavier blur, softer bend              |
| `data-glass="clear"`                  | No blur, strongest bend                |

## Options

All optional. Each one overrides the preset for that element. Sizes accept rem (recommended) or px: `"3.5rem"`, `"56px"`, or a bare number, which means px.

| Attribute               | What it does                                                  |
| ----------------------- | ------------------------------------------------------------- |
| `data-glass-refraction` | Edge bend strength (`0` turns it off)                         |
| `data-glass-bezel`      | Width of the curved edge                                      |
| `data-glass-blur`       | Background blur                                               |
| `data-glass-saturate`   | Colour boost, e.g. `1.6`                                      |
| `data-glass-tint`       | Any CSS colour, e.g. `rgba(255,255,255,.1)`                   |
| `data-glass-shine`      | Highlight that follows the pointer. Off unless set (see below) |
| `data-glass-dispersion` | `0`–`1`, colour fringing at the rim, like a prism (`0` = off) |
| `data-glass-theme`      | `light`, `dark` or `auto` (see below)                         |

```html
<div data-glass="clear" data-glass-dispersion="0.6" data-glass-bezel="2rem">
  …
</div>
```

### Pointer shine

The highlight that follows the pointer is off by default. Turn it on per element:

```html
<div data-glass data-glass-shine>…</div>        <!-- the preset's strength -->
<div data-glass data-glass-shine="0.4">…</div>  <!-- your own, 0–1 -->
```

It stays off for visitors who ask for reduced motion.

### Themes

- `light`: milky glass with dark text
- `dark`: smoky glass with light text
- `auto`: follows the visitor's light/dark setting

The theme can go on the element or on any ancestor, so one attribute covers a whole page:

```html
<html data-glass-theme="auto"></html>
```

### CSS hooks

| Custom property | Used for                                                     |
| --------------- | ------------------------------------------------------------ |
| `--glass-solid` | Background shown when the visitor asks for less transparency |
| `--glass-sheen` | The light streak across the glass. Any `background-image`, or `none` to turn it off |

The library's own styles have zero specificity (`:where()`), so your CSS always wins.

## JavaScript API

```js
Glass.apply(el); // turn an element into glass (also adds data-glass)
Glass.remove(el); // undo it; restores any inline backdrop-filter you had
Glass.refresh(); // recompute every glass element
Glass.supportsRefraction; // true where real edge refraction is available
```

Elements added to or removed from the page later are handled automatically, and so are changes to their `data-glass-*` attributes.

## Browser support

| Browser                                    | Result                                                                        |
| ------------------------------------------ | ----------------------------------------------------------------------------- |
| Chrome, Edge, Opera, Arc, Brave            | Real edge refraction and colour fringing                                      |
| Safari, Firefox (and every browser on iOS) | Frosted-glass fallback, since they can't use SVG filters in `backdrop-filter` |

Themes work everywhere.

## Accessibility

- Adds no focusable or announced content.
- `prefers-reduced-transparency`: glass becomes a solid panel (`--glass-solid`).
- `forced-colors` (Windows High Contrast): glass becomes a plain bordered box.
- `prefers-reduced-motion`: the pointer-following highlight is switched off.
- Sizes are in rem, so everything scales with the visitor's font-size setting.

## Content Security Policy

The script adds a `<style>` tag and draws the edge map as a `data:` image. On a site with a strict CSP:

- add a `nonce` to the `<script>` tag (it is copied onto the `<style>` tag), or allow `style-src 'unsafe-inline'`
- allow `img-src data:`
- allow `https://cdn.jsdelivr.net` in `script-src` when loading from jsDelivr

## Shadow DOM

Elements inside a shadow root aren't found automatically. Call `Glass.apply(el)` on them; the styles and filter are added to that shadow root.

## Releasing a new version

1. Update the version number in the file header.
2. Commit, then create a GitHub release with a new tag, e.g. `v1.1.1`.
3. Point sites at the new tag: `…/gh/maantanas/glass@v1.1.1/glass.min.js`.
4. Recalculate the `integrity` hash:

   ```bash
   echo "sha384-$(openssl dgst -sha384 -binary glass.min.js | openssl base64 -A)"
   ```

Always use a tag in the URL rather than `@main`: jsDelivr caches branch links for hours, and a tag lets you update each site when you choose.

## License

[MIT](LICENSE) © 2026 [Reload Mode](https://reloadmode.com/)
