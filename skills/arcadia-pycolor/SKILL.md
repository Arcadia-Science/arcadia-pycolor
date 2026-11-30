---
name: arcadia-pycolor
description: >-
  Style Matplotlib, seaborn, and Plotly figures to comply with Arcadia Science's
  visual style guide using the arcadia_pycolor (imported as apc) package. Use
  when creating, styling, theming, recoloring, or exporting scientific figures,
  charts, or plots in a Python project that imports arcadia_pycolor / apc, or
  whenever the user wants Arcadia-branded colors, palettes, gradients, fonts
  (Atkinson Hyperlegible), or panel sizes for figures — including requests like
  "make this plot match Arcadia style", "use the Arcadia color palette", "apply
  apc styling", or "save this figure for print/web", even if the package is not
  named explicitly. Covers apc.mpl.setup/style_plot/save_figure, the apc.plotly
  equivalents, named colors (apc.aegean), palettes, gradients/colormaps
  ("apc:..."), and color-vision-deficiency checks.
metadata:
  source: arcadia-pycolor (Arcadia Science)
  style-guide: 2026 Arcadia Style Guide
---

# arcadia-pycolor (apc)

`arcadia_pycolor` styles **Matplotlib**, **seaborn**, and **Plotly** figures to match Arcadia's style guide. Always import as `apc`:

```python
import arcadia_pycolor as apc
```

If the package isn't installed: `pip install arcadia-pycolor` (requires `matplotlib>=3.7,!=3.8.0`, `plotly>=6`, Python `>=3.9`).

## The core workflow

Five steps, in this order. Steps 2 and 4 are the ones that are easy to forget.

1. **`apc.<backend>.setup()` once** per script/notebook, before plotting. Loads fonts, colors, gradients/colormaps, and the global theme.
2. **(Matplotlib) Create the figure at the panel size you'll save it at:** `plt.subplots(figsize=apc.mpl.get_figure_dimensions(size))`, using the same `size` you'll pass to `save_figure`. Plotly sets its own dimensions on save, so skip this step there.
3. **Plot normally** using Arcadia colors/palettes/gradients (see below).
4. **`apc.<backend>.style_plot(...)` per Axes/Figure**, *after* plotting, to apply the styles that can only be set on an individual plot (label capitalization, legend styling, monospaced numeric ticks, categorical axes).
5. **`apc.<backend>.save_figure(...)`** to export at an Arcadia panel size.

`<backend>` is `mpl` (Matplotlib/seaborn) or `plotly`.

### Matplotlib / seaborn

```python
import matplotlib.pyplot as plt
import arcadia_pycolor as apc

apc.mpl.setup()                          # once, at the top

fig, ax = plt.subplots(figsize=apc.mpl.get_figure_dimensions("float"))   # same size as save_figure
ax.plot([1, 2, 3], [4, 5, 6], color=apc.aegean)
ax.set_xlabel("time")                    # lowercase is fine; style_plot capitalizes it
ax.set_ylabel("signal")

apc.mpl.style_plot(ax, monospaced_axes="both")   # numeric axes -> monospaced font
apc.mpl.save_figure("fig1", size="float", filetypes=["pdf", "svg"])
```

### Plotly

```python
import plotly.express as px
import arcadia_pycolor as apc

apc.plotly.setup()                       # once, at the top

fig = px.line(x=[0, 1, 2, 3], y=[3, 1, 4, 1])
fig.update_traces(line_color=apc.rose)
apc.plotly.style_plot(fig, monospaced_axes="all")
apc.plotly.save_figure(fig, "fig1.pdf", size="float")
```

## Colors

Every named color is an attribute of the top-level module and is a `HexCode` (a `str` subclass), so pass it directly anywhere a color is expected:

```python
apc.aegean          # "#5088C5"  — primary blue
ax.scatter(x, y, color=apc.amber)
```

- **Primary / secondary** colors → data and illustrated elements.
- **Neutrals** (e.g. `apc.gray`, `apc.charcoal`) → supporting elements.
- **Text** should only be `apc.black`, `apc.white`, or `apc.charcoal`.

Display a color in a notebook by evaluating it (`apc.aegean`) to see a swatch. Full named-color list: [references/colors.md](references/colors.md).

## Palettes

Ordered groups of colors in `apc.palettes`. Index, slice, iterate, and concatenate them:

```python
apc.palettes.primary[0]          # first color (a HexCode)
apc.palettes.primary[:3]         # a new Palette
for c in apc.palettes.secondary: ...
```

