# Improbable Life

How unlikely is life, and are we alone? Six notebooks look at the planet, the chemistry and the constants of physics, put them together, ask how often life might actually start, and work out which search would teach us the most.

**The short answer:** places where life could exist look common, but life itself could still be extraordinarily rare. The middle estimate is about 3 million planets with habitable conditions in the Milky Way, and anywhere from 50,000 to 80 million is plausible. Nobody knows how often life starts on one.

So the chance that we are alone depends mostly on what you assume:

| If life starting is assumed to be... | No other life in our galaxy | No other minds in our galaxy |
|---|---|---|
| reasonably easy | under 1% | 25 to 63% |
| possibly astronomically rare | 2 to 50% | 43 to 84% |

These are ranges over choices nobody can settle yet, such as which planets count and whether the universe had to produce someone. They are not hard limits: allowing life to be rarer still pushes the 50% to 69%. "Under 1%" is close to being built into the assumption.

The last column assumes complex cells and intelligence might also be rare. If they are not, it falls to between 0% and 51%. It is the shakiest figure here: we had to choose how rare those steps could be, and other choices move one of its entries (59%) to anywhere from 1% to 84%.

Finding just one separate origin of life, for example on Mars, would settle most of the first question. That is a long shot, though: Part 6 puts the chance of clearly finding one in Mars samples at about 2 to 10%, depending on the starting assumption and on several settings we chose.

![Chance that we are alone under different assumptions](Part5/output/p5_fig1_alone.png)

## Planet results

| Definition | Per star | In the Milky Way (90% range) | Alone in the universe if the unknown steps are rarer than |
|---|---|---|---|
| Temperate rocky world | 10^-1.2 | about 13 billion (3 to 50 billion) | 1 in 10^21 |
| Habitable conditions | 10^-4.9 | about 3 million (50,000 to 80 million) | 1 in 10^18 |
| Earth twin | 10^-8.4 | about 800 (10 to 40,000) | 1 in 10^14 |

A *temperate rocky world* rests on measured rates, stretched to the smallest stars, which hold most of these planets. *Habitable conditions* adds a stable tilt, water, air, a magnetic field and so on. An *Earth twin* also needs a large moon, a cold Jupiter and an Earth-like day.

## How it works

### Part 1: the right planet

It starts with a simple method: pick a range for each of 21 properties, and see what share falls in a life-friendly window. That gives about 1 in 10^11.

Then it **tests that method on planets astronomers have already counted**. It does poorly. Only 4 of 9 known planet groups come out within a factor of 3. It predicts 8 times too many hot Jupiters, and too few of all the others, including 29 times too few rocky planets in the habitable zone.

![Predicted against measured planet counts](Part%201/output/fig5_method_test.png)

So the notebook redoes the estimate. It uses measured planet statistics where they exist, links properties that share a cause (such as a large moon and a stable tilt), and gives every remaining guess the error found in the test. Linking makes Earth twins about 36 times more common, though part of that comes from two links we assumed. Most of the remaining uncertainty, 75 to 81%, comes from seven properties nobody has measured on another rocky planet.

### Part 2: the right chemistry

This compares how rare a working molecule is with how many attempts early Earth could make. Random chemistry finds a working RNA of some kind in 45% of 100,000 scenarios. The deciding factor is how strongly the ingredients were concentrated in places like drying pools, which nobody knows: success runs from 20% to 69%. A rough model of self-sustaining chemical networks works in 53%, depending on how many steps a network needs.

The main example is QT45, a real 45-base RNA reported in 2026 that can copy RNA, slowly and in separate steps. One such molecule is not life. Making the building blocks and getting from one molecule to a cell are the unknown steps above.

### Part 3: the right universe

Constants trade off against each other, so this notebook changes them all at once using published rules. It then tries several assumptions about which values were possible.

| Cosmological constant | Chance a random universe allows life (90% range) |
|---|---|
| Left out | 10^-5.3 to 10^-3.9 |
| Every power of ten equally likely | 10^-6.3 to 10^-4.7 |
| Every value equally likely, up to 10^60 times ours | 10^-58 to 10^-53 |
| Every value equally likely, up to 10^122 times ours | 10^-120 to 10^-115 |

The last two rows differ only because of the assumed upper limit.

### Part 4: putting it together

Planet odds are per star, while the constants apply once to a whole universe. Part 4 keeps those apart. An earlier version multiplied them into a single 1 in 10^135, which was misleading.

### Part 5: are we alone?

This models three steps, each happening at an unknown rate: life starts, complex cells appear, and intelligence appears. It begins with four published starting ranges and narrows them using Earth's timeline, allowing for the fact that we could only be here if all three steps finished in time.

As a check, it recalculates eight figures from three published papers, and seven come out the same. The eighth (12% in the paper, 9% here) is shown in the notebook and not explained. The three-step model itself was checked separately by simulation.

Life starting early on Earth turns out to be fairly weak evidence. Depending on the starting range, it raises the chance that life is common from 23% to 34%, or from 51% to 72%. Disputed older traces of life would push those to 52% and 87%.

