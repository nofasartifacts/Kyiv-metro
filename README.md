# Kyiv metro — interactive presentation

- `index.html` — the presentation for the big screen. Add `#live` to the address for real votes.
- `vote.html` — the phone page the audience opens from the QR code.

Votes and guesses go through a Firebase Realtime Database.

## Photos

Photos go in the `photos/` folder as `.jpg` files with these names. A slide shows a photo only when its file exists.

| File | Slide | When it shows |
|---|---|---|
| `khreshchatyk.jpg` | Хрещатик | after the answer |
| `food-market-1.jpg`, `food-market-2.jpg`, `food-market-3.jpg` | Арсенальна · вихід | always (they change every 6 s) |
| `kontraktova.jpg` | Контрактова площа | always |
| `lybid.jpg` | Либідська | after the answer |
| `zoloti-vorota.jpg` | Золоті ворота | after the answer |
| `klov.jpg` | Кловська | always |
| `livyi-bereh.jpg` | Осокорки · Позняки | always |

## Music

Press `M` on the laptop and choose an audio file. `M` again stops it, `Shift+M` chooses another file, `[` and `]` change the volume. The file stays on the laptop.
