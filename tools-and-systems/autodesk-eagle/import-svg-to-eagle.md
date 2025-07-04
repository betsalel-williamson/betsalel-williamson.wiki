# Import SVG to Eagle

[https://learn.sparkfun.com/tutorials/importing-custom-images-into-eagle/all](https://learn.sparkfun.com/tutorials/importing-custom-images-into-eagle/all)

SVG

Open up source in text editor

Replace all text

Name - title case

Position - title case

Cell – period delimited with 1

Email – all lower case

Font is 9pt, max width for text box is 1.525 in

Scale font horizontally to fit max area

Install fonts

Open svg file in inkscape

Edit

When ready, invert colors so that white is black, and black is white, transparency should be white

```bash
sed -i .temp 's/fill:#000000/fill:#000001/g' "SKA Final Business Cards.svg"
sed -i .temp 's/fill:#ffffff/fill:#000000/g' "SKA Final Business Cards.svg"
sed -i .temp 's/fill:#000001/fill:#ffffff/g' "SKA Final Business Cards.svg"
```

Hide background layers

Export each page to tiff 1800 DPI with transparency

– 1800 is taking a very long time, need to experiment with 900/600 to see if the visual is OK and time is reduced

Flop text image (bottom layer)

Convert from tiff to bmp

Convert to 2 color bmp

During the conversion process from tiff to bmp there is something that is preventing a simple conversion to “-type Bilevel”.  Direct conversion produced a black image only.  Conversion first to bmp without bilevel and then after converting it seemed to work, but inconsistently.

use imagemagick util

```bash
export PERSON=keith
export DPI=1800dpi

# flop bottom layer
magick Bottom-Side-PCB-${PERSON}-inverted-${DPI}.tiff -flop Bottom-Side-PCB-${PERSON}-inverted-${DPI}-flop.tiff

# convert tiff to bilevel bmp
magick "Bottom-Side-PCB-${PERSON}-inverted-${DPI}-flop.tiff" "Bottom-Side-PCB-${PERSON}-inverted-${DPI}-flop.bmp"
magick "Bottom-Side-PCB-${PERSON}-inverted-${DPI}-flop.tiff" -type Bilevel "Bottom-Side-PCB-${PERSON}-inverted-${DPI}-flop-bilevel.bmp"
magick "Top-Side-PCB-${PERSON}-inverted-${DPI}.tiff" "Top-Side-PCB-${PERSON}-inverted-${DPI}.bmp"
magick "Top-Side-PCB-${PERSON}-inverted-${DPI}.tiff" -type Bilevel "Top-Side-PCB-${PERSON}-inverted-bilevel-${DPI}.bmp"
```

Import to eagle run script select color

`run import-bmp`

Choose the black color

Choose the start layer for the color:

- 21 for top
- 22 for bottom

Important: the bottom layer graphics needs to be reversed (flop, horizontal flip)

Click OK. Be patient, for high-DPI files, this can take a 15 minutes at high DPI (1800)
