>[!note] 
**SInce I have settings for most of the videos I was able to get Claude to just trawl through my folders and categorise most videos by what they were supposed to be of. This list is AI-generated and as of now not (fully) hand-verified by me**

All Nikon D850 videos in order (DSC numbers = recording order). Folders are relative to `Rotations/Palacci/`; `v&a/` = `videos_and_analysis/`. This is a local file storage but should be moved to the group folder eventually. Dates come from the camera's own timestamps. **IMPORTANT: These may be wrong because the camera desyncs.**

Numbers that are not listed are not in the project folder (deleted, or never copied off the card).

> [!info] Geometry files
> Geometry files contain the matrices for undistorting the camera and for mapping the camera image to the real world coordinates. They can be produced from 
> - **Geometry 1**: `calibration_files/camera_calibration.npz` + `camera_geometry.npz` (28 Oct)
> - **Geometry 3**: `calibration_files/camera_calibration_3.npz` + `camera_geometry_3.npz` (9 Nov), used for everything since. There is no geometry 2 file. A `camera_geometry_4` (30 Nov) was fitted by the AI to Aruco markers that had been bumped and were in the wrong places. It is not used and cna be ignored.

## Setup (before Geometry 1)

| DSC | Date | Folder | What | Diary |
| --- | --- | --- | --- | --- |
| 1600–1601 | (camera clock unset) | `Temporary Files/` | First Nikon test clips | [[19.10-23.10]] |
| 1603–1604 | 20 Oct | `Temporary Files/` | First Nikon test clips | [[19.10-23.10]] |
| 1626–1632 | 21 Oct | `Nikon_calibration/zoom_calibration/3840x2160/` | Zoom-level tests, 4K | [[19.10-23.10]] |
| 1633–1636 | 21 Oct | `Nikon_calibration/zoom_calibration/1920x1080/` | Zoom-level tests, 1080p | [[19.10-23.10]] |
| 1679–1708 | 22 Oct | `Nikon_calibration/checkerboard_calibration/` | Checkerboard calibration → Geometry 1 (1702–1708 also copied to `v&a/unsorted videos/`) | [[19.10-23.10]] |
| 1709 | 23 Oct | `v&a/unsorted videos/` (+ copy in `Temporary Files/`) | Short clip, **fill in** | [[19.10-23.10]] |

> [!warning] Geometry 1 from here: ArUco homography made 28 Oct (`camera_geometry.npz`)

## Geometry 1

| DSC | Date | Folder | What | Diary |
| --- | --- | --- | --- | --- |
| 1710–1711 | 28 Oct | `v&a/unsorted videos/` (+ copies in `Temporary Files/`) | Homography test frames | [[26.10-30.10]] |
| 1712–1718 | 29 Oct | `v&a/unsorted videos/` (1712, 1715, 1716 also in `Temporary Files/`); `Temporary Files/colour_calib.MP4` | First tracking tests: red/black, then green/purple dots | [[26.10-30.10]] |
| 1723–1724 | 30 Oct | `Temporary Files/` | Short stills, probably the new orange/magenta dot colours | [[26.10-30.10]] |
| 1725–1755, 1761 | 30 Oct – 4 Nov | `v&a/tracking_videos/` | First persistence-length tracks on the floor (4–75 s each). `Temporary Files/background_vid.MP4` (4 Nov) = background | [[26.10-30.10]], [[02.11-06.11]] |
| 1762–1765 | 4 Nov | `v&a/tracking_videos_2/` | Longer floor runs (1–4 min) | [[02.11-06.11]] |
| 1766 | 6 Nov | `v&a/unsorted videos/DSC_1766_1.MP4` | 3 min run, **fill in** | [[02.11-06.11]] |
| (renamed) | 6 Nov | `v&a/weighted_0.9g_left/`, `v&a/unweighted/` | Weight-bias test: 0.9 g left, unweighted | [[02.11-06.11]] |
| 1772 | 6 Nov | `v&a/weighted_0.9g_right/` | Weight-bias test: 0.9 g right | [[02.11-06.11]] |

> [!warning] Recalibration on 9 Nov → Geometry 3
> New checkerboard set + `Nikon_calibration/homography-3.MP4` + `Temporary Files/background_vid_3.MP4` → `camera_geometry_3.npz` and `background_3.png` (made 11:26, 9 Nov).
> ⚠ The 9 Nov weight repeats (1805–1826) don't record which geometry they were tracked with. The 10 Nov backup of `tracking.py` still points at `camera_geometry.npz`, so they **may have been tracked with Geometry 1**. Worth checking.

## Geometry 3

