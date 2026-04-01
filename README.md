# AI-Driven Network Intrusion Detection Using Sequential Deep Learning

This project compares traditional machine learning models and LSTM-based deep learning models for network intrusion detection.

## Team Members
- Yogi Patel ()
- Sharad Patel (sp2703)
- Tilak Patel ()

## Project Overview

This project explores network intrusion detection using the CICIDS2017 dataset. The main goal was to compare classical machine learning models with a sequential deep learning model to see how well they detect malicious traffic. The project began with a binary classification experiment on a single web-attacks file, then expanded into a larger multi-file binary study using Web Attacks, PortScan, and DDoS traffic. A cross-file generalization experiment was also included to test whether models trained on some attack files could still perform well on a completely different held-out file. Finally, a multiclass classification experiment was performed to classify specific web attack types such as Brute Force, SQL Injection, and XSS.

The strongest model in this project was Random Forest. It consistently gave the best overall balance of precision, recall, and false positive control. The LSTM model worked as a sequence-based baseline, but it did not outperform the strongest classical model in the current setup. One of the most important findings was that performance dropped sharply in the cross-file experiment, showing that strong results on random train/test splits do not automatically mean strong generalization to unseen traffic files.


## Project Goals

The project was designed around the following questions:

- Can machine learning models detect malicious network traffic accurately using labeled network flow data?
- Does a sequential deep learning model such as an LSTM outperform classical machine learning baselines?
- How well do models generalize when tested on a different held-out attack file?
- Can the model distinguish between specific web attack categories in a multiclass setting?

## Datasets Used

This project uses files from the **CICIDS2017** intrusion detection dataset.

### Main files used
- `Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv`
- `Friday-WorkingHours-Afternoon-PortScan.pcap_ISCX.csv`
- `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv`

### Experiment usage
- **Single-file binary classification:** Thursday Web Attacks
- **Multi-file binary classification:** Thursday Web Attacks + Friday PortScan + Friday DDoS
- **Cross-file generalization:** trained on Web Attacks + DDoS, tested on PortScan
- **Multiclass classification:** Thursday Web Attacks only

---

## Project Structure

```text
.
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   ├── 01_data_loading.ipynb
│   ├── 03_binary_multi_file_experiments.ipynb
│   ├── 04_cross_file_generalization.ipynb
│   ├── 05_multiclass_web_attacks.ipynb
│   └── 06_final_summary_and_report_prep.ipynb
├── results/
├── src/
├── requirements.txt
├── README.md
└── .gitignore