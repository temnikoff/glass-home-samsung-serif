# Glass Home for Samsung Serif and other Tizen TVs

A minimal, dark-glass home screen for Samsung Tizen TVs: a full-screen photo, a clock, a MeteoSwiss weather card and a small dock of the apps you actually use. No ads, no recommendations, no tracking.

This is an unofficial fork of [victaphu/glass-home-samsung-tv](https://github.com/victaphu/glass-home-samsung-tv) (MIT). It is not affiliated with Samsung. It was tested on one 2020 Samsung lifestyle TV running Tizen 5.5. **The Serif model itself has not been tested.** Treat other models as unverified; upstream lists the TVs people have reported working.

## Screenshots

Desktop preview with sample weather data. Personal details are blurred.

![Home screen with the compact dock](docs/screenshots/serif/home.jpg)

![Photo-credit menu, opened with Down then OK](docs/screenshots/serif/caption-menu.jpg)

## What this fork adds

- **Compact dock, bottom-left.** About 25% smaller than upstream, so most of the photo stays visible. The app name appears under the focused tile.
- **A photo-credit menu instead of `+` and Settings tiles.** On the remote, press **Down** from the dock to highlight the photo caption (it underlines). Press **OK** for a menu:
  - Add photos (the phone upload page)
  - Visit *your link* (optional, set `creditLink`)
  - Settings
  - Samsung Smart Hub (opens Samsung's own home screen)
  - Cancel
- **Weather from MeteoSwiss.** Uses the free [Open-Meteo](https://open-meteo.com/) API with the MeteoSwiss ICON model (about 5 days; days without data are hidden). Switch model with `weather.model`.
- **Apps:** TizenTube, YouTube, Spotify, Plex and Media Station X are preconfigured. A tile only appears if that app is installed on the TV.
- **Name tiles or real icons.** Tiles use the app's own icon, or the app's name. Put your own artwork under `app/img/` and point an app's `icon` at it. Add `plate: true` for artwork with a light background. Brand logos are not included.
- **Captions.** The line under the dock reads `title · author · licence_short`, taken from `app/wallpapers/manifest.json`.

Unchanged from upstream: rotating photos with a slow drift, screensaver and evening dimming, the password-protected photo website on your home network, and the tests in `dev/`.

## Quick start

1. Put the TV in Developer Mode, install Samsung's Tizen command-line tools, and create your own free Samsung certificates. Follow [docs/INSTALL.md](docs/INSTALL.md) step by step. You need a free Samsung account and about an hour the first time.
2. Copy `scripts/tizen-env.example.sh` to `scripts/tizen-env.sh` and fill in your TV's address, profile name and device ID.
3. Edit `app/js/config.js`:

   | Setting | What it does |
   |---|---|
   | `weather.place`, `latitude`, `longitude` | Your town. Find coordinates with Open-Meteo's geocoding search. |
   | `weather.model` | `meteoswiss_icon_seamless` (Swiss data), or empty for Open-Meteo's default. |
   | `weather.temperatureUnit` | `celsius` or `fahrenheit`. |
   | `locale` | Date and clock format, for example `en-GB`. |
   | `apps` | Dock apps, in order. Match by Tizen app ID or name. |
   | `creditLink` | Optional website shown as "Visit ..." in the caption menu. |
   | `photoService` | `false` turns off the phone upload website. |

4. Build and install:
   ```sh
   scripts/build.sh
   scripts/install.sh
   ```
5. To start Glass Home when the TV turns on, pin it first on the Home row, then turn **Start with Smart Hub Home** off and **Autorun Last App** on (Settings → All Settings → General & Privacy → Start Screen Options). Menu names vary by model and software version.

To find a missing app's ID, with Developer Mode on:
```sh
. scripts/tizen-env.sh && sdb -s "$TV" shell 0 vd_applist | grep -E "app_title|app_tizen_id"
```

## Remote controls

| Key | Action |
|---|---|
| Left / Right | Move along the dock |
| OK | Open the focused app |
| Hold OK | Move or hide the focused tile |
| Down | Highlight the photo caption, then OK for its menu |
| Up / Back | Leave the caption menu |

## Limits

- **It does not replace Samsung's Home screen.** The Home button still opens Smart Hub. Remapping it needs an undocumented privileged helper that is specific to a model and firmware version. It is not included, and I do not recommend it without a confirmed way back to Smart Hub and a saved copy of the original settings.
- **You sign it yourself.** There is no prebuilt package: the install must be signed with certificates tied to your TV. Certificates last one year.
- **Developer Mode:** it opens a connection on your home network. Turn it off when you are done, or keep it on a trusted network only.
- **A major TV software update can remove sideloaded apps.** You would reinstall.
- **TizenTube** is a separate third-party project, not part of this repository. Blocking YouTube ads goes against YouTube's terms. YouTube Premium is the official option.

## Keep private

Never commit or share these: `*.p12`, `*.pwd`, `cert-password.env`, `scripts/tizen-env.sh`, `app/js/local-key.js`, built `.wgt` files, or your TV's device ID and address. They are already in `.gitignore`.

## Documentation

- [docs/INSTALL.md](docs/INSTALL.md): full install guide
- [docs/SAMSUNG-SETTINGS.md](docs/SAMSUNG-SETTINGS.md): TV settings that reduce ads and tracking
- [docs/FORK-NOTES.md](docs/FORK-NOTES.md): what differs from upstream
- [README-upstream.md](README-upstream.md): the original README

## Credits and licence

MIT, see [LICENSE](LICENSE). Original project by victaphu; this fork keeps its licence and credits ([CREDITS.md](CREDITS.md)). Bundled photos are public domain (CC0). Weather data from [Open-Meteo](https://open-meteo.com/) (CC BY 4.0) and MeteoSwiss open data.
