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
  - `y:VIDEO_ID[:START]`: YouTube embed, START = seconds into the video; without START the clip starts 30% in (needs tuning).
  - Extra sections: any source can end with `~STEP@FROM-TO` parts, e.g. `y:ID:51~4@47-51~6@120-126`. From clip STEP (1-6) on, FROM-TO (seconds in the track) also plays, in track order; touching sections join. Use it to start on the drop and add the pre-drop sample in front at a later clip, or to unlock a B drop. Works best with YouTube/SoundCloud (full track); Spotify previews are only ~30 s.
- The last field of each song line (A/D/M/S) records where the song came from: A = All Timers (Zeke's playlist), D = Dubstep Detective classics, M = More like this, S = SoundCloud cuts. The game no longer has pool picking (removed 2026-11-29); Unlimited plays all songs.
- Rule (Zeke): no unreleased songs. The 12 tracks from the `secretvirtualriot` SoundCloud were removed on 2026-11-29. Bootlegs/edits that artists released free on SoundCloud are kept for now (Burial, Harlem Shake, Hear That bootlegs; Pressure x Actin Up edit).
- Clips: 1, 2, 4, 7, 11, 16 s; 6 tries. Daily mode uses Spotify songs only; #1 = 2026-11-28, local midnight.
- Daily order: `DAILY` in `index.html` is a fixed list of share IDs for days #1-#30 (2026-11-28 to 2026-12-27). #1 and #2 kept the songs they already had; #3-#30 were shuffled on 2026-11-29 from Spotify songs with a full 16 s preview, one song per artist, no repeated titles, Spooky Riddim excluded. Adding, editing or retiring songs never changes these days. **After day 30 (from 2026-12-28) the game falls back to the old seeded shuffle, which changes whenever songs are added or removed. Extend `DAILY` before then** (append IDs; never change past days). If a day's clip will not load on a device, that device falls back to the shuffle for that day.
- Song line format: `artist|title|sources|pools|ids`.
- Share links: `?s=ID` plays one round of that song ("shared song" mode, own stats). **IDs are frozen**: the 5th field holds the song's ID, written once (from a hash of artist|title when the song was added) and never recomputed, so editing a title or credit does not break links. Never change or reuse an ID. If an ID ever must change, put the new one first and keep the old one after a comma (`newid,oldid`); old links still resolve and the address bar shows the new one. New songs without an ID get the hash at load; give them a frozen ID when adding.
- Retiring songs: do not delete answers that may have been shared. Add `x` to the pools field instead (e.g. `A,x`): the song leaves Daily and Unlimited, still appears in guess suggestions, and its link still plays. Only songs that were never answers should be removed outright. "Share song" after a round and "link" on each `?tune` row copy the link (share sheet only on phones).
- Phones (all iPhone browsers use Safari's engine): embedded YouTube/SoundCloud players may not start sound when the page asks; they need a tap inside the player. So on touch devices: a song's Spotify clip is tried first; if an embedded clip has not started 1.5 s after tapping the speaker, the real player (220 px tall, YouTube needs at least 200 px; phones get YouTube controls on, since controls=0 can disable tap-to-play) is shown under the speaker behind a cover ("Tap here to turn on sound for this song"), and the tap goes through to it; a "Still silent? Show the player" button uncovers all but the title bar so YouTube's own play button can be tapped (the thumbnail may show); after that the song plays normally. The tune page does the same per row. Tested only with a simulated player; confirm on a real iPhone.
- SoundCloud on phones: the widget shows its own overlay whose big "Play on SoundCloud" button opens the SoundCloud app; "Listen in browser" (centred, ~125-151 px from the top) dismisses it and plays in the page. The sound box therefore blocks every tap except a gap over "Listen in browser" (measured 2026-11-29; if SoundCloud changes that layout, this needs re-measuring).
- If a player does not start within 6 s (e.g. iPhone autoplay rules) it falls back to the song's next source or another song.
- Guess autocomplete also offers ~2,500 decoys (`DECOYS` in `index.html`) from ~1,500 artists: other tracks by the game's artists (their Spotify top tracks) plus 19 big Spotify riddim/dubstep/tearout/colour-bass/classics playlists, so most bass artists a player might type show suggestions (Nov 2026). Decoys are never answers; a decoy by the answer's artist counts as amber. Answers and decoys are sorted the same way so the list does not hint. When adding songs by a new artist, add some of their tracks as decoys too.
- `songs.csv`: the original Dubstep Detective day list (with YouTube start times). Reference only; the game does not read it.

## Tuning start times
- Open `/dubdle/?tune`. Per song: "▶ clip" plays exactly what the game plays at the chosen clip step (1-6); the start box sets where clip 1 begins; the lower slider scrubs anywhere in the track and ▶ plays a few seconds from there ("set start" copies that position); "sections" adds `STEP@FROM-TO` parts ("+ here" adds one at the scrub position). Tick "ok" when it sounds right.
- Rule from Zeke: clip 1 should be the drop itself. An iconic pre-drop sample should not be at the start; add it as a section at a later clip.
- Changes and ticks are saved in that browser. "Copy changes" gives lines to paste to Claude, who applies them to `RAW`.

## Clip start history
- 2026-11-29: 17 Spotify clips moved to the drop by loudness analysis (quiet build then loud hit, start 0.15 s before it): Borg, Quiet Down, Quantum Queso, A Cement Bath, Welcome Tune, YAKZ Riddim, Detonate, Menticide, Death Wish, We Don't Play, Fall Apart, REDLINE, Gassed Up, Amnesia (HOL! Remix), Bass Salt, Disconnected Again, Goin' Ham. Not yet checked by ear.
- Force Majeure (mix cut): preview is only 15 s and loud from the start; cannot move. Check by ear whether it has the main drop melody.
- 2026-11-29: Gammer "The Drop": Zeke says the clip was not the drop. The Spotify preview barely reaches it, so YouTube (start 51 s, from Dubstep Detective) now plays first. Not checked by ear.
- YouTube start times come from Dubstep Detective (hand-picked). SoundCloud starts are untested guesses.

## Open questions / risks
- Earlier "not working locally" report: cause never confirmed (maybe the Claude app preview blocking outside audio). Test on the live site, including on a phone.
- SoundCloud and YouTube players are untested in a real browser.
- Spotify may remove preview URLs. Fallback idea (not decided): "local clip" source (`clips/N.mp3`, 16 s at 96 kbps, fixed drop time) with streaming fallback, only with permission or in a private copy.
- Title leaks: players are hidden while playing and Spotify preview files have no title tags, but YouTube/SoundCloud embeds may show the title in the phone's lock screen or notification media controls. Check on a phone.
- Sources: a mix of Spotify previews and YouTube is OK (Zeke, 2026-11-29); SoundCloud embeds too, as long as no title shows. YouTube risks: ads before a video, iPhone autoplay, ~0.25 s timing.
- The hidden YouTube player may conflict with YouTube API terms.
- Idea: add a takedown contact line to the footer (needs a contact address).
- Not added: "sapience" by euphorian & grape milk (not found on Spotify; needs a SoundCloud or YouTube link).

## Plan: move to full-song sources (agreed in principle 2026-11-29, not started)
Why: Spotify previews are a 30 s slice at an unknown point in the song (Spotify does not say where), often miss the drop or build-up, cannot do sections outside that slice, and Spotify stopped giving preview links to new apps in late 2024, so they may disappear.

Status (280 songs): 190 Spotify only, 11 Spotify + YouTube, 38 YouTube only, 41 SoundCloud only. 190 need a full-song source.

1. Gate - phone test first (Zeke): on iPhone (and Android if possible), open `?tune`, play 3 YouTube and 3 SoundCloud songs, then one round in the game. Check: starts within ~2 s of the tap, no ad, lock screen / notification does not show the title. Result decides YouTube-first vs SoundCloud-first, or stop.
2. Find sources for the 190: search each song for an official upload (artist or label channel, e.g. UKF, Never Say Die, Monstercat, Disciple; or the YouTube "Topic" audio) and SoundCloud. Check it is embeddable (YouTube oEmbed). Needs youtube.com allowed in the environment.
3. Source order per song: YouTube or SoundCloud first, Spotify preview last as a fallback.
4. Start times: preview offsets do not carry over. The 38 Dubstep Detective YouTube times do. The rest are set by ear on `?tune` (largest cost). Audio cannot be analysed automatically (downloading from YouTube is against its terms).
5. Daily mode: allow any song with a full source, and switch to the append-only daily order at the same time (pre-launch, so no one loses a day).
6. Later: switch the YouTube player to the official IFrame API script for better timing (~0.25 s now); add a link check for removed videos.

Risks: YouTube pre-roll ads (cannot detect in code; prefer SoundCloud or uploads without ads), title on lock screen / media controls, iPhone autoplay rules, YouTube terms want a visible player, removed videos.

## Song list curation (2026-11-29)
- Rule (Zeke): answers are well-known, tried-and-true songs in the dubstep scene, not deep cuts or short-lived new releases. Zeke's own picks may be newer.
- Zeke's Spotify playlists (owner zekmllr): Dubstep Detective (6MuCaqGujqFeME4qCLmOtB, "recognizable riddim"; mostly the original site's songs plus his additions), Iconic (7KKTXiWqTVqhxVcWAGtJEy), 2021/2022/2025/2026 Bangers, ear worms, Gamer Bangers (not dubstep). The public Spotify page only shows the first 100 tracks of a playlist.
- Added 41: 22 from his Dubstep Detective playlist, 7 from 2021-22 Bangers, 4 biggest from 2025 Bangers, 6 ear worms, 3 Modal Nodes (Unnatural, INFECTED, Delete Him). Picked by artist monthly listeners and Spotify top-10 rank plus judgement; this undercounts riddim (small artists with iconic tracks, e.g. Jotaro), so Zeke's playlists override the numbers.
- Left out on purpose: Headspace, LVL UP, Big Daddy, Luma Drive, leave me alone, Lattice, Chiptune, Ball Licker, Beauty & The Grim, Flatline (small, Zeke OK'd leaving out); Duck Trumpet VIP (original already an answer); most 2025/2026 Bangers (too new; they are decoys).
- Pending: Jeto "Reaching Out" (no Spotify preview; needs YouTube). "More like this" songs stay as answers (Zeke reviewed them). "Disconnected Again" removed (remake).
- 2026-11-29: SoundCloud is being phased out (awkward on phones, can spoil). 25 of the 29 SoundCloud-only songs moved: 15 to Spotify previews (Swag Shit, Bullet Rain remix, Eidolon Hex remix, Train Tune, Emperors, Kream Team, Monster, Poppe, Cobham, Burpham, Shootahs, Edgelords, Luvlee (start 5.0 s), Jackpot remix, Da Pit remix) and 10 to YouTube uploads with auto start (Harlem Shake edit, Riddim N Dabs, Hands Up, Hear That bootleg, Enchantress, Bagnar, Rat King, SOMEWHERE MAD DUBZ VIP, Pressure x Actin Up edit, Sleep Paralysis remix). Most YouTube ones are fan-channel uploads (e.g. Dubstep uNk, Unreleased Fire) and may disappear. Still SoundCloud only: Burial bootleg (only YouTube upload blocks embedding), Soul Siphon, Cortex, Boot Sequence (not found elsewhere). Zeke to decide on those.
- 2026-11-29: SoundCloud support removed entirely (Zeke: the interface is annoying on phones and can spoil). The last 4 SoundCloud-only songs (Burial bootleg, Soul Siphon, Cortex, Boot Sequence) are decoys now. Notes above about the SoundCloud player and its phone overlay are history only.
- Loudness (2026-11-29): Spotify previews varied ~15 dB (e.g. INFECTED -13 LUFS vs median -5). `GAIN` in `index.html` holds a dB adjustment per preview (first 10 chars of the preview id) toward -11 LUFS over the clip (16 s from its start; lowered from -7 on 2026-11-29, Zeke found it too loud); unmeasured previews get -6 dB, measured with `ffmpeg -af ebur128`; boosts are capped at +9 dB, cuts at -12 dB, and a limiter prevents clipping. Works because p.scdn.co sends `Access-Control-Allow-Origin: *`. New songs play unadjusted until measured, so re-measure when adding songs or changing a start. YouTube clips cannot be boosted from the page (cross-origin player), so they are not normalized; YouTube already plays at about -14 LUFS.
