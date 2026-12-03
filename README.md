# Kyiv metro — interactive presentation

- `index.html` — the presentation for the big screen. Add `#live` to the address for real votes.
- `vote.html` — the phone page the audience opens from the QR code.

Votes and guesses go through a Firebase Realtime Database.

## Photos

A slide first looks for its photo in the `photos/` folder (`.jpg`). If the file is not there, it loads the Wikimedia Commons photo listed below. A slide with no photo shows no photo box.

| File name | Slide | When it shows | Wikimedia Commons photo |
|---|---|---|---|
| `khreshchatyk.jpg` | Хрещатик | after the answer | [Kiev - Khreshchatyk.jpg](https://commons.wikimedia.org/wiki/File:Kiev_-_Khreshchatyk.jpg) — Tiia Monto, CC BY-SA 3.0 |
| `food-market-1.jpg` | Арсенальна · вихід | always | [Киев, 2020 (16).jpg](https://commons.wikimedia.org/wiki/File:%D0%9A%D0%B8%D0%B5%D0%B2,_2020_(16).jpg) — V_Sykov, CC BY 2.0 |
| `food-market-2.jpg`, `food-market-3.jpg` | Арсенальна · вихід | always | — |
| `kontraktova.jpg` | Контрактова площа | always | [Контрактовий будинок (Київ) 001.JPG](https://commons.wikimedia.org/wiki/File:%D0%9A%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%D0%BE%D0%B2%D0%B8%D0%B9_%D0%B1%D1%83%D0%B4%D0%B8%D0%BD%D0%BE%D0%BA_(%D0%9A%D0%B8%D1%97%D0%B2)_001.JPG) — Kiyanka, CC BY-SA 4.0 |
| `lybid.jpg` | Либідська | after the answer | [Lybid river after a heavy rain](https://commons.wikimedia.org/wiki/File:%D0%9B%D1%8B%D0%B1%D0%B5%D0%B4%D1%8C_%D0%BF%D0%BE%D1%81%D0%BB%D0%B5_%D1%81%D0%B8%D0%BB%D1%8C%D0%BD%D0%BE%D0%B3%D0%BE_%D0%B4%D0%BE%D0%B6%D0%B4%D1%8F_-_Lybid_river_after_a_heavy_rain_-_panoramio.jpg) — Matvey Andreyev, CC BY 3.0 |
| `zoloti-vorota.jpg` | Золоті ворота | after the answer | [Golden Gate Kiev 2018 G1.jpg](https://commons.wikimedia.org/wiki/File:Golden_Gate_Kiev_2018_G1.jpg) — George Chernilevsky, public domain |
| `klov.jpg` | Кловська | always | — |
| `livyi-bereh.jpg` | Осокорки · Позняки | always | — |

## Music

Press `M` on the laptop and choose an audio file. `M` again stops it, `Shift+M` chooses another file, `[` and `]` change the volume. The file stays on the laptop.
