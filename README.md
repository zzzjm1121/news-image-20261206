# The World in One Day — 6 December 2026

A newspaper front page summing up Sunday 6 December 2026's world news, built for the make.fun competition `news-image-20261206`.

## The image

Masthead: **THE WORLD — SUNDAY 6 DECEMBER 2026**.

Lead story — **Missile downed over Riyadh**: the Saudi-led coalition intercepts a Houthi missile bound for the capital as strikes on Yemen continue.

Six further stories:

1. **Five tankers ablaze in Hormuz** — explosions and fires aboard five oil tankers in the strait.
2. **Trump: execution was justice** — the President defends the Fort Hood firing squad.
3. **Lula has lesion removed** — Brazil's president undergoes surgery on a cancerous skin spot.
4. **Gaza floods swamp tents** — rising water raises disease fears for displaced families.
5. **FBI: AI is speeding hacks** — the Bureau warns hackers use AI to automate attacks on US targets.
6. **Japan plans $18.8bn family aid** — Tokyo weighs yearly household support.

Also: 19 die in India stampede · Kim returns to North Korea after China trip · US agent shoots man in Texas.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) writes the front page in `front-page.jpg` to `$MAKEFUN_OUTPUT_DIR/entry.png`, byte for byte, and verifies the copy (JPEG magic, 1 MiB cap, 1024×1024 cap). No network, no randomness: repeated runs produce identical output.
