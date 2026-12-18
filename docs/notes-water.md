# Water and foam: what was measured

Deterministic frames only. The page exposes `window.__stillwater.det(t, steps)` behind
`?test=1`, which zeroes the heightfield, runs a fixed number of simulation steps at a
pinned `t`, renders once and detaches the animation loop. Repeat captures are identical
(max channel difference 0), so a single frame is a legitimate sample.

Repeat metric: 128 px windows over the water band, stride 48, requiring a local maximum
in the horizontal autocorrelation at lag >= 16 px with prominence >= 0.20 and peak
>= 0.30, reported as the fraction of windows that show a repeat. Controls: a 36 px tile
under a strong spatial envelope scores 0.47 at 4 luminance levels and 1.00 at 8, a smooth
correlated field scores 0.00, and pure noise scores 0.00.

| what | before | after |
| --- | --- | --- |
| caustic repeat, 1440, t8 | 0.40 of windows | 0.00 |
| caustic lag vs depth correlation | +0.40 to +0.55 (world-space texture) | too few repeating windows to test |
| foam repeat, 1440, t8 | 3/16 foam windows (0.19) | 0/28 (0.00) |
| lit foam area, share of band above 80 | 6.07% | 11.09% |

The foam change is two changes, and only the first was the defect. Breaking the sin*sin
checkerboard removed the pattern; it also nearly doubled the lit area, from 6.07% to
11.09%. That second part is deliberate: the checkerboard's opaque cells understated how
much churn is behind a moving hull, and the softer, wider spray reads as foam where the
tiles read as a surface. It is recorded here as a choice rather than an accident of the
pattern fix.

A warp-plus-mask version that kept the sin*sin structure was built and measured. It
matched the area (10.39% lit, 0/26 foam windows repeating) and was still rejected: with
the grid broken by a mask, the remaining contours read as marbled swirls with visible
interiors, closer to oil on water than to spray. Foam has no interior structure. The idea
is retired with its numbers rather than retried at a gentler warp.

## Two things this record exists to stop

A frozen frame from `det()` is a valid sample for a repeat statistic and NOT a sample of
the look. 600 steps from a zeroed field at a single `t` is a state no player ever sees: on
a frozen frame the foam reads as a white cut-out pasted under the hull, where live frames
show a V of broken trailing foam. Judge the look on live frames; judge the pattern on
frozen ones. The warp-plus-mask foam variant was rejected on a live frame, which is the
right instrument for that question.

The frame budget on this rig is about 88 ms, so no motion sample shorter than that can be
supported here. Measured 60 rAF samples at 390x844 on the software rasteriser: mean
87.9 ms, median 83.3, p95 100.1, max 100.1, 11.4 fps. That is SwiftShader, a floor rather
than a phone number, and it has to be printed beside any motion sample taken on this
machine instead of being presented as the page's speed.

## The pause contract, and the two flags behind it

`paused` and `userPaused` are separate on purpose. Coupling them silently invalidates every
frame-counted number in this record.

| flag | owned by | freezes the clock | stops the wave simulation |
| --- | --- | --- | --- |
| `userPaused` | the Pause water button only | yes | yes |
| `paused` | `freeze()` / `release()` only | yes | no |

- `freeze(v)` pins `t` so the camera and the boat hold still while the field keeps
  evolving. This is the state the frame-counted tap test measures in, so the field must
  move while the camera does not.
- `det(t, steps)` zeroes `h0/h1/h2/ag`, runs a fixed number of simulation steps at `t`,
  renders once and detaches the animation loop. It is the deterministic single frame used
  for repeat statistics, and it is not a sample of the look.
- The Pause water button sets both flags, because a pause that leaves the sea moving is a
  control that lies: the label flips, the glyph changes and the clock stops, and the water
  carries on at about six tenths of its running rate. That was a real defect, found by
  driving the button.

Proof, 412x915, two frames 2 s apart, mean absolute difference and share of pixels moving
more than 12 levels:

