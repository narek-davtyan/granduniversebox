# Making stations for Grand Universe Box

Grand Universe Box plays radio stations that you make from **your own music and your own clips**. It comes with no music and no stations of its own (the free example stations are made-up). Use only audio, images and texts you own or have the right to use.

There are three ways to make a station. Start with the first.

1. **The station editor (Mac and Windows)** — a window with everything in one place.
2. **Folders by hand** — copy files into a folder with the right names (any computer; the Mac, Windows, iPhone and iPad apps all play them).
3. **With an AI assistant (Mac and Windows)** — the app's connector lets an assistant create and fill stations for you.

Stations are **made on a Mac or a Windows PC** (the Windows version is a beta). The iPhone and iPad play stations made there, or downloaded with **Get Stations**.

## 1. What a station is

A station is a **folder** (or a closed `.gub` file made from one) that holds:

- `station_logic.json` — the station's name, world, DJ and the list of everything in it (the editor writes it for you);
- your **songs** (FLAC, MP3, AAC/M4A, WAV, AIFF …);
- optional **clips** (WAV): DJ talk, station IDs, ads, news, weather, traffic, time checks and more, each kind in its own sub-folder;
- **artwork** (genre stations only): a square PNG, 512–4096 px, up to 10 MB. A genre station needs its artwork to be closed; the app makes the station's colours from it.

Stations belong to a **world** (a made-up place and a year, for example "Port Halcyon 1986"). A world can hold several stations; a station can hold several genres, each with its own DJ.

There are three kinds of folder:
- **Genre station** — the one you listen to: songs, clips, a DJ and artwork.
- **Station-wide** — clips shared by every genre of one station (its IDs, news, ads …). It has no songs of its own and **no artwork**: the player and its colours always come from the genre station on air.
- **World-wide** — clips shared by every station of a world (weather, traffic, news of the city). Also no artwork.

The library folder:
- **Mac:** choose it with the folder button under the player.
- **iPhone / iPad:** the app's folder in the Files app (On My iPhone ▸ GUB). Copy station folders or `.gub` files there, then tap Rescan.
- **Windows (beta):** choose the library folder in the app.

If the library holds several copies of the same station, the app plays the **newest version**; if the versions are equal, the **higher quality**; if those are equal too, the **closed `.gub`** rather than the open folder. A copy that isn't used is only noted, it is not a problem.

## 2. The editor (Mac and Windows)

1. Choose **Station ▸ Add New Station…** (⇧⌘N on the Mac). On Windows the same commands are in the app's menus: **Add New Station…** and **Modify Station**. The editor stays open after each Save; **Modify Station** opens it on a station you already have.
2. In its Content tab, pick or type the world, the era (a year), the station name, the genre and the DJ. A DJ can be a named host, `+` (any host may voice it) or `=` (music only, no host).
3. Add your **songs** (drag them in). The app reads their tags (artist, title, album, year). A song without tags asks for them.
4. Add **clips** for each kind (intros, IDs, ads …) — drag WAV files onto the kind. The table marks in orange what needs a look (a clip that would never play, a name that matches no song) and offers the fix.
5. For a genre station, set the **artwork**; the app makes the station's colours from it (you can change them). Station-wide and world-wide folders have no artwork, so the editor doesn't show that box for them.
6. Optionally choose what the station **never airs** (commercials, sponsors, news, weather, traffic, sports, horoscopes): nothing of those kinds plays on that genre station, not even from its station-wide or world-wide folder.
7. Press **Save** (a summary shows what will happen first). The station plays at once, and every Save makes a **newer version**. The app then measures loudness, cue points and the rest in the background.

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

## 4. Closing and sharing a station (Mac and Windows)

- **Close Station (.gub)** (Station menu on the Mac) turns the open folder into one signed, protected `.gub` file. Play the station first, so its loudness, cue points and formats are measured; a genre station also needs its artwork. Closed stations play on any copy of the app but can't be opened in other programs. Anyone can **reopen** one in the Mac or Windows app as a new open copy, so share only what you have the right to share.
- **The `.gub` keeps the folder's version**, so it has the same version as the folder it was made from. From then on the closed station plays and the open folder stays as its editable copy (or delete it). To change a closed station, use **Reopen**, which makes a new open copy with a newer version; after your changes, close it again.
- **Convert Station to MP3** (Station menu on the Mac; also in the Windows app) makes an MP3 320 kbps copy of a FLAC genre station (44.1 kHz, or 48 kHz from a 48 kHz or higher station), as an open station or straight into a closed `.gub`, to save disk space. It has the same version as the FLAC, which keeps playing (higher quality), and is made once per version. Station-wide and world-wide folders are not converted: the MP3 station uses the same ones.
- **Share** a `.gub`: send the file (AirDrop, Mail, a link), or put it on the web — a catalogue or a GitHub Release — and others add it with **Get Stations** (change the address to yours) or by opening the file (Mac: File ▸ Import Station; Windows: **Import Station (.gub)**).
- **To another device on the same Wi-Fi:** switch on Settings ▸ Connections ▸ Broadcast with Share closed stations; on the other device open Get Stations, choose the computer under On this network and type its access code. An iPhone or iPad shares too: Settings ▸ Library ▸ Share My Stations. The computer's list has every closed station on the Mac, at its newest version and in every quality (for example both the FLAC and the MP3 `.gub`), including station-wide and world-wide ones.

### Publishing your own catalogue
1. Close your stations; put the `.gub` files into a GitHub Release (assets).
2. Make the catalogue file with `tools/gab_catalogue.py` (it lists each file with its size and checksum) and save it as `stations/index.json` on your website.
3. Give people that address: they paste it into **Get Stations** and choose the stations they want. Every download is checked (size, checksum, signature) before it is added.

## 5. With an AI assistant (Mac and Windows)

Switching on the Local API in the app's settings turns on a connector that stays on your Mac. An assistant that supports it can read your library, create stations, add songs and clips (named by the rules above), fix what the editor marks, and close stations — always asking the app, which checks everything the editor would. It is off until you switch it on. On the Mac, switch it on in the app's settings and set up the connector (see the [API reference](https://narek-davtyan.github.io/granduniversebox/api.html)). On Windows, switch it on in **Settings ▸ Connections ▸ Local API**; the app then answers at an address on your own PC (`http://127.0.0.1:<port>/mcp`, with the access token shown there).

## Help

Questions and problems: open an issue on this repository.
