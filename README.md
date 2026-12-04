# Kyiv metro — interactive presentation

- `index.html` — the presentation for the big screen. Add `#live` to the address for real votes.
- `vote.html` — the phone page the audience opens from the QR code.

Votes and guesses go through a Firebase Realtime Database.

## Photos

A slide first looks for its photo in the `photos/` folder (`.jpg`). If the file is not there, it loads the Wikimedia Commons photo listed below. A slide with no photo shows no photo box.

| File name | Slide | When it shows | Wikimedia Commons photo |
|---|---|---|---|
| `khreshchatyk.jpg` | Хрещатик | after the answer | [Kiev - Khreshchatyk.jpg](https://commons.wikimedia.org/wiki/File:Kiev_-_Khreshchatyk.jpg) — Tiia Monto, CC BY-SA 3.0 |
| `arsenalna-1.jpg` | Арсенальна | during the guess | [Escalators at the deepest metro station of the world Arsenalna (105.5m) (8601894844).jpg](https://commons.wikimedia.org/wiki/File:Escalators_at_the_deepest_metro_station_of_the_world_Arsenalna_%28105.5m%29_%288601894844%29.jpg) — Jorge Láscar, CC BY 2.0 |
| `arsenalna-2.jpg` | Арсенальна | during the guess | [2019-07-18 Arsenalna Metro Station platform.jpg](https://commons.wikimedia.org/wiki/File:2019-07-18_Arsenalna_Metro_Station_platform.jpg) — Maksym Kozlenko, CC BY-SA 4.0 |
| `food-market-1.jpg` | Арсенальна · вихід | always | [Киев, 2020 (16).jpg](https://commons.wikimedia.org/wiki/File:%D0%9A%D0%B8%D0%B5%D0%B2%2C_2020_%2816%29.jpg) — V_Sykov, CC BY 2.0 |
| `hidropark-1.jpg` | Гідропарк | during the guess | [Гідропарк. Дніпровський район.jpg](https://commons.wikimedia.org/wiki/File:%D0%93%D1%96%D0%B4%D1%80%D0%BE%D0%BF%D0%B0%D1%80%D0%BA._%D0%94%D0%BD%D1%96%D0%BF%D1%80%D0%BE%D0%B2%D1%81%D1%8C%D0%BA%D0%B8%D0%B9_%D1%80%D0%B0%D0%B9%D0%BE%D0%BD.jpg) — Plokhish, CC BY-SA 4.0 |
| `hidropark-2.jpg` | Гідропарк | during the guess | [Kiev Hydropark Beach - Summer 2008 01.jpg](https://commons.wikimedia.org/wiki/File:Kiev_Hydropark_Beach_-_Summer_2008_01.jpg) — Maksym Kozlenko, CC0 |
| `kontraktova.jpg` | Контрактова площа | always | [Контрактовий будинок (Київ) 001.JPG](https://commons.wikimedia.org/wiki/File:%D0%9A%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%D0%BE%D0%B2%D0%B8%D0%B9_%D0%B1%D1%83%D0%B4%D0%B8%D0%BD%D0%BE%D0%BA_%28%D0%9A%D0%B8%D1%97%D0%B2%29_001.JPG) — Kiyanka, CC BY-SA 4.0 |
| `lybid.jpg` | Либідська | after the answer | [Лыбедь после сильного дождя - Lybid river after a heavy rain - panoramio.jpg](https://commons.wikimedia.org/wiki/File:%D0%9B%D1%8B%D0%B1%D0%B5%D0%B4%D1%8C_%D0%BF%D0%BE%D1%81%D0%BB%D0%B5_%D1%81%D0%B8%D0%BB%D1%8C%D0%BD%D0%BE%D0%B3%D0%BE_%D0%B4%D0%BE%D0%B6%D0%B4%D1%8F_-_Lybid_river_after_a_heavy_rain_-_panoramio.jpg) — Matvey Andreyev, CC BY 3.0 |
| `zoloti-vorota.jpg` | Золоті ворота | after the answer | [Golden Gate Kiev 2018 G1.jpg](https://commons.wikimedia.org/wiki/File:Golden_Gate_Kiev_2018_G1.jpg) — George Chernilevsky, public domain |
| `zasnovnyky-1.jpg` | Либідська · легенда | always | [Founders of Kiev - 002.jpg](https://commons.wikimedia.org/wiki/File:Founders_of_Kiev_-_002.jpg) — Roland Geider, CC BY-SA 3.0 |
| `zasnovnyky-2.jpg` | Либідська · легенда | always | [Founders of Kiev.jpg](https://commons.wikimedia.org/wiki/File:Founders_of_Kiev.jpg) — Alexander Noskin, CC BY-SA 2.5 |
| `klov-1.jpg` | Кловська | always | [Klovska metro station Kiev 2010 03.jpg](https://commons.wikimedia.org/wiki/File:Klovska_metro_station_Kiev_2010_03.jpg) — AMY, CC BY-SA 3.0 |
| `klov-2.jpg` | Кловська | always | [Кловская 04.jpg](https://commons.wikimedia.org/wiki/File:%D0%9A%D0%BB%D0%BE%D0%B2%D1%81%D0%BA%D0%B0%D1%8F_04.jpg) — Antares 610, CC0 |
| `livyi-bereh-1.jpg` | Осокорки · Позняки | always | [Восточные Позняки.jpg](https://commons.wikimedia.org/wiki/File:%D0%92%D0%BE%D1%81%D1%82%D0%BE%D1%87%D0%BD%D1%8B%D0%B5_%D0%9F%D0%BE%D0%B7%D0%BD%D1%8F%D0%BA%D0%B8.jpg) — Artemka, CC BY-SA 4.0 |
| `livyi-bereh-2.jpg` | Осокорки · Позняки | always | [Вул. Трускавецька.jpg](https://commons.wikimedia.org/wiki/File:%D0%92%D1%83%D0%BB._%D0%A2%D1%80%D1%83%D1%81%D0%BA%D0%B0%D0%B2%D0%B5%D1%86%D1%8C%D0%BA%D0%B0.jpg) — Artemco, CC BY-SA 4.0 |
| `vokzalna-1.jpg` | Вокзальна | always | [Вокзал залізничний 5.jpg](https://commons.wikimedia.org/wiki/File:%D0%92%D0%BE%D0%BA%D0%B7%D0%B0%D0%BB_%D0%B7%D0%B0%D0%BB%D1%96%D0%B7%D0%BD%D0%B8%D1%87%D0%BD%D0%B8%D0%B9_5.jpg) — Волтарс, CC BY-SA 4.0 |
| `vokzalna-2.jpg` | Вокзальна | always | [Вокзал залізничний 1.jpg](https://commons.wikimedia.org/wiki/File:%D0%92%D0%BE%D0%BA%D0%B7%D0%B0%D0%BB_%D0%B7%D0%B0%D0%BB%D1%96%D0%B7%D0%BD%D0%B8%D1%87%D0%BD%D0%B8%D0%B9_1.jpg) — Волтарс, CC BY-SA 4.0 |
| `food-market-2.jpg`, `food-market-3.jpg` | Арсенальна · вихід | always | — |

## Music

Press `M` on the laptop and choose an audio file. `M` again stops it, `Shift+M` chooses another file, `[` and `]` change the volume. The file stays on the laptop.