| arm | mean abs | pixels > 12 levels |
| --- | --- | --- |
| running | 16.35 | 38.05% |
| 10 s after the pause click | 0.00 | 0.00% |
| after resuming | 7.85 | 15.58% |
| `freeze(8)` with `?test=1` (camera held, field live) | 20.07 | 35.51% |

The running arm is the control: without it, a zero in the paused arm would not show that
the test can see motion at all.

## Pause: the scene carries the state (2026-12-18)

The critic measured that a still frame could not tell this page's paused scene from its moving one:
water region x20-370 y520-700, paused texture energy 5.35 sat inside the live distribution (calm live
frames 3.72 and 4.30) and its sd was higher, because the pause froze the surface mid-chop without
changing what the surface looked like. The pill was carrying the whole state.

So the paused state now has its own register, and none of it touches the composition:

- surface normals flatten toward vertical (fl = 1 - pauseAmt*0.93), so the water goes glassy rather
  than merely stopping; the relief also settles (pos.y *= 1 - pauseAmt*0.55)
- the foam attribute goes to zero instead of freezing mid-shape
- the reflection band loses its broken edges (mix(columns*shards, 1, uPause*0.92)) and dims by 30%
- pauseAmt eases in at 0.12 per frame (~0.4 s), so it reads as a change of register, not a cut

Measured, deterministic, pose-matched. ?test=1 gained pause(v), step(n) and field() so the paused and
live frames are rendered from the same t and the same heightfield. Region x20-370 y520-700, texture
energy = mean |luminance gradient| per 2 px step:

| t | live | paused | base tree paused (control) |
| --- | --- | --- | --- |
| 4 | 6.08 | 1.12 | 6.08 (identical frame) |
| 6 | 5.75 | 1.05 | 5.75 (identical frame) |
| 8 | 4.93 | 1.10 | 4.93 (identical frame) |
| 10 | 4.50 | 1.14 | 4.50 (identical frame) |

The control is the same instrument on the previous tree: paused and live frames there are the same
pixels (0 changed in the region at every t), which is what makes the drop on this tree a property of the
fix rather than of the moment. The acceptance test was written as "paused under 2.5 while live calm
frames sit at or above 3.7"; this tree reads 1.05-1.14 against 4.50-6.08.

## Ripple: each tap carries its own shape (2026-12-18)

The front read as a radially symmetric ring - a drop in a still tank. A tap now draws its own disturbance:
a local current direction from a slow spatial field (currentAngle), an elliptical metric rotated to it,
amplitude and phase modulated by the same value-noise family the foam uses, a crest behind the splash and
a shoulder ahead, plus a per-tap low-frequency speed field (speedMod) that makes the front travel at
slightly different speeds across the water it crosses. Ring energy is held at 0.87-0.96 of the previous
build's over three taps (2265 / 2722 / 2528 against 2617), so the disturbance is re-shaped rather than
made louder.

Measured. Three taps at the same cell from an identical starting state, 22 sim steps each, with a
no-tap control at the same age subtracted so the boat's own wake is not in the difference. The previous
tree produces three byte-identical fields (mean radius difference 0.00 cells); this tree produces three
different ones (1.22, 1.77, 2.22 cells). What is NOT yet shown is that the leading front has stopped
being a ring: the radial symmetry of the crest did not move on this instrument, so that question is open
and is the critic's to judge from frames.

## Orbit: the camera aimed five units behind its subject (2026-12-18)

`camera.lookAt(bx, 2.0, bz-5.0)` orbits the boat's position on a 34-unit radius while aiming five units
behind it, so the boat is off-centre by construction and swings across the frame as yaw turns. Measured by
projecting `boat.position` through the camera at seven points of a full turn (412x915, drags of 260 px =
1.56 rad), the boat's projected centre travelled x = 24 .. 377 in a 412-wide frame - clipped at both
extremes, since the hull renders about 300 px wide.

The first instrument for this was a colour detector looking for red hull pixels, and it reported "no hull
at all" on a frame that plainly had a centred boat in it: the hull is dark enough at some yaw angles to
fall under the detector's threshold. That was an instrument failure reported as a finding, and it is
recorded here because the projection measure replaces it and cannot make that mistake.