Pick colors for the *number of categories* and intent, and prefer the style guide's suggested combinations for that number (page 8 of the 2026 guide) over slicing a palette. For three categories, the guide's set is aegean, amber, and canary (`[apc.aegean, apc.amber, apc.canary]`); `apc.palettes.primary[:3]` (aegean, amber, seaweed) is not equivalent, and aegean and seaweed nearly merge under tritanopia. Whatever you pick, run the CVD check below on it. Common choices: `primary`, `secondary`, `primary_ordered`, `all_ordered` (the default Matplotlib color cycle after `setup()`), and the monochromatic `*_shades` palettes (e.g. `blue_shades`) for ordered/related categories. See [references/colors.md](references/colors.md) for the full list and contents.

## Gradients (continuous colormaps)

`apc.gradients.<name>` for heatmaps, density plots, and continuous color mapping. Use a **diverging** gradient only when the data has a meaningful midpoint.

```python
import seaborn as sns

# Matplotlib/seaborn: convert to a colormap, OR use the registered "apc:" name after setup()
sns.heatmap(data, cmap=apc.gradients.blues.to_mpl_cmap())
sns.heatmap(data, cmap="apc:blues")        # equivalent; "apc:blues_r" for reversed

# Plotly:
import plotly.graph_objects as go
go.Heatmap(z=data, colorscale=apc.gradients.magma.to_plotly_colorscale())
```

Perceptually-uniform: `magma` (default), `viridis`, `verde`, `sunset`, `wine`, `lisafrank`. Monocolor: `reds`, `oranges`, `greens`, `sages`, `blues`, `purples`. Diverging (bicolor): `orange_sage`, `red_blue`, `purple_green`. Also map raw values to colors with `gradient.map_values(values)`.

## Fonts

The style guide uses **Atkinson Hyperlegible Next** (text) and **Atkinson Hyperlegible Mono** (numbers). `setup()` loads them automatically. If they aren't installed, the call prints a warning and falls back to default fonts — install both families from [Google Fonts](https://fonts.google.com/?query=atkinson+hyperlegible) to fix this.

`setup()` doesn't configure Matplotlib **mathtext**, which is how you get italic gene names and italic *n*, *p*, *r* in labels. Without this, mathtext renders in DejaVu Sans. Run it right after `setup()` whenever a figure uses `$...$` text:

```python
apc.mpl.setup()
plt.rcParams.update({
    "mathtext.fontset": "custom",
    "mathtext.it": "Atkinson Hyperlegible Next:italic",
    "mathtext.rm": "Atkinson Hyperlegible Next",
})
```

## Text in figures

Axis titles, tick labels, annotations, legend entries, and keys are prose, so the **arcadia-writing-style** skill applies to them just as it does to captions. Apply it to all figure text. The rules that come up most in figures:

- Italic statistical symbols: `$n$`, `$p$`, `$r$` (e.g. `"$n$\u00a0=\u00a030"`, a plain string so `\u00a0` is the NBSP escape).
- Non-breaking spaces (U+00A0) around `=` and `<`, and between numbers and units.
- Italic gene and species names, formatted for the organism (e.g. `r"$\it{ida4}$"` for a *Chlamydomonas* gene).
- The micro sign and SI units: `µm/s`, not `um/s` or `microns/sec`.

**The catch:** `style_plot` capitalizes any label that is entirely lowercase, so a tick label `ida4` becomes `Ida4` and `cpc1` becomes `Cpc1`. Write gene names pre-formatted in mathtext (`r"$\it{ida4}$"`): the leading `$` survives `str.capitalize()`, and the name stays lowercase and italic. Labels that start with ordinary words (`"speed (µm/s)"`) can still be written in lowercase and left to `style_plot`.

## Exporting figures

`save_figure` exports at Arcadia Creative Cloud panel sizes. `size` must be one of `"full_wide"` (1000 px), `"float"` (650 px), or `"half_square"` (490 px).

```python
apc.mpl.save_figure("plot", size="full_wide", filetypes=["pdf", "svg"], context="print")
apc.plotly.save_figure(fig, "plot.svg", size="float")
```

- Matplotlib `context`: `"web"` (72 dpi, default) or `"print"` (300 dpi).
- **Background:** the export is **transparent** by default (`setup()` sets `savefig.transparent`). That's right for a figure that will get its panel in Illustrator. A figure going straight onto a slide, a web page, or a pub needs its parchment panel, so set it on the Axes and override the export:

  ```python
  ax.set_facecolor(apc.parchment)
  apc.mpl.save_figure("plot.png", size="float", facecolor=apc.parchment, transparent=False)
  ```

  In Plotly, set `fig.update_layout(paper_bgcolor=apc.parchment, plot_bgcolor=apc.parchment)` before saving.
- Prefer **SVG** or **PDF** for figures that will be edited in Adobe Illustrator. The Matplotlib SVG export is automatically patched so Illustrator renders the fonts.

## Checking color-vision-deficiency (CVD) safety

