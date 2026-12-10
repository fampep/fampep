# About me

I build AniFuse, an open-source anime and manga app for Android phones and Android TV, along with the services behind it.

Most of my work is in Kotlin and Jetpack Compose on the Android side, Go and PostgreSQL for the account service, and plain JavaScript for the website. I care about apps that are fast, readable and honest about what they do.

## Stats

![GitHub stats](https://github-readme-stats.vercel.app/api?username=fampep&show_icons=true&hide_border=true)

![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=fampep&layout=compact&hide_border=true)

![Commit streak](https://streak-stats.demolab.com?user=fampep&hide_border=true)

## What I work with

- **Languages:** Kotlin, Go, JavaScript, SQL
- **Android:** Jetpack Compose, Media3, Room, WorkManager
- **Server:** Go, PostgreSQL, Docker, Caddy
- **Web:** static HTML, CSS and JavaScript, no framework

## Projects

| Project | What it is | Language |
|---|---|---|
| [AniFuse-android](https://github.com/fampep/AniFuse-android) | The Android app: player, manga reader, library and chat | Kotlin |
| [anifuse-releases](https://github.com/fampep/anifuse-releases) | Published APKs and release notes | |
| [anikitty.moe](https://anikitty.moe) | The website, with the download page and changelog | JavaScript |

## AniFuse

Download: [releases](https://github.com/fampep/AniFuse-android/releases). Every build is signed and published with its checksum. Stable cuts are full releases and development builds are pre-releases. Android 8.0 or newer on a phone; the TV build pairs with the phone app by QR code.

**Watching**
- A player with skip intro and outro, playback speed, quality and subtitle controls, and a seek bar with a preview.
- Several sources are tried for an episode, and the app moves to the next one when a source cannot play it.
- Subtitles, audio track, quality and speed are remembered for each show.
- Sleep timer, night mode, picture-in-picture, and a cast option.

**Reading**
- A manga reader that pages sideways or reads as one column, with zoom and page fit remembered for each series.
- Chapter downloads that open with no connection.
- Related titles, volume grouping, and a marker when a series has new chapters.

**Library**
- One library for anime and manga, with a continue shelf, filters, sorting and a merged history.
- Progress stays on the device and syncs to MyAnimeList when you connect it.

**Community**
- A global chat with text, GIFs, reactions and replies, opened from a floating button.
- A level and rank system with badges, and a leaderboard.

**Android TV**
- The same app for the TV, driven by the remote, with focus that stays where you left it.

## Notes

AniFuse is unofficial and is not affiliated with MyAnimeList, AniList, any studio or any streaming site. It hosts no video: a stream plays only when a third-party site returns one, and you are responsible for the laws where you are.

Licensed under the Apache License 2.0.
