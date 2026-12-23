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
| **Medarot G - Kabuto** | Game Boy Advance | [PokemonGoDB](https://github.com/PokemonGoDB) | English | working | 2026-12-23 | 2026-12-23 | none |  |
| **Medarot G - Kuwagata** | Game Boy Advance | [PokemonGoDB](https://github.com/PokemonGoDB) | English | working | 2026-12-23 | 2026-12-23 | none |  |
| **Sakura Momoko no UkiUki Carnival** | Game Boy Advance | [GrouchoGlasses42](https://github.com/GrouchoGlasses42) | English | working | 2026-12-21 | 2026-12-21 | none |  |
| **Shin Megami Tensei - Devil Children - Koori no Sho** | Game Boy Advance | [PokemonGoDB](https://github.com/PokemonGoDB) | English | working | 2026-12-23 | 2026-12-23 | [cj_iwakura (unfinished)](https://retrogametalk.com/repo/gba-roms/shin-megami-tensei-devil-children-2-koori-no-sho-japan/) |  |
| **Wizardry Summoner** | Game Boy Advance | [mariovirgili](https://github.com/mariovirgili) | English | working | 2026-12-23 | 2026-12-23 | none |  |

5 games in progress. ⚠️ = no update for more than 30 days: ask before assuming it is still being worked on.

Of the 499 Japanese-only games on the list: 363 have no English patch, 13 only an unfinished one, 113 a complete English patch, and 10 are already in English.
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

## Contributor pilot

Reading is public. [Apply for access](https://github.com/PokemonGoDB/gameboy-advance-claims/issues/new?template=access.yml)
to manage your own projects. No repository write access is needed.
Update your copy once with the download above or `git pull --ff-only` in a clean clone.
Sign in with `gh auth login` or use a token with Issues read and write permission.

Writes open **public GitHub issues**. Keep private details out of notes. The bot processes only the
original body. Editing or reopening a request will not apply it again. The CLI prints a link and waits
up to about two minutes. Check that link before retrying.
A preview that would require review closes automatically. Submit without `--dry-run` to request review.
Exit codes are 0 for accepted, 1 for taken,
3 for review, 70 for errors or rejection and 75 for pending. Try a preview without publishing changes:

```bash
python3 claim.py --dry-run claim "Mother 3"
```

- Claim, refresh, pause and drop your own projects. Use plain text notes. Shared claims
  (`--anyway`), links in notes and more than ten current claims by default need review.
- For automatic English releases, hold the English claim or update your own existing credit.
  Use a published GitHub release tag URL from an approved repository. The version must
  match the end of the tag or the release title. For example, a title ending in
  `English v0.9.1` accepts `--version 0.9.1` even if the tag still ends in `_0.9`.
  Use `--by` only for registered credits. Partial releases
  also remove your claim, so claim again if work continues.
- For other sources or exceptions, a maintainer reviews the open issue. Without the CLI,
  open a regular issue describing your project or correction.

### Maintainers

Verify the application author and repository ownership. Use `gh api users/LOGIN --jq .id`
and `gh api repos/OWNER/REPO --jq .id` to obtain numeric IDs. Add the account to
[contributors.json](contributors.json) with a stable `who`, unique alternative `credits`
and exact release repository names mapped to IDs. Keep names unique ignoring case.
Remove the entry to disable automated requests. GitHub write access is separate. Source checks establish provenance, not file safety.

For exceptions, apply a reviewed correction manually or register a new source and have the
contributor resubmit. Closing or editing the issue never authorizes a change. Check the
board before retrying a failed run. A release and claim removal publish in one commit.
