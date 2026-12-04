
# Voice Disorder Detection Using Machine Learning

## Project Overview

This project focuses on the identification and classification of voice disorders using Digital Signal Processing (DSP) and Machine Learning techniques. Acoustic features extracted from human voice signals are analysed to distinguish between normal speech, mild voice disorders and severe voice disorders.

The research explores a non-invasive approach to early voice disorder detection through acoustic signal analysis.

## Objectives

- Analyse male and female voice signals.
- Extract temporal and spectral features from audio signals.
- Identify abnormalities in voice characteristics.
- Classify voice disorders using machine learning.
- Evaluate model performance.

## Technologies Used

- Python
- Digital Signal Processing (DSP)
- Machine Learning
- Speech Signal Processing
- Support Vector Machine (SVM)

## Methodology

1. Voice sample collection
2. Audio signal preprocessing
3. Acoustic feature extraction
4. Machine learning classification
5. Performance evaluation

## Feature Extraction Techniques

| Technique | Application |
|---|---|
| Fourier Transform | Frequency-domain analysis |
| Spectrogram | Time-frequency analysis |
| MFCC | Acoustic feature extraction |
| Zero Crossing Rate | Temporal signal analysis |
| Spectral Centroid | Frequency distribution analysis |
| Spectral Rolloff | Spectral energy analysis |
| Spectral Flux | Spectral variation analysis |
| Chroma Features | Harmonic content analysis |

## Classification

The reported Support Vector Machine (SVM) classifier categorises voice samples into three classes:

- Class 0 - Normal Speech
- Class 1 - Mild Disorder
- Class 2 - Severe Disorder

## Experimental Results

| Classification | Correct Predictions | Recall |
|---|---:|---:|
| Normal Speech | 14/20 | 70% |
| Mild Disorder | 26/26 | 100% |
| Severe Disorder | 16/20 | 80% |

**Overall Classification Accuracy: 84.85%**

**Total Correct Predictions: 56 out of 66 samples**

The overall accuracy is calculated from the confusion matrix presented in the research paper.

## Research Publication

**Paper Title:** Identification of Voice Disorderliness Using Machine Learning Algorithm

**Authors:** Gayathri S, Jeya Prakash Kadambarajan, Harita S, Rakshani T and Gayathri K.

**Publisher:** IEEE

**Conference:** 2025 International Conference on Computing and Communication Technologies (ICCCT)

**Publication Year:** 2025

**DOI:** 10.1109/ICCCT63501.2025.11019856

**Publication Link:** [IEEE Research Paper](https://doi.org/10.1109/ICCCT63501.2025.11019856)


## Research Areas

- Digital Signal Processing
- Speech and Audio Processing
- Machine Learning
- Biomedical Signal Processing
- Acoustic Feature Extraction

## Limitations and Future Scope

- Reduce potential model overfitting.
- Improve classification performance.
- Validate the model using larger datasets.
- Explore real-time voice disorder detection.
- Conduct further clinical validation.

## Project Status

- Voice signal analysis using Python and Google Colab.
- Temporal and spectral feature extraction.
- Acoustic analysis using MFCC and spectrograms.
- Experimental visualisation of male and female voice signals.
- Machine learning-based voice disorder detection research.
- Research published at IEEE ICCCT 2025.

