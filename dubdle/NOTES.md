# Dubdle notes

Working notes for Dubdle (`/dubdle/`). Not published on the site (excluded in `_config.yml`), but readable on GitHub.

## Status (2026-11-29)
- Live at https://zekemiller.me/dubdle/, linked from the homepage. **Not shared yet**: still iterating on design, song choice and clip start times.
- Because it is not shared, the daily order may still change freely. **Before launch:** make the daily order append-only, so adding songs does not change past or current days (today it is a seeded shuffle of all Spotify songs, so any added song reshuffles every day).

## Background
- Based on gobui's *Dubstep Detective* (Wayback snapshot of 4 June 2022). Credited in the page footer.
- Goal: public for anyone to play, and easy to share with friends.

## How it works
- Single self-contained file: `index.html`. Songs live in the `RAW` list inside it, one per line: `artist|title|sources|pools`.
- Sources (first one that loads is used, `;`-separated):
  - `s:PREVIEW_HASH:TRACK_ID[:START]`: Spotify 30 s preview (p.scdn.co). START = seconds into the preview (default 0).
  - `y:VIDEO_ID:START`: YouTube embed, START = seconds into the video.
  - `c:user/track[:START]`: SoundCloud widget. Default start is 30% into the track (a guess at the drop).
- Pools: A = All Timers (Zeke's playlist), D = Dubstep Detective classics, M = More like this, S = SoundCloud cuts.
- Clips: 1, 2, 4, 7, 11, 16 s; 6 tries. Daily mode uses Spotify songs only; #1 = 2026-11-28, local midnight.
- If a player does not start within 6 s (e.g. iPhone autoplay rules) it falls back to the song's next source or another song.
- Guess autocomplete also offers ~1,275 decoys (`DECOYS` in `index.html`): other tracks by the same artists, from their Spotify top tracks (Nov 2026). Decoys are never answers; a decoy by the answer's artist counts as amber. Answers and decoys are sorted the same way so the list does not hint. When adding songs by a new artist, add some of their tracks as decoys too.
- `songs.csv`: the original Dubstep Detective day list (with YouTube start times). Reference only; the game does not read it.

## Tuning start times
- Open `/dubdle/?tune`. Pick a clip length, play each song, fix the start, tick "ok" when it sounds right.
- Changes and ticks are saved in that browser. "Copy changes" gives lines to paste to Claude, who applies them to `RAW`.

## Clip start history
- 2026-11-29: 17 Spotify clips moved to the drop by loudness analysis (quiet build then loud hit, start 0.15 s before it): Borg, Quiet Down, Quantum Queso, A Cement Bath, Welcome Tune, YAKZ Riddim, Detonate, Menticide, Death Wish, We Don't Play, Fall Apart, REDLINE, Gassed Up, Amnesia (HOL! Remix), Bass Salt, Disconnected Again, Goin' Ham. Not yet checked by ear.
- Force Majeure (mix cut): preview is only 15 s and loud from the start; cannot move. Check by ear whether it has the main drop melody.
- YouTube start times come from Dubstep Detective (hand-picked). SoundCloud starts are untested guesses.

## Open questions / risks
- Earlier "not working locally" report: cause never confirmed (maybe the Claude app preview blocking outside audio). Test on the live site, including on a phone.
- SoundCloud and YouTube players are untested in a real browser.
- Spotify may remove preview URLs. Fallback idea (not decided): "local clip" source (`clips/N.mp3`, 16 s at 96 kbps, fixed drop time) with streaming fallback, only with permission or in a private copy.
- The hidden YouTube player may conflict with YouTube API terms.
- Idea: add a takedown contact line to the footer (needs a contact address).
- Not added: "sapience" by euphorian & grape milk (not found on Spotify; needs a SoundCloud or YouTube link).
