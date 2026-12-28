# CARTup Tracker: launch film spec

**Goal.** A shopper sees that a "deal" can be the highest price ever recorded, and that the tracker says so.

**Idea.** The film is one conveyor belt. A parcel label collects 15 price stickers; its bar code turns out to be the price chart.

## Output

1920 × 1080, 30 fps, 20 s (600 frames), H.264 with AAC sound, no voiceover. Built as HTML with a paused GSAP timeline and rendered frame by frame with HyperFrames.

## Time

Music at 122 BPM: one beat is 0.492 s, or 14.8 frames. Cuts and landings are placed against that beat.

## Look

- Kraft `#c89b62`, label white `#fffdf7`, ink `#17130d`, tape teal `#0b7f76`, stamp red `#c22a1c`
- Barlow Condensed 800 for everything loud, Barlow 700 for dates
- Hero label is 1700 of 1920 px wide; price 330 px high

## Motion

- One camera, x only. 6 stops, `power3.inOut`, 0.5 to 1.0 s each. It never moves back
- Stickers land on half beats (0.246 s apart), scale 1.5 to 1.0 in 0.12 s, rotation within ±4.5°
- Stamps: scale 2.2 to 1.0 in 0.16 s, `power4.in`, label dips 12 px
- Bar code: 149 bars, one per day, grown over 1.6 s
- Titles stand still once they have landed; the end card holds

## Shots

| Time | Frames | What happens |
|---|---|---|
| 0 to 1 s | 0 to 29 | Label slides in with the router and its first price, ৳3,149 |
| 1 to 5 s | 30 to 149 | 14 more stickers slap on; the counter reaches 15; ৳4,090 turns red |
| 5 to 8 s | 150 to 239 | "The bar code is the price." Bars rise to each day's real price |
| 8 to 10.2 s | 240 to 305 | "Today is the most it has ever cost." Stamp: WAIT |
| 10.2 to 14.5 s | 306 to 434 | Lotion ৳350 to ৳173, headset ৳3,919 to ৳2,266, watch ৳2,450 to ৳1,679, each stamped Lowest |
| 14.5 to 17 s | 435 to 509 | The real dashboard as a label |
| 17 to 20 s | 510 to 599 | End card, held 2.3 s |

## Not allowed

No fades between scenes, no 3D boxes, no gradient. No dark void with a glow, no purple gradient, no invented numbers or reviews.

## Facts

- Every price, date and total comes from this repo's own recorded data. The dashboard on screen is the live page.
- A price counts as a low only if it has been at least 3% and ৳1 higher before.

## Sound

Music: Mixkit, free licence. Effects: Pixabay licence. The sounds sit on visible actions.
