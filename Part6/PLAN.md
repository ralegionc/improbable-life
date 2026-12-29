# Part 6 plan: which search would tell us the most?

**Status: fixed by the commit that adds this file, 28 December 2026. The comparison has not been run.** Only checks with known answers have been. Later changes go in a dated list at the bottom, with reasons.

## The question

Once we allow for false alarms, missed signals and shared origins, which search is expected to teach us the most about how often life starts? Does the winner depend on what we assumed before looking?

## What is already known

| Paper | What it did | What this adds |
|---|---|---|
| Chen & Kipping 2018 | Compared older fossils, failed lab attempts and exoplanet surveys, using clean data | Mars, false alarms, missed signals, and averages over all possible results |
| Balbi & Grimaldi 2020 | One detection changes a lot, none changes little | A comparison with Mars and lab work |
| Kipping 2026 | Surveys struggle when the false alarm rate is unknown | The same problem, placed beside the other searches |
| Salih 2025 | Ranked Solar System missions by expected information, with false alarms. Its starting guesses are about the share of places with detectable life | Exoplanet surveys and lab work on the same scale, the rate at which life starts, and a test of whether the ranking survives different starting guesses |
| Kite and others 2018 | Scored missions by reasoning, without calculating information. Argued that a very wide starting range makes huge surveys less valuable, and that making life in a lab would probably not help the search elsewhere | A numerical test of both arguments |

We found no paper that compares all three kinds of search this way. That came from a limited search, so it is not proof that none exists.

## What is measured

**Main score:** expected information about the rate at which life starts, in bits. It is the average amount we would learn over every result a search might give, including finding nothing. One bit is like one fair yes-or-no question answered.

**Second score:** expected information about one yes-or-no question: is there other life in the Milky Way? It is reported beside the main score, because a search could narrow the rate without settling this. If the two scores pick different winners, both are reported.

**Starting ranges:** Hopeful, Middling, Open and Very open, exactly as in Part 5, after including Earth's own history.

## The searches

"Main case" is the setting used for the predictions. The other settings show how far the answer moves. Values marked * are our choices, not measurements.

**1. Mars samples.** Possible results: no life, life that is clearly separate, life related to ours, or life of unclear origin.