| DSC | Date | Folder | What | Diary |
| --- | --- | --- | --- | --- |
| 1775–1800 | 9 Nov | `Nikon_calibration/checkerboard_calibration_3/` | Checkerboard calibration → Geometry 3 | [[09.11-13.11]] |
| 1805–1810 | 9 Nov | `v&a/weighted_0.9g_right_2/` | Weight bias repeat: 0.9 g right | [[09.11-13.11]] |
| 1811–1819 | 9 Nov | `v&a/weighted_0.9g_left_2/` | Weight bias repeat: 0.9 g left | [[09.11-13.11]] |
| 1821–1826 | 9 Nov | `v&a/unweighted_2/` | Weight bias repeat: unweighted | [[09.11-13.11]] |
| 1835–1841 | 10 Nov | `v&a/battery_test/` | Battery test, bug 2, first ~30 min (~5 min files) | [[09.11-13.11]] |
| 1843–1857 | 11 Nov | `v&a/battery_test/` | Battery test, bug 2, rest of the battery (total 1:05:04) | [[09.11-13.11]] |
| 1858–1868 | 13 Nov | `v&a/paper_layers/1st/` | Paper layers **B2** (was "right chiral"). Copy of 1868 also loose in `v&a/` | [[09.11-13.11]] |
| 1870–1878 | 13–16 Nov | `v&a/paper_layers/left/` | Paper layers **B4** (was "left chiral") | [[09.11-13.11]], [[16.11-20.11]] |

> [!note] 30 Nov: ArUco markers 1 and 3 bumped (camera not moved)
> Floor-texture check: the camera itself moved only ~1–4 mm, so Geometry 3 stays. Markers get bumped often; that alone is not a reason to recalibrate. White balance and ISO fixed from here, so the marker colours changed.

| DSC | Date | Folder | What | Diary |
| --- | --- | --- | --- | --- |
| 1881–1885 | 30 Nov | `v&a/battery_replacement_test/` | Bug 4, fresh battery each video: swaps not reproducible | [[30.11-04.12]] |
| 1886–1902 | 30 Nov | `v&a/paper_layers/B4_n1_30_11/` | Paper layers **B4_2** (was "B4"), random layer order (1886 = 1 s false start; 1894/95 = one run) | [[30.11-04.12]] |
| (no number) | 1 Dec | `misc/2colourset.MP4` | Two-colour-set test clip | [[30.11-04.12]] |
| 1903–1921 | 1 Dec | not kept | Probably the first B1 & B3 attempt (staggered button presses, redone) | [[30.11-04.12]] |
| 1922–1940 | 1 Dec | `v&a/paper_layers/B1 and B3/` | Paper layers **B1 & B3** (1932, 1934 kept but not used; 1935 not on disk; battery issues) | [[30.11-04.12]] |
| 1942–1957 | 2 Dec | `v&a/paper_layers/B5,B6/` | Paper layers **B5 & B6** (1955, 1956 skipped, not on disk) | [[30.11-04.12]] |

> [!warning] 4–5 Dec: camera zoom drifted +0.40–0.45% vs 9 Nov
> Ruler check (`misc/fixed_chain_calibration_check_camera_geometry_3/findings.txt`): Geometry 3 reads lengths ~0.5–0.8% long. Angles and periods barely affected. Still using Geometry 3.

| DSC | Date | Folder | What | Diary |
| --- | --- | --- | --- | --- |
| (renamed) | 4 Dec | `misc/fixed_chain_calibration.MP4`, `misc/fixed_chain_movement_test.MP4` | Ruler calibration clip; first chain clamped at both ends (20 s) | [[30.11-04.12]] |
| 1960–1974 | 5 Dec | `v&a/chain_strain/` (`L<cm>_DSC_…`) | Chain strain repeat 1, 50.1 → 30 cm | [[30.11-04.12]] |
| 1975–1977 | 5 Dec | `v&a/chain_strain_2/` | Chain strain repeat 2. Lengths not recorded (from the pivots: ~42.6, ~50.3, ~40.2 cm) | [[30.11-04.12]] |
| 1978–1992 | 5 Dec | `v&a/chain_strain_3/` (`L<cm>_DSC_…`) | Chain strain repeat 3, new bug order. 1981 and 1985 deleted (taken in error); 1988 = duplicate 44 cm, skipped | [[30.11-04.12]] |

> [!warning] Between 5 and 7 Dec the camera moved: +1.21% zoom, (−17, −9) px shift vs 9 Nov
> Checkerboard check (DSC_2004–2008, `misc/temp_measure/checkerboard_check_camera_geometry_3/NOTES.txt`): with the drift undone, Geometry 3 reads +0.4% in the middle and up to 1.7% short at the left/right edges. Everything from 7 Dec onwards was tracked with Geometry 3 anyway. **Recalibration still to do.**

| DSC | Date | Folder | What | Diary |
| --- | --- | --- | --- | --- |
| (renamed) | 7 Dec | `misc/3 colours.MP4` | Three bugs in one video (bug 1, bug 6, new black-yellow tag), 7 s | [[07.12-11.12]] |
| 1995 | 7 Dec | `misc/` | 7 s clip, **fill in** | [[07.12-11.12]] |
| 1996–2001 | 7 Dec | `v&a/battery_test_2/` | Battery test 2: 9 bugs on 30 / 20 / 10 layer stacks, one continuous 30 min recording split into files | [[07.12-11.12]] |
| 2004–2008 | 7 Dec | `misc/temp_measure/` | Checkerboard at five spots on the floor: calibration check | [[07.12-11.12]] |
