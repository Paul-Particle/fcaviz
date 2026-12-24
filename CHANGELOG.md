# Changelog

## 0.4.0

Adds the colours the colour-by-emphasis rules call for and matches the lcox-steel decks' look.

- **New colours that sit with the palette** (not brand colours): `desaturated_blue`
  (#4B7095) for comparison items, `desaturated_green` (#728D74) for a comparison
  next to a green second item, and the last-resort `illegal_orange` (#D07E41) and
  `illegal_violet` (#7B699E).
- **`fca_colorway` matches the decks:** its fifth colour is `gray` (was `dark_gray`),
  and it continues with `turquois, illegal_orange, illegal_violet`, so charts with
  eight to ten series no longer repeat colours.
- **The look-here diamond** is 1.3 times the template's marker size (was twice) and
  has the template's white marker edge (was edgeless);
  `add_look_here_marker(..., edge_color=...)` changes the edge.
- README: comparisons take `desaturated_blue` first, the dark grey is `very_dark_gray`, the blue-green-yellow
  three-step scale, the four equal bar colours by name, and notes on colour vision deficiency.

## 0.3.0

Changes the default look of existing charts: colour now follows emphasis.

- **New default colour cycle.** `fca_colorway` is now `highlight_blue, fca_blue,
  sand_yellow, green, dark_gray, blue_black, magenta_red` (was `fca_blue, gray,
  light_blue, very_dark_gray, turquois, blue_gray`). A single series is
  `highlight_blue`.
- **White marker edges.** Scatter markers get a white edge of about a quarter of the
  radius (1 px standalone, 1.5 px on slides). New `light_marker_edge_color` and
  `dark_marker_edge_color` (black-ish, for charts with yellow markers).
- **`add_trace_label(..., font_color=...)`** for light chips such as `sand_yellow`.
- README and module docs describe the colour-by-emphasis rules.

## 0.2.1

- **`fca_colormap` renders in colour everywhere.** Its rgb() strings are now 0-255
  (from the unchanged 0-1 `cm_data`). The 0-1 strings rendered near-black on plotly 7,
  and on plotly 6 for markers using the layout default. Where they did render, output
  is pixel-identical.

## 0.2.0

Changes the default look of existing charts.

- **Brand dot off by default.** `apply_header(..., show_dot=True)` turns it on per
  chart, `fcaviz.style.SHOW_DOT = True` for a whole project. Without it, title and
  subtitle sit flush left.
- **New default colour cycle.** `fca_colorway` is now `fca_blue, gray, light_blue,
  very_dark_gray, turquois, blue_gray`: blues and greys interleaved, no
  `highlight_blue` (add it for contrast in busy charts).
- **Marker cycle.** Scatter traces cycle circle, diamond, square, triangle-up
  (`fca_marker_symbols`).
- **`fca_colormap` is the default for every colorscale**, in `go.*` traces and
  plotly express. New `sample_fca_colormap(n)` for discrete shades.
- **Slide profile.** New `fca_slide_template`, registered as `"fca_slide"`:
  heavier lines (4.5 px), bigger markers and fonts, larger bottom margin.
- **New helpers.** `add_look_here_marker` (large highlight-blue diamond) and
  `build_thin_plus_marker` (thin "+").
- **Header API.** `header_geometry` now takes the figure as its first argument and
  reads sizes from the figure's template; `apply_header` raises if the figure has
  no fca template. `margin_b` is optional and defaults to the template's.
  Standalone line width is explicit at 2 px.
- Requires plotly >= 5.24.
