![Layzeecon banner](banner.png)

# Layzeecon

Flat two-color icon pack for Android launchers. Every icon is one solid tile
colour with a clean white glyph, drawn at 512 px and shipped as adaptive
icons (background, foreground and monochrome layers), so any launcher shape
works and themed icons are supported.

- 660+ icons, mapped from each app's real launcher component
- Fully offline: the app holds no INTERNET permission and strips every
  permission inherited from the dashboard library
- Works with launchers that support icon packs, including Lawnchair, Nova
  Launcher, Niagara, Smart Launcher and One UI (via Theme Park)

## Why this exists

I wanted one consistent icon style across my whole app drawer: the same
flat tile-and-glyph treatment for every app, including the Indonesian
banking, e-wallet and local service apps that the big icon packs rarely
cover. No pack I tried did that, so I drew my own.

This is a personal project, built for my own phone and my own habits.
It is published in case it is useful to someone else; there is no
support, roadmap, or feature promise attached to it. Icon requests are
welcome through the app's Icon Request feature and are handled in my
spare time.

## Build

Requires JDK 21 and Android SDK 36.

```
./gradlew assembleDebug
```

## Credits

Dashboard: vendored fork of the CandyBar library (Apache License 2.0), trimmed to this pack's needs.
Icon artwork © 2026 Abdul Kamsi, licensed under CC BY-SA 4.0 (see
LICENSE-ARTWORK.md). The artwork depicts trademarks of their respective
owners; this pack is not affiliated with or endorsed by them.

## License

- Source code: Apache License 2.0 (see `LICENSE`)
- Icon artwork: CC BY-SA 4.0 (see `LICENSE-ARTWORK.md`)
