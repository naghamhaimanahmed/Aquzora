# Marketing video

- `atr-promo.mp4`: 31 s vertical promo (1080×1920, 30 fps) with an original soundtrack
- `atr-promo-silent.mp4`: the same video without sound, for adding music in Instagram, TikTok or CapCut
- `atr-promo-cover.jpg`: the end card, for use as the cover image

## Rebuilding it

The video is built from the site's own product photos and fonts (`source/`):

```sh
node marketing/source/render.js /tmp/frames 30          # writes /tmp/frames/f00000.jpg … (Playwright + Chromium)
python3 marketing/source/music.py /tmp/music.wav        # numpy
ffmpeg -framerate 30 -i /tmp/frames/f%05d.jpg -i /tmp/music.wav -c:v libx264 -crf 17 -pix_fmt yuv420p \
  -c:a aac -b:a 192k -shortest -movflags +faststart marketing/atr-promo.mp4
```

Products, texts and timings are at the top of the `<script>` in `source/scene.html`.

# Cinematic brand film (22.5 s)

- `atr-cinematic.mp4`: 1080×1920, 30 fps, original score at 80 BPM (every cut lands on a beat)
- `atr-cinematic-silent.mp4`: the same picture without sound, for adding a licensed track in Instagram or TikTok (pick one around 80 or 160 BPM)
- `atr-cinematic-cover.jpg`: end-card cover

30-second version: `atr-cinematic-30s.mp4`, `atr-cinematic-30s-silent.mp4` and `atr-cinematic-30s-cover.jpg`. It adds
Laverne Queen Rose (12–15 s) and Osma Noir (15–18 s, entering on a whip pan) and a longer end card (24–30 s); the cuts
fall at 3, 6, 9, 12, 15, 18, 18.75, 19.5, 20.25, 21 and 24 s. Built from `scene30.html` (`SCENE=scene30.html node render.js …`)
and `music30.py`.

Source in `cinematic-source/`: `cutout.py` cuts the bottles out of the site photos (rembg), `tex.py` makes the smoke and grain
textures, `scene.html` is the animated scene (served over http so masks load), `render.js` renders it frame by frame with
Playwright, and `music.py` composes the score (numpy/scipy).

# Website film (silent loop)

`public/assets/video/atr-film-desktop-hd.(webm|mp4)` (2560×1440), `atr-film-desktop.(webm|mp4)` (1920×1080) and
`atr-film-mobile.(webm|mp4)` (1280×1600), 14-second seamless loops with posters, shown in the "عطرك… توقيعك" band on the
home page. Built from `cinematic-source/web.html` with `render_web.js`, supersampled: `DSF=1.5 node render_web.js out 2560 1440`
(and `1280 1600` for phones), then scaled down with Lanczos while encoding: H.264 `-crf 18`, VP9 `-crf 27/28`, no audio,
`+faststart`. The bottles are drawn from pre-filtered sizes in `b/mip/` (the ribbed Laverne bottles slightly softened at small
sizes) so fine ribs do not shimmer, and there is no grain.

# Nexus agency film (86 s, 4K)

A promo film for **Nexus Software Development Company** (nexuscodes.tech) that uses this website as the case study:
the brand identity, the build, and the details.

- `nexus-film-4k.mp4`: 3840×2160, 30 fps, H.264, calm piano score (−17 LUFS, −1.5 dBTP), for YouTube, LinkedIn, the website and
  presentations. Encoded at about 8.5 Mbit/s to stay under GitHub's 100 MB file limit; a higher-bitrate master can be re-encoded
  from the frames with the command below.
- `nexus-film-1080p.mp4`: 1920×1080, smaller file for WhatsApp, email and quick sharing
- `nexus-film-silent.mp4`: 1080p picture without sound, for a voice-over or a licensed track
- `nexus-film-cover.jpg`: 4K end card, for thumbnails and covers
- `nexus-film-vertical.mp4`: 1080×1920 (9:16) cut for Instagram Reels, TikTok, YouTube Shorts and WhatsApp Status, rendered at 1.5× and
  scaled down; titles stay clear of the top 220 px and bottom 380 px where the apps draw their buttons and captions
