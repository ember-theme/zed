<p align="center">
  <img src="https://embertheme.com/logo.svg" alt="Ember" width="80" />
</p>

<h1 align="center">Ember for Zed</h1>

<p align="center">
  <em>Warm graphite. Muted earth. One coral spark.</em>
</p>

<p align="center">
  <a href="https://github.com/ember-theme/ember">Palette & Docs</a> ·
  <a href="https://embertheme.com">embertheme.com</a>
</p>

---

<p align="center">
  <img src="preview/ember.png" alt="Ember preview" width="800" />
</p>

## Variants

| Variant | Background | Appearance | Style |
|---|---|---|---|
| **Ember** | `#1c1b19` — dark graphite | dark | Default, highest contrast |
| **Ember Soft** | `#242320` — lifted graphite | dark | Softer, lifted blacks |
| **Ember Light** | `#e6dac4` — warm ivory | light | Sun-bleached parchment |
| **Ember Lighter** | `#e8e4de` — pale warm gray | light | Airy, minimal contrast |

All four live in a single theme family — switch without reinstalling.

## Install

### From Zed Marketplace

1. Open Zed → `Cmd+Shift+P` → `zed: extensions`
2. Search **Ember** → **Install**
3. `Cmd+K Cmd+T` → pick `Ember` / `Ember Soft` / `Ember Light` / `Ember Lighter`

### As Dev Extension (local)

```bash
git clone https://github.com/ember-theme/zed.git
```

Then in Zed: `Cmd+Shift+P` → `zed: install dev extension` → select the cloned folder.

### Manual

```bash
mkdir -p ~/.config/zed/themes
cp themes/ember.json ~/.config/zed/themes/
# restart Zed → Cmd+K Cmd+T
```

Set a default in `~/.config/zed/settings.json`:

```json
{
  "theme": {
    "mode": "system",
    "dark": "Ember",
    "light": "Ember Lighter"
  }
}
```

## Showcase

<details>
<summary><b>Ember</b> — <code>#1c1b19</code> dark graphite</summary>

![Ember](preview/ember.png)

</details>

<details>
<summary><b>Ember Soft</b> — <code>#242320</code> lifted graphite</summary>

![Ember Soft](preview/ember-soft.png)

</details>

<details>
<summary><b>Ember Light</b> — <code>#e6dac4</code> warm ivory</summary>

![Ember Light](preview/ember-light.png)

</details>

<details>
<summary><b>Ember Lighter</b> — <code>#e8e4de</code> pale warm gray</summary>

![Ember Lighter](preview/ember-lighter.png)

</details>

---

## Palette

| Token | Dark | Light | Usage |
|---|---|---|---|
| `coral #e08060 / #b84c30` | accent | accent | Keywords, cursor, focused border |
| `olive #8a9868 / #4a6830` | string | string | Strings, created/success |
| `gold #c8b468 / #7a6820` | type | type | Types, warnings |
| `steel #7890a0 / #3a6080` | accent | accent | Links, info |
| `sage #80a090 / #386858` | hint | hint | Hints, cyan |
| `mauve #988090 / #706070` | muted | muted | Emphasis |
| `grey #706c61 / #787060` | comment | comment | Comments, muted text |



This repo is a Zed extension.


See [Developing Extensions](https://zed.dev/docs/extensions/developing-extensions).

## License

MIT — ember-theme
