# PadelVision

**Padel match analytics from a single phone video.** Film a match from behind the back glass and
get a match report: a condensed video without dead time, heatmaps and movement stats for each
court position, shots per point, and a highlights reel with the ball and the players tracked.

[![A point tracked automatically: players with pose skeletons, the ball and its trail, and a top-down mini-court](media/point90.gif)](#demo)

<sub>Nine seconds of the demo below, tracked automatically: the four players with their pose
skeletons, the ball and its trail, and a top-down mini-court in the corner.</sub>

> **Growing project.** PadelVision is in active development. The code is private until the first
> public version; this repository shows what it does today and how it is measured. See
> [Status and what's next](#status-and-whats-next).

## Demo

The longest point of a club match (40 s, 21 shots), from start to end, as it appears in the
match report's highlights reel. Everything drawn on the video comes from the video itself: where
each player stands, their pose, the ball, its trail and its bounces, and the mini-court.

[▶ Watch the full point](media/point90.mp4) (MP4, 41 s, no sound)

## The match report

One command turns the video into an HTML page per match. This is the report of a full amateur
match (80 minutes of video, 190 points), cropped to the stats and charts:

![Match report: key figures, how each pair positions itself, stats per court position and heatmaps](media/report.png)

<sub>Stats and heatmaps count only the time while the ball is in play. "Cerca" (near) is the half
closest to the camera; the dark area is the part of the court the camera can't see.</sub>

## Pipeline

```mermaid
flowchart LR
    V["Phone video<br/>4K, 60 fps"] --> C["Court calibration<br/>(homography)"]
    V --> P["Player detection<br/>(YOLO)"]
    V --> B["Ball detection<br/>(fine-tuned YOLO11s)"]
    V --> A["Audio"]
    C --> P2["Players in metres<br/>heatmaps, distance, zones"]
    P --> P2
    B --> T["Ball tracker"]
    T --> E["Hits and bounces"]
    A --> E
    P2 --> R["Match report<br/>HTML + videos"]
    E --> R
```

1. **Court.** A homography maps the image onto the court floor, with errors of 2 to 10 cm.
   Players are placed in metres and assigned to a position (near/far, left/right).
2. **Ball.** A COCO-pretrained YOLO11s detector didn't cut it for a small, fast, often blurred ball,
   so I labelled my own frames and fine-tuned it on 1280×1280 crops at full 4K resolution. At
   inference time the frame is processed in tiles.
3. **Tracking and events.** A tracker links detections into the ball in play. Hits and bounces
   come from the trajectory plus the sound of the hit, which tells real hits from noise.
4. **Report.** One command builds an HTML page per match with:
   - a summary video without dead time, with a toggle to the same video showing players, ball and a mini-court;
   - heatmaps and stats per court position and per pair;
   - shots per point;
   - a 1–2 min highlights reel with pose skeletons (YOLO26-pose).

## Results so far

Measured against hand-labelled frames. The second match (another club, another camera, other
players) is a held-out test set that is **never** used to tune anything.

| Component | Match 1 (validation) | Match 2 (unseen test) |
|---|---|---|
| Ball detector | precision 0.81 · recall 0.93 | precision 0.83 · recall 0.84 |
| Ball tracker: visible ball correctly located | 86 % | 79 % |
| Hits and bounces (F1, ±4 frames) | 0.57 | 0.59 |
| Shots per point: mean error | 1.3 (2.9 actual) | 1.0 (3.4 actual) |

- Fine-tuning cut false positives by **68 %** at the same recall, compared with the COCO model.
- Adding audio raised the share of detected hits that are real hits from 43 % to 62 %.
- Counting shots per point from the detector beats the naive estimate from point length on the
  test match (1.0 vs 2.1 shots of error), but not yet on match 1.

## Status and what's next

PadelVision is a growing project. It already goes from a phone video to a full match report on two
real matches, and the ball pieces are measured on a match they have never seen. The code stays private
until the first public version: a local app where you choose a video, review the points it
proposes and get the report back.

Next, in this order:

1. **Serves and score.** Who serves, from which side and when, then games and the score. That also
   gives where each point starts, so shots can be counted from the last serve.
2. **Points found automatically.** Telling play from no play already works (AUC 0.88 on both
   matches), but point boundaries come out seconds late. For now points are marked by hand; the
   automatic proposal finds 71 % of them on match 1 and 47 % on match 2, and can be reviewed in the
   browser.
3. **Speed.** Ball detection takes about 5.5 h for an 80-minute match on an M4 Pro.
4. **The local app**: choose the video, review the proposed points, get the report.

## How it's built

- **Python**, OpenCV, NumPy, SciPy, Matplotlib, ffmpeg.
- **Ultralytics YOLO**: YOLO11s fine-tuned for the ball and YOLO26-pose for skeletons, trained on Apple
  Silicon (MPS).
- Labelling and review tools written for the project: rallies, balls, hits/bounces and serves,
  frame by frame, plus a review page in the browser.
- 181 unit tests (`pytest`) and a decision log with 45 entries recording what was tried, the
  numbers and why each choice was made.

---

Built by [Miguel Sandar](https://github.com/miguelsandar). Questions or ideas? Open an issue.
