# umbruch-matplotlib

A Matplotlib backend that renders plots to PDF or PNG using
[umbruch](https://github.com/manuel-rhdt/umbruch). Text and math are laid out by umbruch.
HTML is the native label format, and Matplotlib's `$...$` math is converted to MathML.
It talks to umbruch through the `umbruch` package (`umbruch.Server`, version 0.8.0 or later);
the executable comes with the package, and `$UMBRUCH` or `PATH` override it.

```python
import matplotlib
matplotlib.use("module://umbruch_matplotlib")
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
ax.set_xlabel("time <i>t</i> (ms)")
ax.set_title(r"$\hat\rho_{ij}=\frac{a}{b}$")
fig.savefig("fig.pdf")
```

Install with `pip install .[math]` (the `math` extra pulls in `latex2mathml`).

### Text, HTML and math

All text is interpreted as HTML fragments by default, including titles, axis and tick
labels, annotations and legends. Use ordinary HTML syntax: italic and bold text,
superscripts/subscripts, inline styles, entities (such as `&nbsp;`) and native MathML.

```python
ax.set_title("The <b>optimal</b> response<br><small>Experiment &amp; model</small>")
ax.set_xlabel("Time <i>t</i> (s)")
ax.set_ylabel("Concentration c<sub>0</sub>")
ax.annotate("<math><mi>α</mi><mo>+</mo><mi>β</mi></math>", xy=(0.5, 0.5))
```

HTML is parsed as HTML5 and normalized to XHTML for the intermediate SVG. The
backend is intended for inline label markup, not arbitrary block-level HTML
documents. Use `<br>` for explicit line breaks within styled text. Umbruch
measures each line separately and preserves the inline styling across those
breaks. Literal `\n` is still split by Matplotlib before it reaches the
backend: markup spanning such a newline will not retain its styling on the
next line. Matplotlib's automatic wrapping (`wrap=True`) is not designed for
HTML markup and should not be used with it.

For literal strings (especially data-derived text containing angle brackets
or HTML entities), escape them with the standard library:

```python
from html import escape
ax.set_title(escape("x<y and A&B"))
```

Alternatively, set `umbruch_matplotlib.config.text_mode = "plain"` to treat
all labels as literal text while still supporting Matplotlib's `$...$` math:

```python
import umbruch_matplotlib
umbruch_matplotlib.config.text_mode = "plain"   # default: "html"
ax.set_title("x<y and A&B")
```

MathText retains Matplotlib's `parse_math` behavior and is converted only
in text, not inside HTML tag attributes or native MathML. Use an HTML entity
(`&#36;`) for a dollar sign in HTML when it should not participate in
Matplotlib's math delimiter detection. Native MathML does not require the
optional `latex2mathml` dependency.

**Migration from earlier versions:** HTML is now the default instead of
requiring an explicit `rich(...)` call. The old `rich()` helper remains as
an identity function for source compatibility in HTML mode; it is no longer
needed. Escape literal markup or use plain mode when migrating existing
plots. HTML input is interpreted as markup, not sanitized untrusted text.

`savefig("fig.png")` is rasterized by umbruch as well: the same laid-out page as the PDF, painted
at the figure's `dpi` (96 dpi is only umbruch's default, Matplotlib's is used), so the image has the
same layout, the same rich text and the same math as the PDF and nothing falls back to Matplotlib's
Agg. The page background is the figure's facecolor, so a transparent figure comes out with an alpha
channel. One page per file — a figure is one page — and a `dpi` that needs more than 16.7 million
pixels in total (the raster backend's limit) is an error.

### In Jupyter

There is no interactive canvas, so a figure is shown by rendering it: `plt.show()` hands the open
figures to the notebook's own `show()`, which prints them through this backend's `print_png` (and
closes them as the notebook is configured to), so a figure is never shown twice. A plotting command
on its own is enough — the canvas' `draw_idle` tells the notebook that something changed, which is
what makes it flush the figure at the end of the cell, as with any other backend.

The order matters, because `%matplotlib inline` switches the backend to `matplotlib_inline` (Agg) —
whatever runs last wins:

```python
%matplotlib inline                                          # registers the notebook's hooks
import matplotlib
matplotlib.use("module://umbruch_matplotlib")               # and then use umbruch
matplotlib.get_backend()                                    # must say module://umbruch_matplotlib
```

Running the magic *after* `matplotlib.use(...)` throws the backend back to `inline`, and a stale
`MPLBACKEND`/kernel does the same. `%matplotlib module://umbruch_matplotlib` also selects the
backend, but then the notebook has no flush hook, so a cell needs `plt.show()`. Without any
`%matplotlib` nothing displays figures at all — IPython's rule, not the backend's.

To keep exploring with a fast backend and render only the final file with umbruch, leave the
notebook's backend alone and save with `fig.savefig("fig.pdf", backend="module://umbruch_matplotlib")`;
matplotlib hands the figure its Agg canvas back afterwards.

The backend builds on parts of Matplotlib's SVG renderer that are not public API. It is tested with Matplotlib 3.9, 3.10 and 3.11 (CI runs the oldest and the newest), and on import it checks that the parts it needs are there, naming what is missing otherwise.

Unsupported features raise instead of falling back to Matplotlib's own text rendering:
`text.usetex`, and TeX that cannot be converted to MathML.

Fonts come from Matplotlib: for every text, the font file that `font_manager.findfont` picks (including fonts added with `fontManager.addfont`) is sent to umbruch as an `@font-face` with a `data:` URI, so the PDF uses the face Matplotlib measured, with real italic and bold faces, and nothing depends on umbruch seeing the system's fonts. Styled markup inside an HTML label (`<b>`, `<strong>`, `<i>`, `<em>`) is set in the bold and italic faces of the *same* family: when a text has any, the family's bold, italic and bold-italic faces are sent along and all of them carry one `@font-face` family name, which is what CSS font matching needs (it never leaves the first family). The families of the text follow as CSS fallbacks. Measuring sends each face once, as the style sheet that umbruch remembers (`Server.set_stylesheet`, which needs umbruch 0.5.3). The SVG that is rendered to PDF still carries its own `@font-face` rules, because it is the same SVG that `savefig("x.svg")` writes. Variable fonts are drawn in their default instance, and from a `.ttc` only the first face is read.

Setting fonts up is therefore Matplotlib's own business:

```python
import matplotlib
from matplotlib import font_manager
matplotlib.rcParams["font.family"] = "DejaVu Serif"                                # every text
font_manager.fontManager.addfont("/path/to/MyFont.ttf")                            # a file Matplotlib does not scan
ax.set_xlabel("mono", fontproperties=FontProperties(fname="/path/to/Mono.ttf"))    # one text
umbruch_matplotlib.config.math_font = "Cambria Math"                               # a family with a MATH table, or a path
```

`pdffonts` (or pymupdf's span fonts) then shows exactly the faces that were sent: `DejaVuSerif`,
`DejaVuSerif-Bold` and `DejaVuSerif-Italic` for the family above, `CambriaMath` for that math font. A
script that the chosen face lacks falls back to the fonts built into umbruch (Thai →
`NotoSansThai-Regular`, CJK → Noto CJK, …); only a glyph that no font has is reported as a
`no font has …` warning, which names the characters.

Tick labels with exponents (`10^3`, `1×10^-4`) are set as text with superscripts in the label font, not as math. Math in `$...$` is converted to MathML and set in STIX Two Math by default. `mathtext.fontset = "cm"` selects Latin Modern Math, and `umbruch_matplotlib.config.math_font` takes the family of any OpenType math font that Matplotlib finds (for example `"Libertinus Math"`, sent to umbruch like the text fonts) or the path of a font file; it needs a font with an OpenType MATH table. Gouraud triangles (`pcolormesh`/`tripcolor` with `shading="gouraud"`) are written as one compact `<g data-umbruch-mesh="gouraud">` element with shared vertices that umbruch paints as a single native shading (an umbruch extension of SVG that nothing else draws; it needs a umbruch that reports `mesh_gouraud`). `config.gouraud = "subdivide"` draws them as flat triangles and `"stock"` uses Matplotlib's gradient emulation, for other renderers, and `"auto"` picks the native mesh when it is possible. A native mesh needs one alpha for the whole mesh (otherwise it raises), and no Gouraud mode works in a wide colour space yet, see below.

### Wide-gamut colours

Matplotlib has no colour management: every RGB value (colours, colormaps, image pixels) is three numbers in [0, 1]. Say which space they are in, and umbruch writes the PDF in that space:

```python
umbruch_matplotlib.config.color_space = "display-p3"   # or fig.savefig(..., color_space="display-p3")
ax.plot(x, y, color=(0.1, 0.9, 0.3))                   # these numbers are Display P3
```

The spaces are those of CSS Color 4: `srgb` (the default), `display-p3`, `a98-rgb`, `prophoto-rgb` and `rec2020`. Painted colours (fill, stroke, text, hatches) are written as `color(display-p3 r g b)` from Matplotlib's float values, without the rounding to 1/255 of stock SVG; no hex colour is left in the SVG. Raster images are 8 bits per channel as Matplotlib makes them. (Matplotlib's own gradient emulation for Gouraud triangles, `config.gouraud = "stock"`, is gone: it only wrote hex colours.)

Everything Matplotlib itself supplies as sRGB (names like `"red"`, hex colours, the default colour cycle, the built-in colormaps) is then misread as P3 numbers. Convert it: `convert_color("tab:blue", dst="display-p3")` and `convert_cmap("viridis", dst="display-p3")` return values in the target space, clipped to its gamut.

Raster images (`imshow`, rasterised artists) get an ICC profile of the space in their PNG, which umbruch uses as the colour space of the image. Gouraud shading (`shading="gouraud"`) raises `NotImplementedError` in a wide space for now, because umbruch paints meshes in sRGB; use `shading="flat"` or `"nearest"`.

## Examples

HTML rich text: inline markup for italics, bold, sub- and superscripts, colour and size, in titles, labels, tick labels and annotations.

![Rich text](docs/rich_text.png)

Math is laid out as MathML with STIX Two Math, with correct operator spacing and function application, and can be mixed with rich text.

![Math](docs/math.png)

A larger figure with hatching, gradients, colour bars, annotations, and math and rich text in titles, labels and legends. The output is a vector PDF whose text stays selectable.

![Showcase](docs/showcase.png)

The scripts are in `examples/`. `python -m examples.make_images` re-renders the PNGs (needs `pdftoppm` and an `umbruch` binary on `$UMBRUCH` or the path).

Tests: `pytest tests`.

## License

MIT, see `LICENSE`.
