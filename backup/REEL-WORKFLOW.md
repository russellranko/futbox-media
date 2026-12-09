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
6. Make the Reel: python3 make_reel.py design.png song.mp3 FUTBOX-reel-<name>.mp4 (picks the loudest 10 s; H.264 CRF 16, 30 fps, AAC 192k, fades, -14 LUFS).
7. Save: song → E:\FUTBOX\REFERENCE\Songs for Reels\<Song name>.mp3, Reel → E:\FUTBOX\Reels\.
8. Send the Reel to Rustam; publish only after he says "Post" (Buffer ig_post_type reels + Telegram channel).

## Design rules (Reel versions)
- Redesigned for Reels, not copies of the feed post.
- Logo higher (top-left, y≈110); photo on top ~1400 px, dark fade, pink glow at the bottom.
- Second photo: bigger circle (≈430 px), lower, pink gradient ring.
- Big word glows pink; the news line under it is in ONE pink box (no gaps between lines).
- Bottom line: "FUTBOL YANGILIKLARI · @FUTBOX.UZ" between two pink lines (no full pink bar).
- Match: league name centred above a dark card with a pink edge (logos, score, scorers); FULL TIME centred at the bottom of the card; whole block placed low; tags under the card.

## First example
Vini benched v Arsenal, 9 Dec 2026: design v2-word.png, song "Final Whistle" (from 49.6 s), FUTBOX-reel-vini-bench.mp4. Rustam: "Sounds perfect".
