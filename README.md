# iPhone traces for #211525 (older history keeps your place)

These files are the device evidence for openclaw/openclaw#211525.

They come from a test build on one physical iPhone. The build wrote a scroll trace while an older page of messages loaded. The trace code is not part of the PR.

## What was removed

- No message text, no names, no session keys and no IDs.
- Each load has a label like `S1-L03`. Each row has a label like `R02`. Labels are only unique inside one load.
- Times are in milliseconds from the start of each load. There are no clock times or dates.
- Build numbers are replaced by fix stages.
- Only these kinds of values are kept: event names, times, scroll offsets, heights, screen positions, frame numbers, true/false flags, and a few fixed words (`cell.row`, `answer`, `key`, `formerKey`, `none`, and the name of who moved the scroll).

## Fix stages

Each stage is one or more phone builds. The issue numbers are the ones in the PR body.

| Stage | What the build had |
|---|---|
| S1 | A first row anchor that made one correction only. Missing fixes 1-5. |
| S2 | Kept correcting for 1.5 s, but scrolled to the row by an id inside it, which does nothing (issue 1). Missing fixes 1-5. |
| S3 | Fix 1. Missing fixes 2-5. |
| S4 | Fixes 1-2. Missing fixes 3-5. |
| S5 | Fixes 1-4. Missing fix 5. Two builds with the same logic. |
| FINAL | All fixes 1-6 (the same logic as the PR, see below). |

**FINAL and the PR head.** FINAL ran the landing logic that became this PR. After that, review added these changes to the PR, and they were not on the phone:
- a tie between two rows now picks no row;
- each merged row keeps its own old key;
- row matching re-runs when a `List` identity changes;
- no scroll-to-row while a finger is down;
- the wait before the page goes in uses only UIKit scroll state;
- the landing clock stops when the chat leaves the screen;
- a load with no recorded rows still gets the height estimate;
- the wait loop checks for duplicates only when the scroll stops.

Unit tests and the simulator replay cover these changes. These phone traces do not.

The crashing build (issue 6) recorded no loads.

The trace has no stage for plain `main`. The first traced build (S1) already held a row. The PR body explains what `main` does instead.

## Files

- `stages.csv`: one line per stage, with the count of each result.
- `landings.csv`: one line per load.
- `frames.csv`: one line per display frame after the insert, for each load.
- `events.jsonl`: every kept trace event, one JSON object per line.
- `plots/<load>.svg`: the reading row's screen position over time for each load.

## How a load is measured

1. Just before the insert, the trace records the "reading row": the row at the top of the screen. Its screen y is `capturedY`.
2. On each display frame after the insert, the trace records the reading row's screen y again.
3. `deviation` is that y minus `capturedY`. Zero means the row is exactly where it was.
4. Measurement stops when the reader touches the screen. After that, any movement is the reader's own scroll.

If the reading row is not laid out under its recorded identity, its y is `unmounted`. In S1 and S2 that means the row is off screen. From S3 on, the row might also have been renamed by the older page. Only the FINAL trace follows a renamed row, so earlier stages cannot measure those loads.

**One-sample spikes.** In some loads, one sample reads far off and the next sample is back at zero. These are counted in `singleFrameSpikes` and are not counted as a held error.
- In the FINAL stage, every spike is the first sample after the insert. That sample is taken before the app's first layout pass for that load, and the fix runs in that layout pass. The user saw no jump in these loads.
- The same first-sample spike appears in S2, S3, S4 and S5.
- Two earlier spikes are later: S4-L04 (217 pt) and S5-L12 (84 pt) are at the second frame. They may have shown for one frame.

## Columns

`landings.csv`:

| Column | Meaning |
|---|---|
| `landing` | Opaque load label. |
| `stage` | Fix stage. |
| `class` | Result. See below. |
| `published` | True if the older page went in. |
| `atTop` | True if the reader was at the top of the chat. Older-page loads always are. False means a different kind of load, such as opening a chat. |
| `end` | How the trace window ended: `settled`, `windowEndedDuringMotion` (still moving after the window), `restorationCancelledByReader` (the reader touched), `restorationTimeout`, or `requestEndedWithoutPublication`. |
| `capturedY` | Reading row's screen y before the insert, in points. |
| `heightBefore` | Content height before the insert, in points. |
| `growth` | Largest content height after the insert minus `heightBefore`. |
| `shownFrames` | Display frames measured (from the insert until a touch or the end of the window). |
| `unmountedShownFrames` | Of those, frames where the reading row was not laid out. |
| `worstShownDeviation` | Largest deviation in any one sample, in points. |
| `worstHeldDeviation` | Largest deviation that lasted at least two samples in a row, in points. |
| `singleFrameSpikes` | Samples over 8 points whose neighbours are both within 8 points. |
| `lastShownDeviation` | Deviation at the last measured frame, in points. |
| `lastShownUnmounted` | True if the reading row was not laid out at the last measured frame. |
| `readerTouchMs` | When the reader first touched, in ms after the insert. Empty if no touch. |
| `writes` | Scroll offset writes made by the fix. |
| `estimatedWrites` | Of those, writes from the height estimate. |
| `renames` | Rows that the older page renamed. |

`class` values:

| Value | Meaning |
|---|---|
| `heldWithin8` | The reading row stayed within 8 points of where it was. |
| `movedOver8` | The reading row moved more than 8 points and stayed there. |
| `rowNotMeasured` | The reading row was not laid out under its recorded identity at the end. |
| `readerTouchedFirst` | The reader touched before the first frame. |
| `notAtTop` | Not an older-page load. |
| `noPublish` | The older page did not go in. |

`frames.csv`: `tMs` is ms after the insert. `readingRowY` is the reading row's screen y. `readingRowYSource` is `anchorY` (from the display frame), `layoutPass.primaryTopY` (FINAL only: from the last layout pass after the last write, used when the display frame could not find the row), or `unmounted`.

`events.jsonl`: the raw kept events. `tMs` is ms from the start of the load. Field names are the trace's own names.

## Results

From `stages.csv`. "Loads" counts older-page loads at the top of the chat.

| Stage | Loads | Held within 8 pt | Moved over 8 pt | Not measured | Touched first |
|---|---:|---:|---:|---:|---:|
| S1 | 8 | 1 | 4 (28, 212, 438, 758 pt) | 3 | 0 |
| S2 | 5 | 2 | 0 | 3 | 0 |
| S3 | 9 | 6 | 0 | 3 | 0 |
| S4 | 11 | 7 | 0 | 3 | 1 |
| S5 | 16 | 9 | 0 | 7 | 0 |
| FINAL | 14 | 13 (worst 6 pt) | 0 | 1 | 0 |

FINAL also has 2 loads that were not older-page loads and 1 request that ended without a page.

The 1 FINAL load that was not measured was held by a nearby recorded row, and the reader touched at 1.2 s. In S2, the 3 loads not measured are the ones where scroll-to-row did nothing (issue 1) and the trace window timed out with the row off screen.

FINAL-L01 is the one load where rows already on screen merged into one cell. The reading row's top line ended 4 points from where it was. See "Known limit" in the PR body.

Good plots to start with:
- Before: `plots/S1-L06.svg` (758 pt off and stays), `plots/S1-L01.svg` (438 pt off), `plots/S1-L02.svg` (row lost).
- After: `plots/FINAL-L01.svg` (merged rows), `plots/FINAL-L04.svg` (15,308 pt of growth), `plots/FINAL-L06.svg` (height estimate, row found later).
