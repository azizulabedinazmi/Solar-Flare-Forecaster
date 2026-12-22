<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Animated banner: a glowing Sun with magnetic loops; one loop flashes while an X-ray curve runs below"/>
</p>

<p align="center">
  <a href="https://www.kaggle.com/code/azizulabedinazmi/solar-flare-forecaster"><img src="assets/badges/kaggle.svg" alt="Kaggle notebook, T4 x2"/></a>
  <a href="Solar-Flare-Forecaster-Paper.pdf"><img src="assets/badges/paper_pdf.svg" alt="Paper PDF (two-column)"/></a>
  <a href="https://www.python.org/"><img src="assets/badges/python.svg" alt="Python"/></a>
  <a href="https://pytorch.org/"><img src="assets/badges/pytorch.svg" alt="PyTorch"/></a>
  <a href="LICENSE"><img src="assets/badges/license.svg" alt="MIT licence"/></a>
  <a href="https://orcid.org/0009-0003-5269-6900"><img src="assets/badges/orcid.svg" alt="ORCID 0009-0003-5269-6900"/></a>
</p>

**Can a neural network see a solar flare coming? I gave one 40 NASA images per forecast. Then I tried a single number measured on one
magnetic map. On the test set I could not tell them apart.**

<p align="center">
  <a href="https://huggingface.co/spaces/azizulabedinazmi/solar-flare-forecaster"><b>Play against the model</b></a> ·
  <a href="https://www.kaggle.com/code/azizulabedinazmi/solar-flare-forecaster"><b>Run the notebook</b></a> ·
  <a href="Solar-Flare-Forecaster-Paper.pdf"><b>Read the paper</b></a>
</p>

<p align="center">
  <img src="figures/demo_region.gif" width="90%" alt="Animation: four views of one region of the Sun at four moments, then the model's odds, then the flare that followed"/>
</p>

## What I found

| Will there be a strong flare (class M or X) in the next 24 hours? | AUC on 91 unseen regions | 95% interval |
|---|---|---|
| Guessing | 0.500 | |
| **One number**: length of the line where opposite magnetic poles meet | **0.856** | 0.781 to 0.912 |
| 65 simple measurements, logistic regression | 0.859 | 0.785 to 0.915 |
| Network, magnetic map only | 0.849 | 0.782 to 0.903 |
| Network, all 10 channels, last moment only | 0.864 | 0.803 to 0.910 |
| **Network, all 40 images** | **0.862** | 0.795 to 0.913 |

- **Everything beats guessing.** The models find real warning signs.
- **The network does not clearly beat one number.** The test set has only 25 regions with strong flares, too few to separate scores this close.
- **There is a hint of more.** On 123 such regions in the training set, scored out of fold, the network leads the simple measurements by 0.039 (0.024 to 0.055). I
  looked at this after the test results, so treat it as a lead to follow, not a finding.
- **Earlier images did not help.** One look ten minutes before is as good as four looks over 12 hours.
- **The benchmark's official score is hard to read.** Always answering "tiny flare" has an error of 1.54e-5. The benchmark's published network is at 3.6e-5 and my models at 1.39e-5 to
  1.43e-5, although their skill score goes from 0 to about 0.55.
- **The labels use the wrong correction factor.** The dataset divides old flare sizes by 0.85. NOAA's documentation says the channel that defines flare classes needed 0.7. This moves the
  line between class C and M. The result holds on all three scales.

I fixed five hypotheses and their pass rules before training. Four failed. They are in the paper as they came out, and [RESEARCH_PLAN.md](RESEARCH_PLAN.md) lists every change made after the
start.

<p align="center">
  <img src="figures/fig_auc.png" width="85%" alt="AUC of one number, 65 numbers and three networks, on the test regions and on the training regions"/>
</p>

## Play against the model

Ten real regions of the Sun. Watch the magnetic field and the hot gas for 12 hours, make your call, then see what the Sun did. The regions come from the test set by a fixed random draw.
**[Open the app](https://huggingface.co/spaces/azizulabedinazmi/solar-flare-forecaster)**. It runs in your browser, on a phone too.

## Where it fails

<p align="center">
  <img src="figures/fig_errors.png" width="80%" alt="Two confident false alarms and two strong flares the network gave odds under one percent"/>
</p>

The network gave two regions more than even odds and got C flares. It gave two others under 1% and got M flares. Its odds are also about 7 points too low on the test set, which is stormier than
the training set. **This is a research project. For real forecasts use [NOAA's Space Weather Prediction Center](https://www.swpc.noaa.gov/).**

## Run it yourself

The whole study is **one notebook**, [`solar-flare-forecaster.ipynb`](solar-flare-forecaster.ipynb): data checks, training, statistics, figures, the app's data and every number in the paper. Only the
app's web page lives outside it.

1. Open it [on Kaggle](https://www.kaggle.com/code/azizulabedinazmi/solar-flare-forecaster) and press **Copy & Edit**. SDOBenchmark and my [trained runs](https://www.kaggle.com/datasets/azizulabedinazmi/solar-flare-forecaster-runs) are already attached.
2. Choose **GPU T4 x2** and turn the internet on.
3. Run all cells. With the trained runs attached, it skips training, finishes in minutes and gives exactly the numbers here. Remove them to train from scratch: about 1 h 45 min on two T4 GPUs.

| Folder | What is in it |
|---|---|
| [`paper/`](paper) | LaTeX source of the paper and the [reference check](paper/references_check.md) |
| [`figures/`](figures), [`results/`](results) | figures and all scores, written by the notebook |
| [`huggingface/`](huggingface) | the app |

## Cite

```bibtex
@misc{azmi2026solarflare,
  author       = {Azmi, Azizul Abedin},
  title        = {Does It Beat Guessing? An Honest Test of Solar Flare Forecasting from Images},
  year         = {2026},
  howpublished = {\url{https://github.com/azizulabedinazmi/Solar-Flare-Forecaster}},
  note         = {Preprint. Author ORCID: 0009-0003-5269-6900},
  orcid        = {0009-0003-5269-6900}
}
```

Please also cite [SDOBenchmark](https://i4ds.github.io/SDOBenchmark/) by Roman Bolzern and Michael Aerni (FHNW).

## Licence and thanks

Code: MIT. SDOBenchmark: CC0 on Kaggle. Images courtesy of NASA/SDO and the AIA and HMI science teams. Thanks to the FHNW team for building the dataset.

How AI tools were used is stated in the paper.