Run these checks on the colors you actually picked for categories, every time, not just on the stock palettes. Simulate each CVD type and check that no two colors collapse together:

```python
import itertools
import numpy as np

picked = apc.Palette("picked", [apc.aegean, apc.amber, apc.canary])
apc.cvd.display_all_palette(picked)                 # eyeball deuter/protan/tritanomaly

for cvd_type in ["d", "p", "t"]:
    sim = apc.cvd.simulate_palette(picked, cvd_type=cvd_type)
    ucs = [np.array(c.to_cam02ucs()) for c in sim]
    closest = min(np.linalg.norm(a - b) for a, b in itertools.combinations(ucs, 2))
    print(cvd_type, round(closest, 1))              # CAM02-UCS distance; low single digits = hard to tell apart
```

For comparison, `apc.palettes.primary[:3]` has a closest pair of about 5 under tritanopia (aegean and seaweed), while aegean, amber, and canary stay above 12 for all three types. If a pair collapses, switch to the guide's suggested set for that number of categories, or add a second cue (marker shape, line style, direct labels).

Gradients: `apc.cvd.simulate_gradient(apc.gradients.blues, cvd_type="d")`. Full API: [references/api.md](references/api.md).

## Contrast of light data colors

On parchment, the light data colors fall below WCAG's 3:1 minimum for graphical marks: amber (`#F28360`) is about 2.4:1 and canary (`#F7B846`) about 1.7:1. Give light-colored marks a thin edge in the darker shade of the same family so they stay visible: amber → `apc.dragon` (4.2:1), canary → `apc.umber` (4.6:1).

```python
ax.scatter(x, y, color=apc.canary, edgecolor=apc.umber, linewidth=0.75)
ax.bar(groups, means, color=apc.amber, edgecolor=apc.dragon, linewidth=0.75)
```

The `*_shades` palettes in [references/colors.md](references/colors.md) list each family from dark to light.

## Gotchas

- **Create Matplotlib figures at the panel size you save them at.** `save_figure` doesn't resize the figure; it saves a fixed, panel-sized bounding box from whatever figure exists. A figure made with a bare `plt.subplots()` (matplotlib's default 6.4 × 4.8 in) ends up with its content bunched to one side of the panel and a large empty area. Always use `plt.subplots(figsize=apc.mpl.get_figure_dimensions(size))` with the same `size` as `save_figure`.
- **Exports are transparent by default.** Pass `facecolor=apc.parchment, transparent=False` (and set `ax.set_facecolor(apc.parchment)`) when the figure won't get its panel in Illustrator. See Exporting figures.
- **Call `setup()` exactly once, before plotting; call `style_plot()` after plotting** on each Axes (Matplotlib) or Figure (Plotly). Skipping `style_plot` leaves labels uncapitalized and numeric ticks in the wrong font.
- **`"apc:<name>"` colormap/color strings only resolve after `setup()`** has run.
- **Use named colors, never hardcoded hex.** The library's hex values are the source of truth for code and match the printed 2026 guide; referencing `apc.<name>` always stays correct.
- **`monospaced_axes` is for numeric axes** (numbers use the mono font per the guide); **`categorical_axes` is for category axes** (removes ticks, adjusts padding). In Plotly, `monospaced_axes` also adds thousands separators to numeric ticks.
- **Axis selector values differ by backend.** Matplotlib `style_plot`: `"x"`, `"y"`, `"both"`, `"all"`, `None`. Plotly `style_plot`: `"x"`, `"y"`, `"z"`, `"xy"`, `"yz"`, `"xz"`, `"xyz"`, `"all"`, `None`, plus `row`/`col` for subplots.
- **Capitalization only applies to all-lowercase strings** — pre-capitalized or acronym labels are left untouched, so write ordinary labels in lowercase and let `style_plot` handle them. It also capitalizes lowercase gene names (`ida4` → `Ida4`), so write those pre-formatted as mathtext (`r"$\it{ida4}$"`). See Text in figures.
- **Mathtext falls back to DejaVu Sans** unless you set the `mathtext.*` rcParams after `setup()`. See Fonts.
- **Defaults after `setup()`:** the color cycle is `palettes.all_ordered` and the default image colormap is `magma`.
- **Avoid `matplotlib==3.8.0`** (a `LinearSegmentedColormap` bug); the package pins around it.

## Reference files

- [references/colors.md](references/colors.md) — every named color, palette, and gradient with hex codes and contents.
- The **arcadia-writing-style** skill — conventions for all text inside figures (labels, ticks, annotations, keys).
- [references/api.md](references/api.md) — full function/method reference for `apc.mpl`, `apc.plotly`, `apc.cvd`, `apc.plot`, and the `HexCode` / `Palette` / `Gradient` classes.