- `nexus-film-vertical-silent.mp4` and `nexus-film-vertical-cover.jpg`: the same without sound, and its cover
- `nexus-film-script-ar.md`: the Arabic scripts (a voice-over timed to the film, and a detailed walkthrough of the site's features);
  `nexus-film-voiceover-ar.txt` is the voice-over alone, as plain text for recording

**Arabic edition** (same timing, so one voice-over recording fits both): every on-screen title, label and caption in
Arabic, the Arabic side of the site in the browser, phone and detail cards, the chat right to left, and the bilingual scene
starting from Arabic. Its soundtrack is a separate calm score with no percussion (`nexus-source/music_calm.py`): oud, qanun and
ney over a soft drone in maqam Hijaz, at about −17 LUFS. The Arabic edition has no chapter labels and no "Even this film?"
lines (the services stay on screen until the end card), and nothing pulses with a beat.

- `nexus-film-ar-vo-linkedin.mp4` (1080×1350, 4:5) and `nexus-film-ar-linkedin-cover.jpg`: for the LinkedIn and Facebook feeds, cut
  from the vertical film with `ffmpeg -vf crop=1080:1350:0:210`
- `nexus-film-ar-vo-1080p.mp4`, `nexus-film-ar-vo-vertical.mp4`, `nexus-film-ar-vo-4k.mp4`: the Arabic edition with the voice-over
  (ElevenLabs, light Emirati dialect). `nexus-source/vo_mix.py` cuts the recording into phrases, places each on its moment in
  the film (the first three lines run 12% faster to fit the brand chapter) and lowers the music 9 dB under the voice.

- `nexus-film-ar-4k.mp4`, `nexus-film-ar-1080p.mp4`, `nexus-film-ar-silent.mp4`, `nexus-film-ar-cover.jpg`: landscape
- `nexus-film-ar-vertical.mp4`, `nexus-film-ar-vertical-silent.mp4`, `nexus-film-ar-vertical-cover.jpg`: vertical 9:16
- `nexus-film-voiceover-ar-ae.txt`: the voice-over in Emirati dialect

The English edition's soundtrack is a calm piano score with no percussion (`nexus-source/music_calm_en.py`: felt piano, soft
strings, a warm pad and a few glass notes, in D major). The first, beat-driven score is still in `nexus-source/music.py`.
Neither edition shows chapter labels or the "Even this film? Written in code." lines any more, and nothing pulses to a beat.

Story:

| Time | Chapter |
|---|---|
| 0–7 s | A typed hook, then the site's real code compiling |
| 7–13 | 01 The project: the Atr site revealed in a 3D browser |
| 13–27 | 02 Brand identity: the «عطر» mark drawn on its construction lines (outlines taken from the logo font with `glyphs.py`), the five named colours, the four typefaces, the lattice and arch, the WhatsApp profile images and app icon |
| 27–35 | 03 Design & build: the page exploded into its layers |
| 35–41 | 04 Bilingual: Arabic ⇄ English wipe |
| 41–51 | 05 Mobile first: browse, product, search, cart, checkout |
| 51–60 | 06 Automation: the WhatsApp order assistant and payment flow |
| 60–68 | 07 Every detail: eight close-ups (notes, free-delivery bar, search, filters, Arabic digits, welcome offer, legal pages, brand film) |
| 68–73 | 08 Delivered: launch numbers |
| 73–79 | The nine Nexus services, on screen until the end card |
| 79–86 | `</>` morphs into the Nexus logo; end card and call to action |

All screens are real captures of `public/`; the chat is a mock-up of the assistant's flow (the assistant and card payment are built
but switched off in `shop.js` at the time of filming).

## Rebuilding it

Source in `nexus-source/`. `scene.html` holds the nine original scenes (one `sN(t)` function each); `v2.js` adds the brand and detail
chapters and drives all text, cuts, flares and the logo morph from one paused **GSAP** timeline (SplitText, ScrambleText, DrawSVG,
MorphSVG) that `render.js` seeks frame by frame. `render.js` also blends 2–4 sub-frames on cuts and fast moves for real motion blur
(`MB=0` switches it off). `music.py` composes the score from the cue list the scene exports.

```sh
npm i gsap sharp @fontsource/poppins @fontsource/jetbrains-mono @fontsource/cairo   # in a work folder with the source files
mkdir fonts img && cp public/assets/fonts/*.woff2 fonts/                             # plus img/os01.jpg, the Atr icon and brand/whatsapp-profile/*.png
(cd public && python3 -m http.server 8090) &                                         # the site, for the capture scripts
node capture.js && node capture2.js && node capture3.js && node capture4.js && python3 crops.py   # writes cap/*.png
python3 glyphs.py                                                                    # writes atr-mark.json (goes into v2data.js as window.MARK)
python3 -m http.server 8092 &                                                        # the work folder, for the scene
node render.js frames 30                                                             # 2580 frames at 3840×2160 (DSF=1 for 1080p previews)
VW=1080 VH=1920 SCENE='scene.html#v' DSF=1.5 node render.js framesv 30               # the vertical cut (same timing, same score)
SCENE='scene.html#ar' node render.js frames_ar 30                                    # Arabic edition (strings and RTL styling in ar.js;
VW=1080 VH=1920 SCENE='scene.html#v-ar' DSF=1.5 node render.js framesv_ar 30         #   run capture4ar.js before crops.py)
python3 music_calm_en.py music_calm_en.wav                                           # the calm piano score (English edition)
python3 music_calm.py music_calm.wav                                                 # the calm Arabic score (used for the Arabic edition)
ffmpeg -framerate 30 -i frames/f%05d.jpg -i music.wav -c:v libx264 -preset slow -crf 19 -pix_fmt yuv420p \
  -c:a aac -b:a 256k -shortest -movflags +faststart nexus-film-4k-master.mp4         # about 128 MB
```