With the aim at `bz-.6` - a small lead so the bow keeps a little room - the projected centre travels
x = 185 .. 227, which is a 42 px swing instead of 353 px, and the hull stays inside the frame across a
full turn. No clamp was added: the geometry now keeps the subject in shot.

## Framing and tap stacking (2026-12-18)

Three items from the design and critic review, all measured on this tree.

**The dead lower third.** With the aim fixed, the boat sat at 40-64 per cent of the frame height and a
quarter to a third of the frame below the hull was flat empty water that the old aim had filled with its
own wake. The aim's y is now 3.15 instead of 2.0, which drops the boat lower in frame and takes the empty
band with it.

**The widow.** The pill wrapped with "IT" alone on its second line at 412. The word is gone:
"drag to orbit · tap the water to ripple". Measured with getClientRects, the pill is now one line at 412
and at 1440 (single rect, 361 px wide) instead of two.

**Tap stacking.** Three taps used to take the field peak from the boat's own 3.1 to 7.8 in my sampling
and 15 on the critic's, because each tap's crest is still there when the next one lands. A tap now spends
only the headroom between the field's current peak and twice the boat's own level
(`k = clamp((2*wakeRef - fieldPeak)/3.7, 0.12, 1)`), applied to the splash and to both lobes. wakeRef
tracks the field peak whenever no tap swell is live, so it is the boat's level rather than a constant.

Measured, peak |h| over the field:

| | boat only | tap 1 | tap 2 | tap 3 | settled after 3 |
| --- | --- | --- | --- | --- | --- |
| before | 3.10 | 6.84 | 7.02 | 3.86 | 7.79 |
| after, taps 1.4 s apart | 3.16 | 4.90 | 5.38 | 5.13 | 4.90 |
| after, taps 0.3 s apart | 2.90 | 6.82 | 6.40 | 3.61 | 2.62 |

The ceiling is twice the boat's level (about 5.8-6.3 by these numbers). The spaced taps stay under it;
the first rapid tap reaches 6.82, marginally over, and the sampling here is coarse - headless renders at
about 5 fps, so a tap lands between frames and the peak is read a frame late. The critic's instrument
should decide whether that is inside the line; if it is not, the divisor 3.7 is the knob.

## A tap while paused resumes (2026-12-18)

A tap while paused was silent: the pause register flattens normals to 7 per cent and takes foam to zero, so
a ripple created while paused cannot be seen - and the pill says "PAUSED - TAP TO RESUME", so the player
taps the water and gets neither the resume the copy promised nor the ripple the previous tag promised.

The rule is now one rule: while paused, a tap anywhere on the canvas resumes; while playing, a tap ripples.
The pause button stays as the visible affordance but is no longer the only hit target. Both paths go
through one `setPaused(v)`, so the button, the tap, the pill text, the aria-label and the body class cannot
drift apart.

Verified with real CDP input at 412x915 DPR 2, no ?test=1: pause by clicking the button (pill reads
PAUSED - TAP TO RESUME, body.paused true), tap the water at (206,700) -> body.paused false and the pill
back to the live copy, then tap again while playing -> still playing, so the ripple path is untouched.
Zero console exceptions.

### The paused tap resumes and keeps its swell

The critic measured that a paused tap is not invisible but muted: the field moves 10.87 (more than the 8.4 a
live field moves) and 6.1 per cent of pixels change, widening and brightening the amber band around the
hull - the page computes the tap in full and then renders it at 45 per cent height, no foam, 7 per cent
normals. So a paused tap already answered with a real swell while the pill promised resume, which is worse
than silence.

The fix is one behaviour, not two: the tap resumes AND the swell it just deposited stays in the field.
`setPaused(false)` runs, then the same raycast and the same disturb run as a live tap. A fix that resumed
and swallowed the deposit would have deleted the only visible response a paused tap had.

Verified at 412x915 DPR 2 with real CDP input: paused (body.paused true, pill PAUSED - TAP TO RESUME),
tap the water -> body.paused false, pill back to the live copy, and the field moved 1.179 at the tap
moment, so the deposit is carried rather than discarded.
