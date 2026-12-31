# IHME slides style

This is a LaTeX Beamer replica of the IHME powerpoint template.

To start, you will need to install
[Archivo](https://fonts.google.com/specimen/Archivo) font.
And you can use [example.tex](example.tex) as starting point for your project.

## Setup

Copy `beamerthemeihme.sty` and the `_static` folder (it contains the logo images
used by the theme) next to your `.tex` file, and load the theme with
`\usepackage{beamerthemeihme}`.

If you keep the images somewhere else, define `\ihmeassetdir` (with a trailing
slash) before loading the theme:

```latex
\newcommand{\ihmeassetdir}{path/to/images/}
\usepackage{beamerthemeihme}
```

Monospaced text uses Menlo when it is available (macOS), and falls back to
DejaVu Sans Mono, which ships with TeX Live, on other systems.

## Examples

<img src="_static/example-1.png" width="512">

<img src="_static/example-2.png" width="512">

<img src="_static/example-3.png" width="512">

<img src="_static/example-4.png" width="512">

## Resources

### LaTeX IDE
We use VSCode with [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) extension.
Since we are using `fontspec` and customized font, we will need to compile with `lualatex` or `xelatex` engine, and
here we prefer `lualatex`. To use `lualatex` in the first line of `.tex` file we add `% !TEX program = lualatex` [magic comment](https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile#magic-comments),
and in the VSCode settings, we need to specify [`"latex-workshop.latex.build.forceRecipeUsage": false`](https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile#latex-workshoplatexbuildforcerecipeusage).

### Command line
You can also compile without an IDE by calling `lualatex` directly. Run it from the
folder that contains your `.tex` file, `beamerthemeihme.sty` and the `_static` folder:

```bash
lualatex example.tex
lualatex example.tex
```

The second run is needed to pick up the PDF bookmarks and any cross-references;
the result is `example.pdf` in the same folder.

If you use the references slide, run `biber` in between:

```bash
lualatex example.tex
biber example
lualatex example.tex
lualatex example.tex
```

If `lualatex` complains that the Archivo font cannot be found, check that it is visible
to LuaTeX, and refresh the font database after installing it:

```bash
luaotfload-tool --find="Archivo"
luaotfload-tool --update
```

### Install Fonts on a Mac
To install a font on a mac, please download the font files (usually in `.ttf` or `.otf`) and drag them in **Font Book**.
For more details please check [here](https://support.apple.com/guide/font-book/install-and-validate-fonts-fntbk1000/mac#:~:text=In%20the%20Font%20Book%20app,to%20the%20Font%20Book%20window.).

### Bibliography
To add a references slide, uncomment the `biblatex` lines in [example.tex](example.tex)
and point `\addbibresource` to your `.bib` file. The example uses the `biber` backend,
so the build needs to run `biber` between the `lualatex` runs (see [Command line](#command-line));
`latexmk -lualatex` does this automatically.
