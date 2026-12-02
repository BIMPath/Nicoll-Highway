# Supplemental Materials

Supplemental Materials for the paper **“Role of Digital Twins in Back Analysis and Contractual Disputes in Deep
Excavations”** by Mohsen Khosravi, submitted to the *Journal of Management in Engineering* (ASCE). The full
citation and DOI of the paper will be added here on publication.

## Contents

| File | Content |
|---|---|
| [`Supplemental_Materials.pdf`](Supplemental_Materials.pdf) | The Supplemental Materials referred to in the paper: S1, subsurface reconstruction in the virtual model (Equations S1 and S2, Figure S1); S2, monitoring data flow and model updating (Figure S2); S3, strut sections and soil properties (Tables S1 and S2). |
| [`Nicoll_Highway_wall_deflection_recorded_and_predicted.csv`](Nicoll_Highway_wall_deflection_recorded_and_predicted.csv) | The recorded wall-deflection profiles used in the paper and the profiles predicted by the digital twin’s predictor. |

## Recorded and predicted wall deflection

The CSV file has one row per depth node, 88 nodes from −0.34 m to −40.59 m, ordered from the top of the wall
downward.

| Column | Unit | Content |
|---|---|---|
| `depth_m` | m | Depth of the node, negative downward, as plotted in Figure 3 of the paper |
| `recorded_2004-02-19_mm` to `recorded_2004-04-20_mm` | mm | Recorded horizontal wall deflection on 19 February, 9 March, 3 April, 15 April, 17 April and 20 April 2004 |
| `predicted_2004-04-15_mm`, `predicted_2004-04-17_mm`, `predicted_2004-04-20_mm` | mm | Deflection predicted for the same date by the residual-learning predictor (Section 3.1.3 and Algorithm 1 of the paper) |

**Recorded profiles.** The six profiles shown in Figure 3 of the paper were digitized from the published
inclinometer profiles of the Nicoll Highway collapse and interpolated linearly onto the depth nodes of the
20 April 2004 profile. Seven values lie just above the shallowest digitized point of their profile (three on
9 March, two on 15 April and two on 17 April) and are extrapolated linearly, as in the analysis.

**Predicted profiles.** Each predicted profile is made from the preceding recorded profile: 15 April from 3 April
(an interval of 12 days), 17 April from 15 April (2 days) and 20 April from 17 April (3 days). The predictor is a
random forest of 1,000 trees with a maximum depth of 12 and a fixed random seed (42), trained on the four
transitions from 19 February to 17 April. The 15 and 17 April profiles are therefore fitted values; the 20 April
profile is the only one-step-ahead forecast, made from a transition not seen in fitting.

**Check against the paper.** The differences between the recorded and predicted columns reproduce Table 1 of the
paper:

| | 15 April | 17 April | 20 April |
|---|---:|---:|---:|
| Root mean square error, RMSE (mm) | 1.273 | 1.126 | 26.606 |
| Mean absolute error, MAE (mm) | 0.753 | 0.727 | 18.951 |

## Contact

Mohsen Khosravi. Questions about these materials can be raised as an issue in this repository.
