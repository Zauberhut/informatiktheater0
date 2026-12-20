# Matrix

Blocks for LED matrices made of NeoPixels. The origin (0, 0) is the top left corner, x grows to the right and y grows downwards.

## Create matrix

```sig
informatiktheaterMatrix.createMatrix(informatiktheaterMatrix.MatrixPin.P1, informatiktheaterMatrix.MatrixSize.Size16x16, false)
```

Creates a matrix on a connector of the board. The sizes 16x16, 32x8, 64x8, 8x8 and the 20x20 net are supported. See [strip](/docs/strip) for the extra battery.

```typescript
let matrix = informatiktheaterMatrix.createMatrix(informatiktheaterMatrix.MatrixPin.P1, informatiktheaterMatrix.MatrixSize.Size16x16, false)
```

## Show

```sig
matrix.show()
```

Sends the colors to the LEDs.

## Set brightness

```sig
matrix.setBrightness(32)
```

Sets the brightness from 0 (off) to 255 (full).

## Clear

```sig
matrix.clear()
```

Turns all LEDs off.

## Set pixel

```sig
matrix.setPixel(0, 0, informatiktheaterStrip.namedColor(informatiktheaterStrip.NamedColor.Red))
```

Sets the color of one LED. LEDs outside of the matrix are ignored. The change is visible after `show`.

## Show text

```sig
matrix.showText("Hello", 0, informatiktheaterStrip.namedColor(informatiktheaterStrip.NamedColor.White))
```

Shows a text beginning at a column. Each character is 6 pixels wide. The matrix is not cleared before. The characters A to Z, a to z, digits, punctuation and the umlauts ä ö ü Ä Ö Ü are available, other characters are shown as a question mark.

## Scroll text

```sig
matrix.scrollText("Hello", 50, informatiktheaterStrip.namedColor(informatiktheaterStrip.NamedColor.Orange))
```

Scrolls a text from the right to the left. The speed goes from 1 to 200 steps per second.

## Show icon

```sig
matrix.drawIcon(informatiktheaterMatrix.Icon.BigHeart, informatiktheaterStrip.namedColor(informatiktheaterStrip.NamedColor.Red))
```

Shows a pre-defined picture. This works with 16x16 matrices only.

## Show icon in three colors

```sig
matrix.drawIcon3(informatiktheaterMatrix.Icon.Rocket, informatiktheaterStrip.namedColor(informatiktheaterStrip.NamedColor.White), informatiktheaterStrip.namedColor(informatiktheaterStrip.NamedColor.Blue), informatiktheaterStrip.namedColor(informatiktheaterStrip.NamedColor.Red))
```

Shows a pre-defined 16x16 picture in three colors. Each part of the picture has its own color. This works with 16x16 matrices only.

## Show icon 32x8

```sig
matrix.drawSmallIcon3(informatiktheaterMatrix.SmallIcon.Hearts, 0, informatiktheaterStrip.namedColor(informatiktheaterStrip.NamedColor.Red), informatiktheaterStrip.namedColor(informatiktheaterStrip.NamedColor.Yellow), informatiktheaterStrip.namedColor(informatiktheaterStrip.NamedColor.Green))
```

Shows a pre-defined picture of 16 columns and 8 rows in three colors. It works on matrices with 8 rows (32x8 and 64x8). With **x** you choose the column of the left edge of the picture. A 32x8 matrix has room for two pictures: one at x = 0 and one at x = 16. The matrix is not cleared before. Each part of a picture has its own color, for example the face, the eyes and the cheeks of a smiley.

The pictures are: hearts, smileys, sad smileys, stars, sun and cloud, moon and stars, fir trees, houses, arrow right, arrow left, check mark, cross, notes, lightning bolts, ghosts (three), rocket, cats, skulls, robots, umbrella in the rain, question marks and exclamation marks.

```typescript
// Two pictures next to each other on a 32x8 matrix.
let red = informatiktheaterStrip.namedColor(informatiktheaterStrip.NamedColor.Red)
let yellow = informatiktheaterStrip.namedColor(informatiktheaterStrip.NamedColor.Yellow)
let green = informatiktheaterStrip.namedColor(informatiktheaterStrip.NamedColor.Green)
matrix.drawSmallIcon3(informatiktheaterMatrix.SmallIcon.Ghosts, 0, red, yellow, green)
matrix.drawSmallIcon3(informatiktheaterMatrix.SmallIcon.Notes, 16, red, yellow, green)
```

## Pixel pictures

```sig
matrix.setMatrix16(c_0, c_1, c_2, c_3, c_4, c_5, c_6, c_7, c_8, c_9, c_10, c_11, c_12, c_13, c_14, c_15)
```

Paints a picture: each row of the picture has one color field per LED. `setMatrix16` is for 16x16 matrices (16 rows) and `setMatrix32x8` for 32x8 matrices (8 rows). Each row is made with `colorForLed16` or `colorForLed32`.

```typescript
let black = informatiktheaterMatrix.colorForLed16(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)
matrix.setMatrix16(
    informatiktheaterMatrix.colorForLed16(0xff0000, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0),
    black, black, black, black, black, black, black, black, black, black, black, black, black, black,
    informatiktheaterMatrix.colorForLed16(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0xff0000))
```

## Pixel picture rows

```sig
informatiktheaterMatrix.colorForLed16(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)
```

A row of 16 colors (or 32 colors for `colorForLed32`) to build a pixel picture. See the pixel pictures above.

## See also

[strip](/docs/strip)
