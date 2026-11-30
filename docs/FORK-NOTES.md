# Fork notes

This is a customised copy of [victaphu/glass-home-samsung-tv](https://github.com/victaphu/glass-home-samsung-tv) (MIT, see `LICENSE`). It is unofficial, not affiliated with Samsung, and comes with no warranty. Everything below was tested only on one Samsung TV running Tizen 5.5.

## What changed

- **Dock:** about 25% smaller and anchored bottom-left. The name label follows the focused tile.
- **No `+` or Settings tiles.** Press **Down** from the dock to highlight the photo credit line. Press **OK** for a menu: Add photos, an optional "Visit ..." link (`creditLink` in `app/js/config.js`), Settings, Samsung Smart Hub, Cancel.
- **Dock apps:** TizenTube, YouTube, Spotify, Plex, Media Station X. A tile shows only if the app is installed. Tiles use each app's own icon, or a name tile. Optional `icon` and `plate` fields in `config.js` let you supply your own artwork (not included, because the logos are trademarks).
- **Weather:** Open-Meteo with the `models` option, defaulting to the MeteoSwiss ICON model (about 5 days; days without data are hidden). Set `place`, `latitude`, `longitude` in `config.js`. Clear `model` for Open-Meteo's default.
- **Photo captions:** the credit line shows `title · author · licence_short` from `app/wallpapers/manifest.json`.

## Not included

- Personal photos. Only the upstream CC0 wallpapers are here.
- Any certificate, device ID, IP address or account detail. You create your own (see `docs/INSTALL.md`). Never publish `*.p12`, `*.pwd`, `cert-password.env`, `scripts/tizen-env.sh` or `app/js/local-key.js`.
- A Home-button remap. It needs an undocumented privileged helper, is firmware-specific, and its own authors warn it can fail. If you try anything like it, first confirm a working way back to Samsung's Smart Hub, and save the original values outside the TV.

## Ad-free YouTube (optional, third party)

[TizenTube](https://github.com/reisxd/TizenTube) is an unofficial YouTube client with ad blocking. Using it goes against YouTube's terms. Download its release, inspect it, re-sign it with your own certificate (`tizen package -t wgt -s <profile> ...`) and install it with `tizen install`. It may need Developer Mode's Host PC IP set to `127.0.0.1`, which also stops your computer from connecting.
