# Research plan

Written on 2026-12-20, before any model was trained. Changes after that date are listed at the end, with the reason.

## Question

SDOBenchmark asks for the strongest solar flare an active region will produce in the next 24 hours, from images of the
previous 12 hours. Do image networks beat simple guesses and a few numbers measured on the magnetogram, when the scoring
is fair and the uncertainty is counted per active region?

## Data

SDOBenchmark (FHNW): 8,336 training samples from 1,091 active regions and 886 test samples from 91 other regions,
2012 to 2017. A sample is up to 40 JPEG images: 10 channels at 12 h, 5 h, 1.5 h and 10 min before the forecast window.

Known before training, from the labels and file names only:

- Always forecasting 5.29e-7 W/m2 (B5) gives a test MAE of 1.536e-5. The authors report 1.53e-5 for this constant and 3.6e-5
  for their network.
- 514 of 8,336 training samples (6.2%) and 176 of 886 test samples (19.9%) reach class M. The test set was sampled by
  flare class, so its base rate is not the Sun's and not the training set's.
- The 176 test samples of class M or above come from 25 active regions. Samples of one region are not independent.
- 799 of 886 test samples and 7,511 of 8,336 training samples have all 40 images. About 370 training samples have their first
  image 12 h 10 min before the window instead of 12 h.

- The labels are catalogue fluxes divided by 0.85, which removes an old GOES calibration factor (dataset code, `class_to_flux(...) / 0.85`).
  A flare listed as C8.5 at the time therefore has a label of 1e-5 W/m2. **Class M or above means `peak_flux` >= 1e-5 here**, the
  rule of the dataset's own scoring code and of today's GOES scale. With the classes as listed at the time, 162 test samples from
  22 regions reach M. That rule is a sensitivity check.
- 3,651 training and 248 test samples have the placeholder 1e-9: no flare was listed.
- Pixels are 8-bit and use fixed limits per channel: the magnetogram is linear and clipped at +/-250 G, AIA is logarithmic.
  Images can be compared with each other, but strong fields are saturated, so the magnetogram numbers are proxies for
  magnetic flux, not measurements of it.

## Models

1. **Constant**: B5 for the flux, the training base rate for the probability.
2. **Magnetogram numbers**: hand-made measurements of the magnetogram and the continuum image (field strength, area,
   polarity balance, gradients along the neutral line, sunspot area) at the four moments and their change, then logistic
   regression and gradient boosting. The one with the better cross-validated AUC is the reported one.
3. **Image network, all channels**: ResNet-18 with ImageNet weights and ten input channels, applied to each moment; the four
   feature vectors are joined and passed to a small head.
4. **Image network, magnetogram only**, four moments.
5. **Image network, all channels, last moment only.**

Networks 3 to 5 share the recipe, the folds and the seeds.

Every model gives three outputs: the probability of class M or above, the probability of class C or above, and the base-10 logarithm of
the flux, fitted with absolute (L1) loss. That last output is the conditional median. A median stays a median when the logarithm is
undone, so it is also the forecast that the MAE of the flux rewards.

**Missing images**, same rule for every model: a missing image is replaced by the nearest available moment of the same channel. If the
channel is missing at every moment, the network gets the channel's training mean and the magnetogram numbers get the training median.

## Training

- Five folds of the training set, split by active region and balanced by each region's strongest class. Everything
  (recipe, epochs, thresholds, calibration) is chosen from out-of-fold forecasts. The test forecast is the mean of the
  fold models.
- Three seeds per network: 45 training runs. Images at 128 x 128 px. Only vertical flips, the one augmentation the dataset's authors call safe.
- The test set is scored once, after all choices are made.

## Scores

- **Main score**: ROC AUC for class M or above in the next 24 h. It needs no threshold and does not depend on the base rate.
- True skill statistic (TSS). The threshold is the one with the best TSS on out-of-fold forecasts, averaged over seeds. Averaging five
  folds narrows the spread of the forecasts, so each fold model is scored with that threshold and the five TSS values are averaged.
- Brier score and Brier skill score (BSS), and a reliability curve. The main BSS reference is the test set's own base rate, which is
  the harder one to beat. The training base rate is reported next to it, because it is the one a forecaster would have had.
  Probabilities are calibrated with a logistic curve fitted on out-of-fold forecasts.
- MAE of the flux, the dataset's official score. The forecast is the model's conditional median, which is what the MAE
  rewards.
- The same for class C or above as a second target.

Intervals: 95%, from 10,000 bootstrap resamples of the test active regions, paired between models.

## Hypotheses

| | Statement | Supported if |
|---|---|---|
| H1 | The official score hides skill | at least one trained model has a TSS interval above 0, and no trained model lowers the constant's MAE by 5% or more |
| H2 | The image network beats the magnetogram numbers | AUC difference (3 minus 2) at least 0.02 and its interval excludes 0 |
| H3 | More wavelengths help | AUC difference (3 minus 4) at least 0.02 and its interval excludes 0 |
| H4 | The earlier moments help | AUC difference (3 minus 5) at least 0.02 and its interval excludes 0 |
| H5 | Probabilities that are calibrated on the training set are too low on this test set | mean forecast of model 3 at least 5 points below the observed share of class M or above, and the interval of the gap excludes 0 |

The way the test set was sampled makes H5 likely. The size of the gap is the result of interest.

A hypothesis that fails its rule is reported as not supported. With 25 strong-flare regions in the test set, small
differences cannot be resolved; a wide interval is reported as undecided, not as "no effect".

## Outputs

One notebook holds all the Python code and writes the app files, figures, result tables and paper macros.

## Changes after the start

1. **2026-12-20, before any network was trained: the 0.85 factor.** The plan above says the dataset's labels match today's GOES scale. They do
   not. NOAA's readme for the GOES 8-15 science data says 0.85 was the factor of the XRS-A channel and 0.7 that of XRS-B, the
   channel that defines flare classes. The dataset divided by 0.85, so its labels sit between the scale of the time and today's. The main rule
   (`peak_flux` >= 1e-5, a flare listed as C8.5) stays, because it is the rule of the dataset's scoring code. A second sensitivity check is added:
   M1 on today's scale, a flare listed as C7. No hypothesis changes.
2. **2026-12-21, after the test set was scored: exploratory checks.** The verdicts were already decided: H5 supported; H1, H2, H3 and H4 not
   supported. Two questions came from the results. Is the tie between models also there on the 123 strong-flare regions of the training set, out of
   fold? How far does a single magnetic number get, chosen on the training regions and used without fitting? Both are reported as exploratory,
   whatever they show, and change no verdict.
3. **2026-12-21, final run on Kaggle.** I first ran everything on my laptop (one RTX 4060), then ran the same notebook on Kaggle (two T4 GPUs). The networks came out slightly
   different, because GPU training is not repeatable bit for bit: test AUCs moved by at most 0.003 and no verdict changed. The out-of-fold lead of the full network over the magnetic
   numbers moved from 0.036 to 0.039. All reported numbers come from the Kaggle run.
