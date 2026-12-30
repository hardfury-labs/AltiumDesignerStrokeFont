# Altium Designer Stroke Font

![Altium Designer Stroke](snapshots/altium-designer-stroke.png)

Glyphs sketch

![Glyphs sketch](snapshots/glyphs-sketch.png)

## Font Families

All three Altium Designer stroke fonts are available:

| Altium font | Font family | Source |
| ----------- | ----------- | ------ |
| Default | Altium Designer Stroke | `AltiumDesignerStroke.glyphs` |
| Serif | Altium Designer Stroke Serif | `AltiumDesignerStrokeSerif.glyphs` |
| Sans Serif | Altium Designer Stroke Sans Serif | `AltiumDesignerStrokeSansSerif.glyphs` |

![Altium Designer Stroke Serif](snapshots/altium-designer-stroke-serif.png)

![Altium Designer Stroke Sans Serif](snapshots/altium-designer-stroke-sans-serif.png)

## Font Variants

Each family comes in:

- Light 300
- Regular 400
- Medium 500
- Bold 700

## Using Fonts in LCEDA

![LCEDA](snapshots/lceda.png)

List the font variants via browser console.

```javascript
for (const { postscriptName } of await queryLocalFonts()) {
  if (postscriptName.includes("AltiumDesignerStroke"))
    console.log(postscriptName);
}
```

## How it's developed

### 1. Generate Charset

List the glyphs from ASCII 32 to 126.

```javascript
const chars = [];

for (let i = 32; i <= 126; i++) {
  chars.push(String.fromCharCode(i));
}

console.log(chars.join(""));
console.log(`total ${chars.length} chars`);
```

Output:

```
 !"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{|}~

total 95 chars
```

### 2. Generate PDF with Smart PDF

Display the glyphs in Altium Designer PCB and export to Smart PDF.

![Smart PDF](snapshots/smart-pdf.png)

### 3. Extract SVG from PDF

- Adobe Illustrator
- or [Vector Magic](https://vectormagic.com)
- or [Inkscape](https://inkscape.org) `/Applications/Inkscape.app/Contents/MacOS/inkscape --export-type="svg" --export-area-drawing PCB1.pdf`
- or [IDRsolutions](https://www.idrsolutions.com/online-pdf-to-html5-converter)

### 4. Guides Marks

![Guides marks](snapshots/guides-marks.png)

### 5. Build Font via [Glyphs](https://glyphsapp.com)

Set layer margin

```python
# current layer
layer = Glyphs.font.selectedLayers[0]

layer.LSB = 0
layer.RSB = 0
```

Check font glyphs

```python
# check font glyphs
for glyph in Glyphs.font.glyphs:
    layer = glyph.layers[0]

    if layer.LSB != 0 or layer.RSB != 0:
        print("{} except margin! left: {}, right: {}".format(glyph.name, layer.LSB, layer.RSB))

    if layer.width != 400:
        print("{} except width! {}".format(glyph.name, layer.width))
```

Listing attributes of paths

```python
layer = Glyphs.font.selectedLayers[0]

for path in layer.paths:
    print("attributes: {}".format(path.attributes))
```

Generate font family

```python
import re

for family_name in [
    "Light 300",
    # "Regular 400",
    # "Medium 500",
    # "Bold 700",
]:
    # config
    stroke_width = int(re.findall(r"\d+", family_name)[0]) / 10
    margin = stroke_width

    # get all glyphs
    for glyph in Glyphs.font.glyphs:
        stroke_layer = None
        target_layer = None

        # get all layer of glyph
        for layer in glyph.layers:
            # print("glyph: {}, layer: {}, layer paths: {}".format(glyph.name, layer.name, len(layer.paths)))

            if layer.name == "Stroke":
                stroke_layer = layer
            if layer.name == family_name:
                target_layer = layer

        # copy paths to target layer
        if len(target_layer.paths) == 0:
            for path in stroke_layer.paths:
                target_layer.paths.append(path.copy())

            print("copy paths to {}/{}".format(glyph.name, family_name))


        # set attributes
        for path in target_layer.paths:
            # path.attributes["lineCapStart"] = 1
            # path.attributes["lineCapEnd"] = 1
            path.attributes["strokeWidth"] = stroke_width

        # set layer margin
        if glyph.name == "space":
            target_layer.width = 400 + stroke_width * 3
        else:
            target_layer.LSB = margin
            target_layer.RSB = margin
```

## Serif and Sans Serif

The Serif and Sans Serif families follow the same recipe as the Default font:
same charset, Smart PDF export, Stroke master, stroke widths, side bearings
and space width. The `.glyphs` sources have the same masters as the Default
font, so they can be edited and exported in Glyphs the same way.

Instead of converting the PDF to SVG and placing the strokes by hand, the line
segments were read straight from the Smart PDF and snapped to Altium's font
grid. Both fonts use a grid where cap height is 21 units, x-height 14 and
descender 7, so one grid unit is 200/7 font units: exactly the Default font's
cap height 600, x-height 400 and descender -200.

Altium's Serif font has no `}` or `~` (it draws a dot instead). In this
family `}` is the mirrored `{` and `~` is the Sans Serif `~`.

## Similar Fonts

- [Proto Mono](https://www.myfonts.com/collections/proto-mono-font-atk-studio) Designed by ATK Studio / Radinal Riki
- [Chakra Petch](https://fontsource.org/fonts/chakra-petch) Designed by Cadson Demak
- [Vectrex](https://legacy.lineto.com/The+Fonts/Font+Categories/Graphic+Fonts/Vectrex/) Designed by Cornel Windlin and Gilles Gavillet, released by Lineto in 1999, without lowercase letters
- [OCR-X](https://maxitype.com/typeface/ocr-x/) Designed by Maxitype and Eurostandard
- [Gear](https://www.mckltype.com/typefaces/gear) Designed by MCKL Studio
