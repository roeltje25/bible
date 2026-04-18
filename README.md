# Bible Verse Redirect

A simple static page that redirects Bible verse links to the right translation based on the visitor's browser language.

## How it works

Share a single link like:

```
https://YOURUSERNAME.github.io/bible/?ref=JHN.3.16
```

The page detects the visitor's browser language and redirects to:

| Language | Translation | Destination |
|----------|------------|-------------|
| Farsi / Dari | NMV (هزارۀ نو) | bible.com |
| English | NIV | bible.com |
| French | BDS (Bible du Semeur) | bible.com |
| Turkish | TCL02 (Kutsal Kitap) | bible.com |
| Dutch | NBV21 | debijbel.nl |

If the language isn't recognized, it defaults to English (NIV).

## Reference format

Use Bible.com's standard book abbreviations:

```
?ref=BOOK.CHAPTER.VERSE
?ref=BOOK.CHAPTER.STARTVERSE-ENDVERSE
?ref=BOOK.CHAPTER
```

### Examples

| Passage | URL |
|---------|-----|
| John 3:16 | `?ref=JHN.3.16` |
| Psalm 23 | `?ref=PSA.23` |
| Romans 8:28-30 | `?ref=ROM.8.28-30` |
| Genesis 1:1 | `?ref=GEN.1.1` |
| Matthew 5:1-12 | `?ref=MAT.5.1-12` |

### Common book abbreviations

GEN, EXO, LEV, NUM, DEU, JOS, JDG, RUT, 1SA, 2SA, 1KI, 2KI, 1CH, 2CH, EZR, NEH, EST, JOB, PSA, PRO, ECC, SNG, ISA, JER, LAM, EZK, DAN, HOS, JOL, AMO, OBA, JON, MIC, NAM, HAB, ZEP, HAG, ZEC, MAL, MAT, MRK, LUK, JHN, ACT, ROM, 1CO, 2CO, GAL, EPH, PHP, COL, 1TH, 2TH, 1TI, 2TI, TIT, PHM, HEB, JAS, 1PE, 2PE, 1JN, 2JN, 3JN, JUD, REV

## Force a specific language

You can override the auto-detection with `?ref=JHN.3.16&lang=fr`

## Setup on GitHub Pages

1. Create a new repository (e.g. `bible`)
2. Upload `index.html` to the root of the repository
3. Go to **Settings → Pages**
4. Set source to "Deploy from a branch" and choose `main` / `root`
5. Your link will be: `https://YOURUSERNAME.github.io/bible/?ref=JHN.3.16`

## Adding more languages

Edit the `VERSIONS` object in `index.html`. You need the Bible.com version ID number, which you can find at `bible.com/versions`.
