# AB LIVE · Sync Test — sync.ablive.tech

A single-page set of broadcast test signals in the AB LIVE style. No build step and no server code: it's just `index.html`.

## Signals
- **Colour bars:** SMPTE RP 219 (HD), SMPTE ECR 1-1978 (SD + PLUGE), EBU 100/0/75/0, 100% bars, 75% bars, split field, PLUGE
- **Sync:** Flash + Beep, Frame Offset (read the A/V offset in frames), Sweep Clock, Latency Clock (timecode, ms clock, frame dots, scan bar)
- **Test:** 11-step greyscale, luma ramp, crosshatch with safe areas, zone plate
- **Solid:** black, white, 50% grey, R/G/B/C/M/Y, and a custom colour picker

## Audio
Sync beep, 1 kHz line-up tone, EBU R49 stereo ident, GLITS, left/right check and pink noise, at −12, −18, −20 or −24 dBFS. The flashes and beeps line up to the wall clock, so every screen showing the page flashes at the same moment. The audio offset slider (or the `[` and `]` keys) moves the audio by 1 ms, or by one frame per key press.

## Links
Every setting is saved in the URL, for example:
`https://sync.ablive.tech/#p=sync-sweep&fps=50&it=STUDIO%20A`

Add `&clean=1` (or use **Copy browser-source link**) to hide every control for vMix, OBS or CasparCG. Browser sources normally allow audio to play by itself. If yours doesn't, audio starts on the first click.

## Deploy (GitHub Pages + GoDaddy)
1. Create a public repo, for example `TheTex141/AB-Live-Sync`, and upload `index.html` and `CNAME`.
2. In the repo, go to **Settings → Pages → Deploy from a branch** and choose `main` / `root`.
3. In GoDaddy DNS for **ablive.tech**, add a **CNAME** record: Name `sync` → Value `thetex141.github.io`.
4. Back in **Settings → Pages**, check that the custom domain shows `sync.ablive.tech`, then tick **Enforce HTTPS** once the certificate is issued (this can take up to about an hour).
