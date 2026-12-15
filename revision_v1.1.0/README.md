# Major revision and extended evaluation — v1.1.0

Federated Learning versus Homomorphic Encryption for Privacy-Preserving Clinical Prediction: A Comparative Evaluation Across Heart Disease and Stroke Risk Datasets

Monday Jubrin Abdullahi, Johnwendy C.N., Segun Emmanuel Ibitoye, Sandeep Dasari.

This directory supplements the original implementation (v1.0.0). It does not replace it. FL training and CKKS inference address different lifecycle stages. The experiments use public benchmark datasets and simulated hospitals, not a clinical deployment.

## Reproduction

Use a fresh Google Colab CPU runtime for each notebook. Run cells in order. The notebooks contain their own installation and dataset acquisition steps and export results as ZIP archives. Phase 2B embeds the original reference CSVs; 3ABC and 3F embed reference values for cross-checking. Run in the order below. Archived results are supplied for comparison, not as inputs required for the notebooks. Use fresh runtimes because output directories may already exist on reruns. Python 3.13.18 was recorded in the archived runs; full environment snapshots are in each results directory. `requirements-observed.txt` lists observed core versions, not a validated installation lockfile. Runtime and ciphertext serialization sizes may vary across environments. Do not interpret repeated overlapping splits as independent samples.

| Notebook | Archived results | Purpose |
|---|---|---|
| THC_Phase2B_Baseline_Reproduction.ipynb | results/2B | Original baseline and dataset audit |
| THC_Phase3ABC_Extended_Evaluation.ipynb | results/3ABC | 20 seeds, six FL configurations, paired contrasts, calibration and threshold analysis |
| THC_Phase3DE_CKKS_Runtime_Communication.ipynb | results/3DE | Encrypted inference fidelity, timing and communication |
| THC_Phase3F_Privacy_Risk.ipynb | results/3F | Exploratory final-model membership inference |

## Data access

- Heart Disease: https://archive.ics.uci.edu/dataset/45/heart+disease
- Stroke Prediction: https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset

Obtain data from the original providers subject to their terms. No raw dataset is bundled. Fingerprints in `dataset_fingerprints.json` match the four archived runs. The heart fingerprint is of the dataframe CSV representation used in the notebooks, not the original download. Record-level predictions and query scores are deliberately excluded from this public bundle pending licensing/privacy review; the notebooks regenerate them locally. Aggregate results and audit tables are included. No secret keys are distributed. Supporting materials may be requested from the corresponding author subject to third-party terms.

## Interpretation

The extended experiments retain the original logistic regression and FedAvg framework. CKKS uses logical client/server separation in one process, not a real network deployment. The membership-inference audit is not a formal privacy guarantee; it does not test gradient inversion or all possible attacks. No statistical equivalence or clinical readiness is established.

## Integrity and scope

`SHA256SUMS.txt` lists hashes of the distributed files. Notebook sources are unchanged from the supplied revision notebooks. The release package was assembled from saved outputs, not rerun during packaging. The original repository's licensing terms remain unchanged; no new license is asserted here.
