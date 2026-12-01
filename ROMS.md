# ROMs for GTI Club: Corso Italiano for Wii

You need these 4 files from MAME's `gticlub2` set (GTI Club: Corso Italiano (ver JAB)), as listed by MAME 0.289. Copy the files themselves into `sd:/wiirevs/gticlub2/` (or `usb1:/wiirevs/gticlub2/`): unzip them first, because the game doesn't read zip files. Other files from the set can stay there; they're ignored.

WiiRevs doesn't include or link to any ROMs. The checksums are here so you can check the files you dumped from your own board.

## BIOS

| File | Size | CRC32 | SHA-1 |
|---|---|---|---|
| `941b01.u25` | 256 KB | `233e5159` | `66ff268d5bf78fbfa48cdc3e1b08f8956cfd6cfb` |

## Security chip

| File | Size | CRC32 | SHA-1 |
|---|---|---|---|
| `ds2430.u3` | 40 bytes | `f1511505` | `ed7cd9b2763b3e377df9663943160f9871f65105` |

## NVRAM

| File | Size | CRC32 | SHA-1 |
|---|---|---|---|
| `941jab_nvram.u39` | 8 KB | `6c4a852f` | `2753dda42cdd81af22dc6780678f1ddeb3c62013` |

## CF card

| File | Size | CRC32 | SHA-1 |
|---|---|---|---|
| `941b02.chd` | CHD | (by SHA-1) | `943bc9b1ea7273a8382b94c8a75010dfe296df14` |

## Notes

- In MAME's split sets, `941b01.u25` and `ds2430.u3` are in the Viper BIOS set, `kviper`, and the CHD is in a `gticlub2` folder beside the zip. Copy all four into the one folder.
- The CHD is used as it is. The first time the game starts it unpacks the CF card into the same folder (about 40 seconds, with a loading bar; it needs 64 MB free there), and later starts skip this. MAME's SHA-1 for a CHD is the one `chdman info` shows, not the file's own.
- MAME's set also lists `nvram.u39` and `941a01.u25`; the game doesn't use them.
