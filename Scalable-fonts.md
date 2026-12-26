# Scalable fonts

On the EEGO A4, OrbitInk's built-in fonts (Bitter and Lexend Deca) are
scalable, so you can pick any size from 8 to 22 pt. You can also add your own
static TrueType (`.ttf`) and OpenType (`.otf`) fonts; the A4's PSRAM makes this
possible.

## Download fonts from the reader

Go to **Settings > Reading > Text > Download Fonts**, connect to Wi-Fi if asked, and choose a family. The
24 families are scalable: one download gives every size from 8 to 22 pt, for 0.2 to 3.4 MB depending on the
family. They come from [OrbitInk-Assets](https://github.com/Springwip/OrbitInk-Assets), which lists the origin and license of each font.

A family installed by an older version as `.cpfont` files keeps working and shows an update. Updating it
replaces those files with the scalable ones.

This applies from version 1.0.0-rc.1.

## Bitter resource pack

Lexend Deca is stored in the firmware. Bitter is not, which frees 421 KB of firmware space for updates.
Bitter stays in the font list as a built-in choice.

1. Go to **Settings > Reading > Text > Download Fonts** and choose **Bitter**.
2. Choose **Bitter** under **Settings > Reading > Text > Font Family**, or
   from the font picker while reading.

If the pack is missing, incomplete, unreadable or damaged, the reader shows the text in Lexend Deca and
keeps your Bitter choice: download Bitter again and it returns, with the same page layout as before. The
font list then shows "Bitter (not downloaded)". A `Bitter` folder is not listed a second time as a custom
font. When Bitter is in use, its four faces (421 KB) are held in PSRAM, so nothing is read from the card
while you turn pages.

Only if the reader cannot reach the network: copy the `fonts` folder of `orbitink-bitter-pack.zip`,
published with each OrbitInk release, to the root of the SD card. Versions before 1.0.0-rc.1 also need
this, because the Bitter they download does not show in the font list.

## Add your own scalable fonts

1. Copy your `.ttf` or `.otf` files into a family folder on the SD card, such as
   `/fonts/My Font/`. The hidden `/.fonts/My Font/` location works too.
2. If you copied the files using a computer, put the SD card back and restart the
   reader so it finds them.
3. Choose the family from **Settings > Reading > Text > Font Family**, or
   from the font picker while reading.

You can also upload `.ttf` or `.otf` files through the **Fonts** tab in the reader's web
interface. See [SD Card Fonts](https://github.com/Springwip/OrbitInk/wiki/Sd-card-fonts) for how to open that interface.
No font conversion or separate files for each size are needed.

> [!NOTE]
> A "static" font file holds one fixed style, such as Regular or Bold. These are
> supported. "Variable" fonts (one file that holds many weights) and font
> collections are not.

For the full range of text styles, add all four files for a family: **regular**,
**bold**, **italic**, and **bold italic**. OrbitInk can use a family with fewer
styles, but missing styles may appear in another available style. If the files
are in a family folder, that folder's name appears in the font picker. Keep
scalable fonts and `.cpfont` files in separate family folders.

## Adjust the appearance

After selecting a custom `.ttf` or `.otf` family, open **Font rendering** under
**Settings > Reading > Text**, or from the in-book font menu. These
controls (such as **Hinting**, **Weight**, **Slant**, and **Stem Darkening**)
adjust how the letters look on the e-ink screen. Changes to a family apply to
all its styles and are remembered for that family. **Reset TTF Defaults** undoes
them. This option appears only for custom `.ttf` and `.otf` fonts; `.cpfont`
fonts do not use it.

Custom fonts use the same **8-22 pt** size choices as the built-in fonts. Changing fonts or
their appearance may make OrbitInk lay out the current book again, so page
positions can change. Your bookmarks and clippings remain saved.

## Supported files and limits

- Use static TrueType `.ttf` or OpenType `.otf` files. Variable fonts and font
  collections are not supported.
- Each file must be **2 MiB or smaller**, and the four files in one family must
  total **6 MiB or less**.
- If both `/fonts` and `/.fonts` contain the same family, the copy in
  `/.fonts` takes precedence.

If a font does not appear, check its file type and size, then restart the
reader. If the reader has too little free memory to open a
font, it may use a fallback font instead.

## Fonts embedded in EPUBs

Open a book, then open
the reader menu → Text → Text options → Publisher fonts:

- **Off**: Use your selected reading font instead of the book's embedded fonts.
- **Ignore Body Font** (default): Use your selected reading font instead of the
  publisher's main body font. Allow other embedded fonts from the book. Text
  using the same family as the body also uses your selected reading font.
- **All Text**: Use the book's embedded fonts wherever specified and supported,
  with your selected reading font as the fallback.

Reader settings also provide the global default; a book's choice is saved
separately. Embedded Style must be enabled, and Light/Safe Mode keeps the
reader font.

The book must include supported fonts. A publisher font may be unavailable or
too large for the reader; in that case, your selected reading font is used.
If a book's typography looks wrong, try **All Text** or **Off**. Compact tables
continue to use your reading font.

Changing this option can make the reader prepare the book again. Your saved
reading position, bookmarks, and clippings are kept.