| Setting | Main case | Also tried |
|---|---|---|
| Chance of finding life if it was there | 0.6 (Salih, samples returned to Earth) | 0.03 (Salih, today's missions), 0.3, 0.9 |
| Chance that Earth life was carried to Mars and survived* | 0.5 | 0, 0.1, 0.9 |
| Chance we can tell a separate origin from a shared one* | 0.5 | 0.1, 0.9, 1 |
| False alarm rate* | 0.01 | 0, 0.05 |
| Habitable time on Mars (billion years) | 0.5 (Part 5) | 0.1, 1 |

**2. Exoplanet survey.** The result is the number of planets that appear to have life.

| Setting | Main case | Also tried |
|---|---|---|
| Planets checked | 25 (size used by Kipping) | 10, 100, 1,000 |
| Share that really are habitable* | 0.1 | 1 in 4,000 (Part 1: about 3 million of 13 billion), 1 |
| Chance of missing life that is there* | 0.5 | 0, 0.2, 0.9 |
| False alarm rate* | unknown, anywhere from 0 to 0.5 | exactly 0, 0.01 or 0.1; unknown from 0 to 0.1; unknown from 0 to 1 |

**The habitable share is the most doubtful setting.** Part 1 gives about 1 in 4,000, with a 90% range from 1 in 200,000 to 1 in 230. The main case of 1 in 10 is far more generous. It assumes astronomers can pick out promising planets first, for example ones with signs of water. This favours the survey, so the result with Part 1's share is always shown beside the main case.

**3. Lab chemistry.** Nobody knows how much of our ignorance comes from steps a lab can measure. So we do not pick a value. We calculate the score for every share from 0 to 0.99 and report the **break-even share**: how much of the puzzle lab work must settle to match each other search. A lab result is modelled as a noisy reading of the logarithm of the rate, with squared correlation equal to that share.

## Details settled before running

- **Earth's history** is included as in Part 5, with the widely accepted fossils and the *Unknown* view of the two later steps. The *Not hard* view is run as a check on the main case.
- **Mars results.** If Mars had both its own life and life carried from Earth, the find counts as related to ours. This is deliberately harsh on Mars. A real find whose origin cannot be told, and any false alarm, both count as "unclear origin".
- **Survey planets** each get 2 to 10 billion habitable years, as in Part 5. A false alarm can happen on any planet that does not show real signs of life. An unknown false alarm rate is the same for the whole survey, and every value in its range is equally likely.
- **The map of settings** uses every combination in the two tables: 576 for Mars and 288 for the survey, with every pair compared. The setting that moves the ranking most is the one whose values change Mars's share of wins the most, averaged over the four ranges.
- **Prediction 1** needs a clear winner (by at least 10%) for Mars in at least one range and for the survey in at least one other.

## Predictions

These are guesses made before running anything. We had already seen Part 5's *what if* results, which hint that a clean Mars discovery would matter a lot, so prediction 3 is not fully blind.

1. **No overall winner.** Between Mars and the 25-planet survey (main cases), the winner is not the same in all four starting ranges.
2. **Unknown false alarms are costly.** With 100 planets, the main-case unknown false alarm rate leaves less than half the information of the same survey with no false alarms, in at least three of the four ranges.
3. **Mars beats the survey when life might be very rare.** In both the Open and Very open ranges, the main-case Mars search scores higher than the main-case 25-planet survey.
4. **Bigger surveys add little when life might be very rare.** In the Open range, going from 100 to 1,000 planets adds less than 25%, with a known false alarm rate of 0.01 and other settings at the main case. This tests Kite's argument.
5. **Lab work does not need to solve everything.** In the Open range, the break-even share against the better of Mars and the survey is below one half.

Each prediction is reported as held or failed, whichever way it goes. A gap smaller than 10% counts as a tie, and a tie counts as a failure for predictions 1 and 3.

## Checks that can stop the study

- **S1. Published results.** (The two Kipping figures were already reproduced while drafting, using his formulas. That did not touch the comparison.) The code must reproduce two results from Kipping 2026: with even starting odds and no false alarms, finding nothing gives 10 to 1 evidence at 9 planets; with an unknown false alarm rate, every planet must look alive and 12,366 are needed. It must also reproduce Balbi & Grimaldi's result that one detection gives over 95% odds of more than 100,000 inhabited planets, using their settings. If any fails and the cause is not found, stop.
- **S2. Known answers.** One perfect look, a useless detector, a perfect yes-or-no test and the lab formula must match their exact answers within 0.1%.
- **S3. Accuracy.** Doubling the number of grid points must change every main-case score by less than 2%.
- **S4. Nothing to learn.** If every search scores below 0.01 bits in a starting range, that range is reported as "cannot be ranked".

## What will be reported

1. A table of scores for each search in each starting range, on both measures.
2. The share of all tried settings in which Mars beats the survey, for each range. This is a map of what matters. It is not a probability, because the settings are not equally likely.
3. Which single setting moves the ranking most.
4. The break-even share for lab work.

## Limits known in advance

- Cost, time and engineering risk are left out. This compares what searches could teach, not which to fund.
- Every habitable planet is given the same rate of life starting. Kipping's proposed fix, comparing two groups of planets, is not tested.
- Life carried from Mars to Earth would change how we read Earth's own history. The main case ignores this.
- Moons such as Europa and Enceladus are left out. Salih ranks Enceladus above Mars.
- The settings marked * are judgement calls. An expert's view on them would improve the study more than extra computing would.

## Sources

Balbi & Grimaldi 2020, arXiv:2008.07586. Chen & Kipping 2018, arXiv:1806.08033. Kipping 2026, arXiv:2605.02969. Kite, Gaidos & Onstott 2018, arXiv:1802.09006. Salih 2025, doi:10.1063/5.0304836.

## Changes after the plan was fixed

None yet.
