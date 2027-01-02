# Poems in Tamil and English

Sixteen pages: fourteen poems in Tamil and English for the days of the year, and two pieces about numbers. Read them at
**https://lksmangai.github.io/tamil-english-poems/**

| Folder | What it is |
| --- | --- |
| `new-year-2027/` | New Year 2027, with the number properties that make 2027 special |
| `pongal/` | Pongal |
| `republic-day/` | Republic Day |
| `valentines-day/` | Valentine's Day |
| `womens-day/` | International Women's Day |
| `tamil-new-year/` | Tamil New Year |
| `mothers-day/` | International Mother's Day |
| `fathers-day/` | International Father's Day |
| `doctors-day/` | Doctors' Day |
| `independence-day/` | Independence Day |
| `vinayaka-chaturthi/` | Vinayaka Chaturthi |
| `teachers-day/` | Teachers' Day |
| `diwali/` | Diwali |
| `ramanujan-day-2026/` | Ramanujan Day 2026: a Christmas bell made of square roots |
| `new-year-2026/` | New Year 2026: a magic square |
| `birthday-thanks/` | Thank you for the birthday wishes |

Each folder holds its page and the pictures that page uses. Thirteen of the pages carry a short animated film of five illustrated scenes drawn from what the poem says, each scene captioned with the line it pictures (the New Year 2027 page has its own). The film can be paused, and none of it moves for a reader who has asked for no motion. `index.html` at the top is the list of all sixteen.

Nine of the poems can be heard sung, in Tamil and in English: New Year 2027, New Year 2026, Pongal, Mother's Day, Father's Day, Doctors' Day, Independence Day, Diwali and the birthday thanks. Each of those folders holds `song-ta.mp3` and `song-en.mp3`, and the page has two buttons that play them. Nothing plays until a reader asks.

## Rights

See [`LICENSE.md`](LICENSE.md). In short: these works belong to their authors, all rights are reserved, and no open-source licence applies.

## Checking

`python3 tools/check_poems.py` fails when a page gives the wrong address for itself, links to a poem or a file that is not here, lacks its rights line, or still points at an address the collection has left.
