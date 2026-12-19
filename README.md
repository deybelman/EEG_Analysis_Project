# Alpha-Band Entropy Suppression Tracks Cortical State Transitions During High Arousal 

This EEG data analysis project was developed by **Pearl Werbach** (Neuroscience, '28) and **Daniel Eybelman** (Applied Mathematics, '29) for an iGEM undergraduate computational biology symposium at UC Berkeley. The completed poster can be found in this repository.

## Setup

### Installing Dependencies

Before running the analysis notebook, install the necessary packages using the requirements file:

```bash
pip install -r requirements.txt
```

### Data Files

**Note:** Data files are not included in this repository due to licensing reasons. 

To run the analysis notebook, you must place the ASCERTAIN dataset files in the `/data` directory before running the notebook. The expected directory structure should be:

```
# Alpha-Band Entropy Suppression Tracks Cortical State Transitions During High Arousal

Does the complexity of frontal EEG activity change with how emotionally arousing a film clip is? This project measures Lempel-Ziv complexity (LZC), a measure of signal diversity often used as an index of "neural entropy," in single-sensor EEG recorded while people watched emotional movie clips, and relates it to their arousal ratings.

The project was developed through the iGEM x ULAB Computational Biology Workshop Series (Fall 2025) and presented as a poster at the Cal Undergraduate Bioengineering Symposium (UC Berkeley, December 2025). The poster PDF is in this repository: [`CUBS.poster.DE.PW.25.pdf`](CUBS.poster.DE.PW.25.pdf).

**Authors:** Pearl Werbach (Neuroscience, '28; [@pearlwerbach](https://github.com/pearlwerbach)) and Daniel Eybelman (Applied Mathematics, '29; [@deybelman](https://github.com/deybelman))

<!-- TODO (Pearl): add a one-line statement of who did what, if you want one -->

## Main result

Averaged per clip (36 clips), clips rated as more arousing had lower alpha-band LZC (Pearson r = −0.56, p = 3.4 × 10⁻⁴). No other band showed a clip-level association at p < .05 except the upper alpha band alone (r = −0.37, p = .027).

At the level of individual trials, the effect did not hold up. In mixed-effects models with a random intercept for each participant and a fixed effect for each clip (865 trials, 32 participants), LZC in no band significantly predicted arousal ratings (all p > .29; alpha, b = 0.08, SE = 0.26, p = .74).

So the evidence is a between-clip association: the clips that people found more arousing, on average, also produced lower alpha complexity, on average. It does not show that a given person's alpha complexity drops on the trials they found more arousing.

![Mean arousal rating per clip vs. mean alpha-band LZC per clip](higher%20arousal%20ratings%20are%20associated%20with%20lower%20alpha%20lmz.png)

## Data

The data come from the **ASCERTAIN** dataset: 58 participants watched 36 emotional movie clips while EEG, ECG and skin conductance were recorded, then rated each clip for arousal, valence and other dimensions. EEG was recorded with a single dry-electrode commercial NeuroSky headset.

- Dataset page and access: https://ascertain-dataset.github.io/
- Access requires signing the ASCERTAIN End User License Agreement. The data are for non-commercial research use and may not be redistributed, so **they are not included in this repository**. Request access from the dataset authors and place the files as shown under [Running the analysis](#running-the-analysis).
- Please cite the dataset as the EULA requires:

  > J. Wache, R. Subramanian, M. Khomami Abadi, R. L. Vieriu, N. Sebe, and S. Winkler. 2015. Implicit user-centric personality recognition based on physiological responses to emotional videos. In *Proceedings of the 2015 ACM International Conference on Multimodal Interaction (ICMI '15)*, 239–246. https://doi.org/10.1145/2818346.2820736

  The dataset page also links the journal paper describing the dataset: https://ieeexplore.ieee.org/document/7736040

## Methods

All steps are in [`analysis final.ipynb`](analysis%20final.ipynb).

1. **Loading.** Each participant × clip EEG file (`EEG_Clip<n>.mat`, variable `ThisEEG`) is an 8 × time matrix. The notebook treats the 8 rows as NeuroSky's eight frequency-band signals: delta, theta, low and high alpha, low and high beta, low and high gamma.
2. **Quality filtering.** Trials rated 4 (problematic), 5 (bad) or 6 (missing) on the dataset's EEG quality scale are dropped, keeping ratings 1–3. Participants with fewer than 3 usable trials are dropped. The analysis uses participants 1–36, the ones with arousal ratings in `Arousal.csv`.
3. **Lempel-Ziv complexity.** Each band signal is split into non-overlapping 2-second epochs (32 Hz sampling, 64 samples per epoch). Each epoch is z-scored, binarized at zero, and scored with `antropy.lziv_complexity`. Epoch scores are averaged to give one LZC value per band per trial. Alpha, beta and gamma are also averaged across their two sub-bands.
4. **Trial-level models.** For each band, a linear mixed model: `Arousal ~ LZC + C(Video_ID)`, random intercept per participant (statsmodels `mixedlm`, ML fit).
5. **Clip-level correlations.** For each clip, arousal and each band's LZC are averaged across participants after dropping values more than 2.5 SD from that clip's mean. Clip means are then correlated with Pearson's r (n = 36 clips).

[`analysis.ipynb`](analysis.ipynb) is the earlier exploratory notebook. It also covers valence, per-participant averages, and correlations between LZC and Big Five personality scores (with Benjamini-Hochberg FDR correction).

<!-- TODO (Pearl): if you want the personality result in the README (the poster says trait differences had negligible influence), add the numbers from analysis.ipynb here -->

## Running the analysis

Requires Python 3.9+ <!-- TODO (Pearl): confirm the Python version you used -->

```bash
pip install -r requirements.txt
jupyter lab
```

Then open `analysis final.ipynb` and run all cells. The notebook expects the ASCERTAIN files in `data/`, using the relative paths below:

```
data/
├── Arousal.csv
├── Valence.csv
├── Data_Quality_Evaluation.csv
├── Dt_SelfReports.mat
├── Personality_Details.xls - Results.csv
└── EEGData/
    ├── Movie_P01/
    │   ├── EEG_Clip1.mat
    │   └── ... EEG_Clip36.mat
    └── ... Movie_P58/
