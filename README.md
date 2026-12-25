# svgo-blood

Makes SVG files smaller without changing how they look. One small program, no Node.js. It is a port of the safest parts of [SVGO](https://github.com/svg/svgo) to [Blood](https://github.com/anomalyco/blood).

Blood is pre-alpha, so expect to need the exact version below.

> **Not a full copy yet.** This first version does part of what SVGO does. The goal is an exact copy, and the missing parts
> are listed below.

## Build

With Blood 0.0.23:

```sh
blood build svgo.main -o svgo-blood
blood test
```

## Use

```sh
svgo-blood icon.svg                   # rewrite the file
svgo-blood icon.svg -o small.svg      # write another file
svgo-blood -r -f icons -o out         # a folder and the folders in it
svgo-blood - -o - < icon.svg          # standard input to standard output
svgo-blood --multipass -p 2 icon.svg  # repeat until nothing is saved, 2 digits
```

`svgo-blood --help` lists all options and `--show-plugins` lists the steps. A file that can't be read as XML is reported with its line and column and left as it is; the exit code is then 1.

## What it does

These steps of SVGO's default preset: `removeDoctype`, `removeXMLProcInst`, `removeComments`, `removeMetadata`, `removeEditorsNSData`, `cleanupAttrs`, `cleanupNumericValues`, `convertColors`, `removeUnknownsAndDefaults` (default and inherited values only), `removeNonInheritableGroupAttrs`, `cleanupEnableBackground`, `removeEmptyText`, `convertEllipseToCircle`, `convertPathData` (without applying transforms), `removeEmptyAttrs`, `removeEmptyContainers`, `removeUnusedNS`, `removeDesc`.

## What is different

- Without `-p` it keeps 3 fraction digits, and more if the image is shown much enlarged, such as a `0 0 1 1` view box.
- Each new path is compared with the old one. If the end points or arcs moved too far, it tries again with more digits, and then leaves the path alone.
- Smooth curves that return to their start are kept. SVGO 4.1.0 can drop them and change the picture.
- Very long paths return to absolute coordinates every 128 steps, because Cairo drifts on long relative ones.
- Defaults are kept where `<use>`, a mask or a style sheet could bring in another value.
- If the result isn't smaller, the file stays as it was.

## What is missing

`mergeStyles`, `inlineStyles`, `minifyStyles`, `cleanupIds`, `removeUselessDefs`, `removeUselessStrokeAndFill`, `removeHiddenElems`, `convertShapeToPath`, `moveElemsAttrsToGroup`, `moveGroupAttrsToElems`, `collapseGroups`, `convertTransform`, `mergePaths`, `sortAttrs`, `sortDefsChildren`, `removeDeprecatedAttrs`, removal of unknown elements and attributes, all plugins outside the default preset, config files, `--datauri`, `--eol` and `--exclude`. Only UTF-8 files are read.

## Measured

Against SVGO 4.1.0 on Node.js, on an Apple silicon Mac that was busy with other work, so times are approximate. Medians of 3 to 10 runs.

| | svgo-blood | SVGO, same steps | SVGO, default |
|---|---|---|---|
| Start (`--version`) | 2 ms, 2 MB | 115 ms, 75 MB | |
| Drawing, 54 KB | under 10 ms, 3 MB | 0.26 s, 89 MB | 0.39 s, 96 MB |
| Plot, 1.6 MB | 0.04 s, 18 MB | 0.53 s, 204 MB | 0.37 s, 202 MB |
| Line of 60,000 points, 1.5 MB | 0.02 s, 44 MB | 0.64 s, 237 MB | 0.62 s, 244 MB |
| Folder, 443 files, 5.9 MB | 0.16 s, 55 MB | 1.19 s, 360 MB | 1.64 s, 385 MB |
| Size of that folder after | 2.37 MB | 2.35 MB | 2.24 MB |

SVGO's default makes files about 5% smaller, as it does more.

## How looks were checked

841 files (SVGO's own test inputs, matplotlib plots, other drawings and 400 generated ones) were drawn before and after with Skia and CairoSVG at 700 pixels and compared. A separate script compared the outlines of 2,444 paths.

- With 7 digits, no file differed in both renderers, and every path outline matched to within 0.00001 units. Single-renderer differences remain in about 30 files; the ones looked into were renderer quirks.
- With the default digits, 12 of the 400 generated files, which are random scribbles, differ slightly in both renderers. This is rounding at sharp corners and hairlines.
- Both renderers drew 514 of the files and one drew 87. In 237, mostly small test inputs, neither drew anything, so those show little. 3 broken files were refused.
- No browser was used.

## Credit and licence

MIT, see [LICENSE](LICENSE). The steps are translated from SVGO, copyright Kir Belevich and contributors. This project isn't connected to SVGO.
