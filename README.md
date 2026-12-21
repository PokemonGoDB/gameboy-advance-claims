# Game Boy Advance translations in progress

Who is translating which **Japanese-only** Game Boy Advance game right now, so two of us do not spend
weeks (and a lot of AI usage) on the same game. Check here before starting a game; put your name on it when you
start; record your patch when you release it, or take your name off if you give up.

The same list, with filters and every game's English status, is at
[swanrevival.com/gameboy-advance](https://swanrevival.com/gameboy-advance/). It reads this repository, so a change here shows
there within ten minutes.

## In progress

<!-- board:start -->
| Game | System | Who | Language | Status | Since | Last update | English patches already out | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Black Black - Bura Bura** | Game Boy Advance | [PokemonGoDB](https://github.com/PokemonGoDB) | English | working | 2026-12-13 | 2026-12-13 | none |  |
| **From TV Animation One Piece - Nanatsu-jima no Daihihou** | Game Boy Advance | [PokemonGoDB](https://github.com/PokemonGoDB) | English | working | 2026-12-13 | 2026-12-13 | none |  |
| **Magical Vacation** | Game Boy Advance | [mariovirgili](https://github.com/mariovirgili) | English | working | 2026-12-21 | 2026-12-21 | [Magicalpatcher v1.0](https://www.romhacking.net/translations/2662/) | Full retranslation from scratch (2016 patch leaves untranslated text, ending and soft-locks) |
| **Sakura Momoko no UkiUki Carnival** | Game Boy Advance | [GrouchoGlasses42](https://github.com/GrouchoGlasses42) | English | working | 2026-12-21 | 2026-12-21 | none |  |

4 games in progress. ⚠️ = no update for more than 30 days: ask before assuming it is still being worked on.

Of the 499 Japanese-only games on the list: 366 have no English patch, 13 only an unfinished one, 110 a complete English patch, and 10 are already in English.
<!-- board:end -->

The table is redrawn about a minute after every change to [`claims.json`](claims.json) or
[`titles.json`](titles.json).

## The games

[`titles.json`](titles.json) tracks Japanese retail Game Boy Advance games and editions with
content missing from overseas releases. It records known English patches for each game.

| `english` | Meaning |
| --- | --- |
| `none` | No English patch is known. |
| `partial` | Only unfinished English patches (listed in `patches`). |
| `patch` | A complete English fan translation exists (listed in `patches`). |
| `native` | The Japanese release already has English text; nothing to translate. Check before claiming anyway. |

A game is named by its [No-Intro](https://no-intro.org/) name without the bracketed parts:
"Fire Emblem - Fuuin no Tsurugi (Japan)" is `Fire Emblem - Fuuin no Tsurugi`. Games that came out in
English under another name are not on the list. If you find a game that should not be here, or a patch
the list does not know about, fix the line (or open an issue).

For catalog updates use the [shared No-Intro comparison](https://github.com/PokemonGoDB/gameboy-claims/blob/main/tools/README.md#checking-current-catalogs)
with `--system gba` and this repository’s `titles.json`. Check the content of regional matches before excluding them.
Medarot G and Medabots AX have different stories. Duel Masters 3 and Shadow of the Code are separate games.

## Using it

Get the one file you need (Python 3.8 or newer, no packages):

```bash
curl -fsSLO https://raw.githubusercontent.com/PokemonGoDB/gameboy-advance-claims/main/claim.py
```

| You want to | Run |
| --- | --- |
| See everything in progress | `python3 claim.py list` |
| Find games nobody has started | `python3 claim.py open` (add `--search "medarot"`, `--partial`) |
| Know whether a game is free | `python3 claim.py check "Medarot Navi"` |
| Put your name on a game | `python3 claim.py claim "Medarot Navi - Kabuto"` |
| Say you are still on it (refreshes the date) | `python3 claim.py claim "Medarot Navi - Kabuto"` again |
| Pause it, or leave a note | `python3 claim.py claim "Medarot Navi - Kabuto" --status paused --note "back in January"` |
| Record your released patch (and take your name off) | `python3 claim.py release "Medarot Navi - Kabuto" --version 1.0 --url https://...` |
| Take your name off without a release | `python3 claim.py done "Medarot Navi - Kabuto"` |

The game can be a full title, part of one (`"medarot navi kabuto"`), or the ROM's CRC32. For a language other than
English add `--lang Spanish`; two people can hold the same game in different languages. `release --partial`
records a patch that does not translate the whole game yet.

`check` ends with one of these answers:

| Answer | Exit code | Meaning |
| --- | :---: | --- |
| `FREE` or `YOURS` | 0 | Nobody else has claimed it and there is no complete English patch. |
| `TAKEN` | 1 | Someone else is working on it. Do not start; ask them. |
| `FREE, BUT ALREADY TRANSLATED` or `ALREADY IN ENGLISH` | 2 | Nobody is working on it, but it is already playable in English. |

Reading works for anyone. Changing the list needs push access to this repository and a signed-in
[`gh`](https://cli.github.com/) command, or a token in `GH_TOKEN`. The command takes your name from that
account; `--who NAME` overrides it.

**No command line?** [Edit `claims.json` on GitHub](https://github.com/PokemonGoDB/gameboy-advance-claims/edit/main/claims.json)
and add a block like this one inside `"claims": [ ... ]` (blocks are separated by commas). The game must be
spelled exactly as in [`titles.json`](titles.json):

```json
{
  "game": "Medarot Navi - Kabuto",
  "system": "Game Boy Advance",
  "who": "your-github-name",
  "language": "English",
  "status": "working",
  "since": "2026-12-13",
  "updated": "2026-12-13",
  "note": ""
}
```

To record a release by hand, find the game's line in `titles.json`, add
`{"by": "your-name", "version": "1.0", "status": "complete", "url": "https://..."}` to its `patches`, and set
`english` to `patch` (`partial` if the patch is unfinished).

If a file is broken after an edit, the Board run on the Actions tab fails and says which line is wrong.