```

<!-- TODO (Pearl/Daniel): note how Arousal.csv, Valence.csv, Data_Quality_Evaluation.csv and the personality CSV were exported from the original ASCERTAIN files, so someone starting from the download can recreate them -->

`requirements.txt` pins the full environment, including Jupyter. The packages the analysis itself uses are numpy, pandas, scipy, antropy, statsmodels, matplotlib and seaborn.

## Limitations

- **Between-clip, not within-person.** The significant result is a correlation across 36 clip averages. The trial-level mixed models found no effect in any band.
- **Multiple comparisons.** Eleven band measures were tested against arousal at the clip level with no correction. The alpha-mean result (p = 3.4 × 10⁻⁴) would still pass a Bonferroni threshold for 11 tests (.05 / 11 ≈ .0045); the upper-alpha result (p = .027) would not.
- **One consumer-grade sensor.** All EEG comes from a single dry forehead electrode on a commercial headset, so there is no spatial information and the signal is prone to eye and muscle artifacts, especially in higher bands.
- **What the 8 rows are.** The ASCERTAIN documentation describes the EEG file as an 8 × time matrix sampled at 32 Hz but does not label the rows. The band labels used here are our reading of the NeuroSky output and should be checked against the dataset authors' description.
- **LZC on band signals.** LZC is computed on 32 Hz band-level signals, not on broadband raw EEG, so it is not directly comparable to LZC values in studies that use raw high-density EEG.
- **Passive viewing.** Arousal is induced by watching clips, with no task or response, and is rated afterward on a single scale.

## License

<!-- TODO (Pearl/Daniel): choose a license for the code (for example MIT) and add a LICENSE file. The ASCERTAIN data are covered by their own EULA, not by this license. -->

## Acknowledgements

Supported by Cal NERDS and the iGEM x ULAB Computational Biology Workshop Series, Fall 2025.


## Usage

Once the data files are in place and dependencies are installed, you can run the analysis notebook `analysis final.ipynb` to perform the EEG data analysis.

## Authors
- Pearl Werbach ([@pearlwerbach](https://github.com/pearlwerbach))
- Daniel Eybelman ([@deybelman](https://github.com/deybelman))
