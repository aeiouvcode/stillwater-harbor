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
