🇷🇺 [Русская версия](Home)

# SteamGiftBot wiki

SteamGiftBot enters game giveaways on its own and messages you on Telegram
when you win something. This wiki covers everything from installation to
adding your own site to the farm.

![Farm overview](https://raw.githubusercontent.com/PalmaLuv/SteamGiftBot/botfarm/docs/images/overview.png)

## Getting started

1. [Installation](Installation-EN): Python, a virtual environment, dependencies.
2. [First farm run](First-Farm-Run-EN): panel password, address, first site.
3. [Connecting sites](Connecting-Sites-EN): how to copy a cookie as cURL
   in any browser.

Only need SteamGifts and no server? Then read
[Command-line bot](Command-Line-Bot-EN).

## The farm and the command-line bot

| | Command-line bot | Bot farm |
| --- | --- | --- |
| Sites | SteamGifts | SteamGifts, IndieGala, OpiumPulses, free Steam games, GOG, itch.io |
| Control | terminal, `config.ini` | web panel (phone included) and Telegram commands |
| Where it runs | anywhere; there is an `.exe` and Docker | on a server or a home computer that stays on |
| Trying it without spending | `--dry-run` | the Preview (Что возьмёт) tab |
| Working hours, limits, presets | — | yes |
| Key activation through ASF | — | yes |

## Sites

| Site | What it does | Connection |
| --- | --- | --- |
| [SteamGifts](SteamGifts-EN) | giveaways for points (P) | cookie |
| [IndieGala](IndieGala-EN) | giveaways for Galasilver (iS) | cookie |
| [OpiumPulses](OpiumPulses-EN) | free giveaways and giveaways for OP | cookie |
| [Free Steam games](Free-Steam-Games-EN) | games Steam gives away to keep forever | ArchiSteamFarm |
| [GOG](GOG-EN) | the giveaway on the GOG home page | cookie |
| [itch.io](itch-io-EN) | games at 100% off | cookie |

## Everything else

- **Panel:** [Web panel](Web-Panel-EN) · [Farm settings](Farm-Settings-EN) ·
  [Rules and filters](Rules-and-Filters-EN) · [Wins and keys](Wins-and-Keys-EN) ·
  [Log and history](Log-and-History-EN)
- **Connections:** [Telegram](Telegram-EN) · [ArchiSteamFarm](ArchiSteamFarm-EN) ·
  [Panel on your phone](Mobile-Panel-EN)
- **Server:** [Server and service](Server-and-Service-EN) · [Security](Security-EN) ·
  [Files and data](Files-and-Data-EN)
- **Reference:** [Troubleshooting](Troubleshooting-EN) · [Panel API](Panel-API-EN) ·
  [Development](Development-EN)

The [README](https://github.com/PalmaLuv/SteamGiftBot/blob/botfarm/README.md) also has English documentation.