### Part 6: where should we look?

This compares three searches by how much each would teach us, on average, about how often life starts: samples from Mars, a survey of distant planets, and lab chemistry. The [plan and five predictions](Part6/PLAN.md) were committed before the comparison was run. Three held and two failed.

![Which search teaches the most](Part6/output/p6_fig1_searches.png)

**Trusting the signal matters more than choosing the target.** If lifeless planets give false alarms at an unknown rate of up to 50%, Mars beats a 25-planet survey under all four starting ranges. If that rate is known to be 1%, the survey wins under all four. That second comparison was added after seeing the first results.

Lab work would match Mars by settling about 3 to 13% of the puzzle, but nobody knows whether real experiments could do that.

### What the review changed

Three AI reviewers that had not seen how it was built checked Parts 1 to 5, and the main findings were recalculated before fixing them. The biggest corrections: RNA success fell from 80% to 45% and metabolism from 100% to 53%, and an exaggerated result for the cosmological constant was withdrawn. Part 6 came later and has not been through that review. No human expert has reviewed this project.

## Limits

- **Part 5's answers depend mostly on its starting assumptions**, including lower limits that are partly our own choice. It treats every suitable planet alike and models only three steps.
- **Part 6 rests on settings we chose**, and other choices can change the winner. Mars wins in 41 to 50% of all the combinations tried. Cost and mission risk are left out.
- **The ranges cover known uncertainty only.** They cannot cover mistakes in the model.
- **The method test covers planet sizes and orbits.** The same error is assumed for things like volcanism, which cannot be checked.
- **Habitable-zone planet counts are partly extrapolated** beyond what the Kepler telescope detected well.
- **Gaia star data is not used directly.** Star metallicity comes from an older nearby survey, with room for newer values. It barely affects the result.
- **Many Part 2 inputs are assumptions:** the two RNA rate constants, how strongly ingredients were concentrated, and all the metabolism inputs. The two RNA ligase fractions come from university news reports about the papers.
- **Red-dwarf planet counts disagree** by about 5 times between two studies. The estimate spans both.
- **Part 3 uses order-of-magnitude rules**, mostly from one review (Adams 2019), and considers only life made of atoms around stars.
- **We could only ever observe a place that works**, so our existence says little about how common such places are.

## Running it

You need Python 3 with Jupyter, NumPy (2.0 or later), pandas, Matplotlib and SciPy:

```
pip install notebook "numpy>=2" pandas matplotlib scipy
```

Run the notebooks in order, because later ones read results saved by earlier ones:

1. `Part 1/rare_earth_part1.ipynb`
2. `Part2/rare_earth_part2.ipynb`
3. `Part3/rare_earth_part3.ipynb`
4. `Part4/rare_earth_part4.ipynb`
5. `Part5/rare_earth_part5.ipynb`
6. `Part6/rare_earth_part6.ipynb`

Part 6 takes about three minutes, and the others a few minutes in total. There is no data to download, and the random seeds are fixed, so a re-run should give the same numbers. Figures and tables are saved in the `output` folder beside each notebook.

## Main sources

- **Planet counts:** Petigura et al. (2018); Bryson et al. (2021); Fulton et al. (2021); Dressing & Charbonneau (2015); [Bergsten et al. (2023)](https://arxiv.org/abs/2310.11613); Wittenmyer et al. (2016); Van Eylen et al. (2019)
- **Stars and the Galaxy:** Kroupa (2001); Nordström et al. (2004); Raghavan et al. (2010); Winters et al. (2019); Gehrels et al. (2003); Madau & Dickinson (2014)
- **Planet conditions:** Kasting et al. (1993); Elser et al. (2011); Kokubo & Ida (2007); Lissauer et al. (2012)
- **Chemistry:** [Gianni et al. (2026)](https://doi.org/10.1126/science.adt2760); [Ekland et al. (1995)](https://doi.org/10.1126/science.7618102); [Sassanfar & Szostak (1993)](https://doi.org/10.1038/364550a0); Bartel & Szostak (1993); Kawamura & Ferris (1994); Kauffman (1993). Three were looked up through PubMed.
- **Constants:** Adams (2019); Tegmark et al. (2006); Huang, Adams & Grohs (2019); Borsanyi et al. (2015); Weinberg (1987)
- **Life and intelligence:** Spiegel & Turner (2012); [Sandberg, Drexler & Ord (2018)](https://arxiv.org/abs/1806.02404); [Kipping (2020)](https://arxiv.org/abs/2005.09008); [Mills et al. (2025)](https://arxiv.org/abs/2408.10293), abstract only
- **Where to look:** [Chen & Kipping (2018)](https://arxiv.org/abs/1806.08033); [Balbi & Grimaldi (2020)](https://arxiv.org/abs/2008.07586); [Kite, Gaidos & Onstott (2018)](https://arxiv.org/abs/1802.09006); [Salih (2025)](https://doi.org/10.1063/5.0304836); [Kipping (2026)](https://arxiv.org/abs/2605.02969)
