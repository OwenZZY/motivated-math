# TeXShop engine

`LaTeXmk-clean.engine` is the shared TeXShop engine for these notes.

It runs `latexmk` with `pdflatex`, puts auxiliary files in `build/`, keeps the
PDF in the project root, halts at the first LaTeX error, and emits a compact
error block that TeXShop's **Goto Error** can parse.

## Install / update

Run from the repository root:

```bash
ln -sfn "$PWD/texshop/LaTeXmk-clean.engine" \
        "$HOME/Library/TeXShop/Engines/LaTeXmk-clean.engine"

defaults write TeXShop DefaultCommand -int 2
defaults write TeXShop DefaultEngine -string "LaTeXmk-clean"
```

`DefaultCommand = 2` selects TeXShop's **User Engine** mode; only then does
TeXShop read `DefaultEngine`.

Restart TeXShop after changing the defaults. Existing documents may keep their
previous engine until selected again or until the file's `% !TEX TS-program`
magic comment takes effect.
