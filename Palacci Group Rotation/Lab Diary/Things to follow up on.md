> [!caution] Disclaimer
> Claude (an AI assistant) prepared this list on 11 Dec 2026 by searching automatically through the lab diary, the files in `Rotations/Palacci/`, and Claude's notes from earlier work sessions. Nobody has checked it item by item: some items may already be done, and some may be missing. Tick off or delete as needed.

# Things to follow up on

## Calibration and data quality
- [ ] **Redo the camera calibration.** The camera moved between 5 and 7 Dec (+1.2% zoom). Geometry 3 reads up to 1.7% wrong at the edges. Save the result as a new geometry file, never overwrite the old ones. See [[Video List]].
- [ ] Check which geometry the 9 Nov weight-bias repeats (DSC_1805–1826) were tracked with. They may have used Geometry 1.
- [ ] Measure an ArUco square and bug 4's dot spacing with a ruler. The 3 cm markers measure ~28.3 mm through Geometry 3, so either the prints are small or all absolute speeds are ~6% low.
- [ ] Does the homography go wrong on thick paper stacks, now that the bug sits above the floor plane? ([[30.11-04.12]])
- [ ] Battery test graphs: the diary says they should be in cm/min, not cm/s. Check whether that was fixed. ([[09.11-13.11]])

## Paper layers
- [ ] B1 & B3: confirm that "A" is really the sheet that was on top. The analysis treats it as a placeholder.
- [ ] B5 & B6: check by eye where the stuck and collision cuts fall, then rerun if they're wrong.
- [ ] Uneven error bars: bugs either lock into one mode or wander. Decide between more runs, longer runs, or a minimum error, then fit the power law. ([[30.11-04.12]])
- [ ] Battery test 2 can't separate layer count from bug identity, so swap the bugs between stacks in a repeat.
- [ ] Don't read τ_p as a layer trend. If you need it, fit it per motion mode or per long segment, not per video.
- [ ] Finish the analysis left unfinished: the 18.11 lower-branch comparison, and the "B4_11 … **fill in**" line on 1.12.
- [ ] Ideas from the meetings: the average director from an elliptical fit, and copper and a few paper layers with a bug tunnel and exit direction ([[16.11-20.11]]). Also a battery test with a left-chiral bug ([[09.11-13.11]]).

## Three bugs in one video
- [ ] Test the tracking when bugs come close together, check the first videos for swapped identities, and measure the black and yellow dots on the bare floor.
- [ ] Give the new black-yellow bugs numbers.

## Chains
- [ ] Regenerate the chain strain plots and CSVs so they show the new `L<cm>_` names (repeats 1 and 3).
- [ ] `tracking_chain.py` still writes to the old `chain_tracking_output` location.
- [ ] Delete the superseded movement-test runs (`…_163508`, `…_170224`)?
- [ ] Measure the actual chain width; get chain dynamics for 1.8 mm and 0.6 mm chains ([[30.11-04.12]]).
- [ ] Repeat 1 vs 3 periods differ by up to 25% at some strains. Why?
- [ ] From the 11 Dec experiments ([[07.12-11.12]]):
  - same chain on paper with varying N
  - chains crossing the floor–paper edge
  - flat level surfaces with different N
  - cut the front-right legs to test the two-mode idea
  - why do chains keep their left curvature on paper?
- [ ] Ideas: LCE linkages, connectors of mixed stiffness, anti-aligned bugs ([[23.11-27.11]], [[30.11-04.12]]).

## Old objectives never ticked off
- [ ] From week overviews in [[02.11-06.11]] and [[09.11-13.11]]:
  - arena and discs
  - durotaxis
  - a followable surface
  - two-bug chains forced to be chiral
  - guiding a particle (prolate cycloid, [[16.11-20.11]])
  - rubber measurements
  - Raushan's papers

## Documentation
- [ ] A project README: which folder holds which experiment, which run is current, and the naming rules (B2/B4/B4_2, old names in `tracking_output`, the `L<cm>_` prefixes).
- [ ] A list of bugs: number ↔ tag colours ↔ leg colours ↔ chirality.
- [ ] [[Video List]]: fill in DSC_1709, DSC_1766 and DSC_1995, and check the rows marked "probably".
- [ ] Diary:
  - many End of Day Recaps are empty
  - the 16.11 week overview is empty
  - some sentences are unfinished (9.11, 17.11, 30.11)
  - add a note to the pre-7.12 weeks saying old "B4" = B4_2, "left" = B4, "right" = B2
- [ ] Meeting notes: `Meeting Notes/` only has weeks 1 and 3; the rest are in the diary or Google Slides.
- [ ] Tidy up:
  - `misc/ -d -p.)` (an image file that was unpacked by accident)
  - say what the `tracking_backup*.py` files are, or remove them
  - `conversation_history.txt` stops at 9 Nov

## People and admin
- [ ] Ask for feedback on the 9 Dec presentation.
- [ ] Ask Joo-Won Hong whether the asymmetric kirigami cuts worked (he said he'd try them).
- [ ] Handover before the holiday: a short report of the findings ([[07.12-11.12]]).
