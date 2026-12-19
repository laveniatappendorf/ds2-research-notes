# The giant open book in the Majula mansion library

!!! info "Status: From the data"
    Read straight from game files or compared between builds. What the files contain is checked; why they are that way (developer intent) is interpretation. See [status labels](../status-labels.md).

**Question (14 Dec 2026):** the giant book on a stand in the Majula mansion library has writing that's hard to make out. Can
the texture be read in more detail, or upscaled?

**Short answer:** no, not the words. The page is drawn in a 512 × 512 texture with about 30 lines of text, one line every
3.6 pixels, so each letter is only 1 to 2 pixels tall in the source. Every build we have ships the texture at that same
size. Upscaling makes the page smoother but can't bring back letters that aren't in the pixels, and an AI upscaler would
make up new letters. The covers in the same texture use bigger lettering and can be read (section 4). One cover comes
from BittBox's free 2008 pack "The Anatomy of a *Really* Old Book", but that pack's pages are blank. The source of the
printed page wasn't found online (section 5).

Build: PC Scholar 1.0.3.0 unless a line says otherwise. Images: `majula-library-book\`.

## 1. Which model and texture

- **Model:** map piece `m1220` in `model\map\m10_04_00_00.mapbhd` (FLVER 0x20010, one material `Book`, textures
  `books_00_d.tga` + lightmap `m1220_gi_00.tga`). The m10_04 MSB places it once: part `m1220_0000` at (-70.41, 10.01,
  -8.13), rotated -86.1° about Y. The piece is all the books in the library (11.6 × 3.6 × 8.8 m box).
- **The giant book in it:** picked out by size. Its faces are much bigger than any other book face in the piece. I didn't
  render it.
  - Two cover quads (2.0 and 1.9 m²) use the brown framed cover, texture px x 29-115, y 8-126.
  - Two page quads (1.4 m² each) use the text page: the left page px x 121-184, the right page px x 147-210, both
    y 9-126. A third page quad (px x 121-182) lies against the right page.
  - From area and UV shape, each page is about 0.9 × 1.6 m (assuming no stretch). That's only about 70 texture pixels per
    metre, so the in-game view already shows the texture at its full detail.
  - Because the two slices overlap (px x 147-184), part of the left page's text appears again on the right page.
- **Texture:** `books_00_d`, DXT1 512 × 512 with mips, in `model\map\t10_04_00_00.tpfbhd` (`model_lq\` holds a
  byte-identical DDS). `t10_04_00_00_low.tpfbhd` has `low_books_00_d` at 128 × 128.
- UVs: these pieces' short UVs divide by **2048**. With /2048 the piece's V range is 0.014-0.998, and the giant book's
  quads land exactly on the drawn page and cover. `devsigns\flver.py` divides by 1024, which doubles these UVs. I didn't
  check whether that also affects the PS3 pieces it was written for.

## 2. No sharper copy in any build

Entry names containing `books_00`, searched in every texture archive (`*.tpfbhd`) in each build's archive index (vanilla
PC: only its t10_04 archives):

| build | archives searched | copies | size |
|---|---|---|---|
| PC Scholar 1.0.3.0 | 84 | t10_04 (+ `_low`, + `model_lq`) | 512 × 512 (low 128) |
| vanilla PC 1.12 | t10_04 in `model\` and `model_hq\` | t10_04 (+ `_low`, + `model_hq`) | 512 × 512 (low 128) |
| PS3 v1.00 (BLUS41045) | 48 | t10_04 (+ `_low`) | 512 × 512 |
| PS3 Scholar (BLUS31528) | 56 | t10_04 (+ `_low`) | 512 × 512 |
| Xbox 360 | 48 | t10_04 (+ `_low`) | 512 × 512 (TPF header; not decoded) |
| Network Test | 1 | none (no Majula) | n/a |

- Vanilla PC 1.12, PS3 v1.00 and PS3 Scholar decode to **identical pixels**.
- PC Scholar's copy is a different DXT1 encode of the same picture (mean difference 1.2 / 255 per channel, max 66): a
  re-compression, with no added detail.
- Not searched: textures inside object, character or parts binders (`model\obj\*.bnd` etc.). The page could only turn up
  there under another name.

## 3. The page text

- Text column about px x 128-205, y 15-118: about 30 lines, one every 3.6 px on average. Counted from the dark-row
  profile, so treat the count as ±2.
- Lines are left-aligned with a ragged right edge, like verse or short lines. Blocks of lines look the same lower down the
  page (the same word-length pattern returns), as if a passage was pasted twice. That comes from the word shapes only.
  No word can be read.
- Images:
  - `page_x8_pixels.png`: the real pixels, enlarged 8× with no smoothing.
  - `page_x8_smooth.png`: Lanczos 8×.
  - `page_x8_enhanced.png`: greyscale, contrast-stretched and sharpened. The clearest view of the line and word shapes.
  - `giant_book_pages_x8_*.png`: the same three treatments of the two slices the giant book's pages show, side by side
    as in the game.
  - `books_00_d_x4_lanczos.png`: the whole texture at 2048 × 2048 (Lanczos + light sharpening).
  - `books_00_d_pcsotfs.png` / `.dds`: the original at native size.

## 4. Readable text on the covers (`covers_x4.png`)

Read from the pixels at 4-10× (best readings):

- **Black cover** (px x 362-496, y 150-320): "FREE HI RES / TEXTURE PACK / THE ANATOMY OF / A REALLY OLD BOOK", with a logo
  under it that reads like "bittbox" (the last letters are faint).
- **Cream cover** (px x 188-330, y 335-512): "Le Désir de vivre" in script, with a two-line credit above it that's too small
  to read with confidence.
- **Dark cover** (px x 374-512, y 330-512): "QUARTERLY", a small emblem, then "NEWS LETTER", plus a small line near the
  bottom that can't be read.

## 5. The stock source (online search, the author's ask, 14 Dec 2026)

- **The pack exists:** "Free High-Res Texture Pack: The Anatomy of a *Really* Old Book" by Jay Hilgert on BittBox, posted 22
  July 2008. It's 12 scans of a roughly 50-year-old book, all over 3000 px, hosted on Flickr (user bittbox, 31124107@N00)
  and as a zip. bittbox.com no longer resolves. I read the post through the Internet Archive's 31 Dec 2012 copy, whose
  preview images weren't archived, and looked at the Flickr photos. The Flickr captions say the textures may not be sold on
  stock photography sites.
- **The black cover is from it:** the pack's "Old Cover" (Flickr 2691971954) has the same border, cloud-shaped panel and
  corner ornaments as the black cover in `books_00_d` (compared by eye at screen size). The pack's photo has no lettering,
  so the game texture used a version with the pack's title written on. That's probably BittBox's own preview graphic, but
  I didn't find that image.
- **The printed page isn't from it:** I looked at all 12 of the pack's Flickr photos at 640 px. They match the post's 12
  items, in its order:
  - cover (with no lettering);
  - two plain cardboard boards;
  - two inside covers (patterned endpapers);
  - four paper photos ("Old Paper - Single", "Multiple", "Spread", "Bunch");
  - two pieces of cloth spine;
  - the plain back cover.

  All four paper photos are blank, unprinted paper. The only lettering in the whole pack is faint lettering on the spine
  pieces. The post doesn't name the book, and the pack has none of its printed pages. So the lines of text on the game's
  page were added from somewhere else.
- **The other covers aren't BittBox's:** BittBox's 5 "Vintage Book Cover" photos (Flickr, 2012) are plain cloth covers.
  None of BittBox's 19 Flickr results for "book" matches the cream, dark, purple, green or plate cover, or a printed page.
- **Le Désir de vivre** is a novel by Paul Acker, according to the search results (1907; an Internet Archive scan of a
  1922 printing exists). That fits the two-line credit on the cream cover, which looks like "PAUL ACKER" but is too small
  to confirm. Searches for a free texture or scan of that cover, or of a "Quarterly News Letter" cover, found no source.
- Not opened: a Fextralife forum thread titled "Trivia: Le Desir de Vivre" came up in the results. It's a community DS2
  source, so it's left for the author.

**Result:** the source of the page text wasn't found, so the page still can't be read. The pack confirms that the book
texture was assembled from stock photos.

## 6. Side note: two more book pieces in Majula's archive

`m1200` (2.6 × 1.8 × 2.4 m, 206 triangles) and `m1210` (3.3 × 0.4 × 2.7 m) also use `books_00_d`. Neither name is in the
m10_04 MSB's model list in PC Scholar, PS3 v1.00 or PS3 Scholar. `m1200`'s largest faces (about 2 m² each) use the same
framed cover as the giant book, so it may be an unplaced giant book. That rests on face sizes and UVs only. It hasn't been
rendered, and I didn't check other builds' MSBs.

## 7. How it was done

Scratch scripts (session scratchpad, not kept): list `t10_04_00_00.tpfbhd`, decode its TPFs (PC: DDS through Pillow;
PS3: `ps3tpf.py`), find the map pieces whose FLVER textures name `books_00` / `articles_01`, find their MSB parts, then
sort the piece's triangles by area and map their UVs to texture pixels. `m10_01_articles_01` (also in t10_04, with two
scribbled pages): among Majula's map pieces, only `m0368` / `m0369` use it. Both are placed at (-41.84, 6.49, -24.88), have
materials named after weapons, armour and tools (possibly the blacksmith's; not checked), and use it on small meshes of at
most 0.4 m. They aren't the library book.
