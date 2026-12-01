# Making stations for Grand Universe Box

Grand Universe Box plays radio stations that you make from **your own music and your own clips**. It comes with no music and no stations of its own (the free example stations are made-up). Use only audio, images and texts you own or have the right to use.

There are three ways to make a station. Start with the first.

1. **The station editor (Mac)** — a window with everything in one place.
2. **Folders by hand** — copy files into a folder with the right names (any computer; the iPhone and iPad play them too).
3. **With an AI assistant (Mac)** — the app's connector lets an assistant create and fill stations for you.

## 1. What a station is

A station is a **folder** (or a closed `.gub` file made from one) that holds:

- `station_logic.json` — the station's name, world, DJ and the list of everything in it (the editor writes it for you);
- your **songs** (FLAC, MP3, AAC/M4A, WAV, AIFF …);
- optional **clips** (WAV): DJ talk, station IDs, ads, news, weather, traffic, time checks and more, each kind in its own sub-folder;
- optional **artwork**: a square PNG, 512–4096 px, up to 10 MB.

Stations belong to a **world** (a made-up place and a year, for example "Port Halcyon 1986"). A world can hold several stations; a station can hold several genres, each with its own DJ.

The library folder:
- **Mac:** choose it with the folder button under the player.
- **iPhone / iPad:** the app's folder in the Files app (On My iPhone ▸ GUB). Copy station folders or `.gub` files there, then tap Rescan.

## 2. The editor (Mac)

1. Choose **Station ▸ Add New Station…** (⇧⌘N). The editor stays open after each Save; **Modify Station** opens it on a station you already have.
2. In its Content tab, pick or type the world, the era (a year), the station name, the genre and the DJ. A DJ can be a named host, `+` (any host may voice it) or `=` (music only, no host).
3. Add your **songs** (drag them in). The app reads their tags (artist, title, album, year). A song without tags asks for them.
4. Add **clips** for each kind (intros, IDs, ads …) — drag WAV files onto the kind. The table marks in orange what needs a look (a clip that would never play, a name that matches no song) and offers the fix.
5. Set the **artwork**; the app makes the station's colours from it (you can change them).
6. Press **Save** (a summary shows what will happen first). The station plays at once. The app then measures loudness, cue points and the rest in the background.

## 3. Clip file names

Every clip is a **WAV** file with a unique name inside its kind. The name says which song or part of the day it belongs to:

| Kind | What it is | Name |
|---|---|---|
| Intro / Outro / Mid / Remark | talk over the start / end / middle of a song, or a remark about it | `Artist - Title[1].wav` (that song), `Artist --[1].wav` (any song of the artist) |
| Time check | the time of day | ends with `morning`, `day`, `afternoon`, `evening` or `night` |
| Weather | a weather report | ends with `sunny`, `cloudy`, `rain`, `storm`, `snow`, `fog`, `wind`, `heat`, `cold` … |
| Traffic, shift opener / closer | by part of the day | ends with the part of the day |
| Station ID, sweeper (≤ 30 s), stinger (≤ 5 s), commercial, newscast, comment, story, call | any name | any |

The part of the day: morning 05–09, day 10–11, afternoon 12–16, evening 17–22, night 23–04. The full rules (every kind, where each is read, how often it plays) are in the app's Guide (Help ▸ Grand Universe Box Guide, the chapters under *Making stations*).

## 4. Closing and sharing a station (Mac)

- **Station ▸ Close Station (.gub)** turns the open folder into one signed, protected `.gub` file. Closed stations play on any copy of the app but can't be opened in other programs, and only the editor who closed one can reopen it. Keep a backup of your editor key: export the preferences file (Settings ▸ Library ▸ Preferences file ▸ Export…).
- **Share** a `.gub`: send the file (AirDrop, Mail, a link), or put it on the web — a catalogue or a GitHub Release — and others add it with **Get Example Stations** (change the address to yours) or by opening the file.
- **To your own iPhone:** Settings ▸ Listen to My Mac ▸ Stations on This Mac.

### Publishing your own catalogue
1. Close your stations; put the `.gub` files into a GitHub Release (assets).
2. Make the catalogue file with `tools/gab_catalogue.py` (it lists each file with its size and checksum) and save it as `stations/index.json` on your website.
3. Give people that address: they paste it into **Get Example Stations** and choose the stations they want. Every download is checked (size, checksum, signature) before it is added.

## 5. With an AI assistant (Mac)

Switching on the Local API in the app's settings turns on a connector that stays on your Mac. An assistant that supports it can read your library, create stations, add songs and clips (named by the rules above), fix what the editor marks, and close stations — always asking the app, which checks everything the editor would. It is off until you switch it on.

## Help

Questions and problems: open an issue on this repository.
