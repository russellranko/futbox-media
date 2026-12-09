# FUTBOX still-picture Reel workflow (approved 9 Dec 2026)

Every news item can go out as a 10-second still Reel with its own song.

## Steps
1. Rustam sends the photos: first = main photo, second = small circle photo, third = extra carousel photo.
2. Check the news (search), write the short news line for the pink box (new alphabet: Ö, Ğ, Ş, Ç).
3. Render the 9:16 design with reel_templates.py:
   - word2(photo, solid, sub, outline=None, inset=...) — ŞOŞILINÇ! / TEZ ORADA… / QANI, KETTIK! / BÖŞATILDI!
   - match2(photo, home_logo, away_logo, sh, sa, comp, scorers, tags) — match results
   - quote2(photo, inset, text_html, who, role) — quotes
   Logos come from E:\FUTBOX\Logos-named (copy to /home/claude/futbox-assets/logos/).
   Fonts: Russo One (text), Anton (logo) — in fonts.zip.
4. Send the design to Rustam for approval.
5. Song: Suno in Rustam's Chrome (suno.com/create, Simple mode). Prompt: "Instrumental only, no vocals." + mood that fits the story + BPM + "strong from the first second". Suno makes 2 songs: ALWAYS take the first (top) one. Download: song page → ⋯ → Download → MP3 → Download. If Chrome leaves a .tmp file in Downloads, it is the full MP3 — stage and use it.
6. Make the Reel — STANDARD STYLE for all Reel templates and YouTube Shorts (approved 9 Dec 2026), make_animated_reel.py:
   M.make(html, 'word2'|'match2'|'quote2', song.mp3, FUTBOX-reel-<name>.mp4, start=None)
   - the design is split into 2 layers (reel_layers.py): photo layer and text layer
   - photo layer pulses (6% zoom) and shakes (14 px) on the song's bass hits + very slow push-in
   - pink embers and soft pink haze (embers.py, FUTBOX pinks) float slowly up from the bottom and fade out at the headline
     (word2: y 1290, quote2: 1240, match2: 1050) — background only, behind the text
   - text, logo, circle photo and bottom line stay still on top
   - 10 s from the loudest part of the song; H.264 CRF 17, 30 fps, AAC 192k, fades, -14 LUFS
   (make_reel.py = old fully still version, only if Rustam asks for no movement.)
7. Save: song → E:\FUTBOX\REFERENCE\Songs for Reels\<Song name>.mp3, Reel → E:\FUTBOX\Reels\.
8. Send the Reel to Rustam; publish only after he says "Post" (Buffer ig_post_type reels + Telegram channel).

## Design rules (Reel versions)
- Redesigned for Reels, not copies of the feed post.
- Logo higher (top-left, y≈110); photo on top ~1400 px, dark fade, pink glow at the bottom.
- Second photo: bigger circle (≈430 px), lower, pink gradient ring.
- Big word glows pink; the news line under it is in ONE pink box (no gaps between lines).
- Bottom line: "FUTBOL YANGILIKLARI · @FUTBOX.UZ" between two pink lines (no full pink bar).
- Match: league name centred above a dark card with a pink edge (logos, score, scorers); FULL TIME centred at the bottom of the card; whole block placed low; tags under the card.

## Examples
- Animated style test: FUTBOX-short-vini-bench-v3.mp4 (Rustam: "Looks good, save this style for all the reel templates").

## First example
Vini benched v Arsenal, 9 Dec 2026: design v2-word.png, song "Final Whistle" (from 49.6 s), FUTBOX-reel-vini-bench.mp4. Rustam: "Sounds perfect".
