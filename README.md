# CrySense: Intelligent Infant Cry Analysis 👶🤖

## 📌 Overview

**CrySense** is an AI-powered system designed to classify infant cries and help parents better understand their babies' needs.

The system uses Deep Learning and audio processing techniques to analyze infant crying sounds and identify possible reasons behind them, helping parents respond more effectively to their infants.

This project was developed as a Graduation Project at **Yarmouk University**, under the supervision of **Dr. Ali Malkawi**.

## 🎯 Problem Statement

Infants rely on crying as their primary way of communicating their needs. However, parents often struggle to understand the reasons behind their babies' cries.

Misinterpreting these cries can increase parental stress and delay appropriate care.

CrySense aims to address this challenge by developing an intelligent system capable of analyzing and classifying infant cries using Artificial Intelligence.

## 🚀 Key Features

- AI-powered infant cry classification.
- Audio processing and analysis.
- Deep Learning-based prediction.
- Interactive web application built with Streamlit.
- User-friendly interface designed to help parents understand possible reasons behind infant cries.

## 🧠 Technologies & Tools

- **Python** – Main programming language.
- **PyTorch** – Deep Learning model development and training.
- **CNN (M5-CNN)** – Audio classification model.
- **Librosa** – Audio processing and feature extraction.
- **Streamlit** – Interactive web application.
- **NumPy & Pandas** – Data processing and manipulation.

## 📊 Dataset & Preprocessing

Three different infant cry datasets were integrated to create a more comprehensive dataset.

The preprocessing pipeline included:

- Audio segmentation.
- Voice Activity Detection (VAD).
- Resampling.
- Audio normalization.
- Data cleaning.
- Data augmentation to increase dataset diversity.

## ⚙️ Model Architecture & Training

CrySense uses the **M5-CNN architecture**, a Convolutional Neural Network designed to process raw audio signals directly.

The project explored different audio representations, including:

- Raw Waveform.
- Mel-Spectrogram.
- MFCC (Mel-Frequency Cepstral Coefficients).

The dataset was divided into three subsets:

| Dataset | Percentage |
|---|---:|
| Training | 80% |
| Validation | 10% |
| Testing | 10% |

## 📈 Results

The best achieved validation accuracy was **56.35%**.

The highest F1-score achieved for the "Hungry" class was **0.63**.

These results provided a foundation for further improvements in infant cry classification.

## ⚠️ Challenges

Some of the main challenges encountered during development included:

- Imbalanced dataset classes.
- Background noise in audio recordings.
- Limited infant cry samples.
- Difficulty distinguishing between similar crying patterns.

To address these challenges, we applied data augmentation, audio cleaning, and CNN-based modeling techniques.

## 🔮 Future Improvements

- Developing a dedicated mobile application.
- Expanding the classification system to support additional cry categories.
- Improving model accuracy through larger and more diverse datasets.
- Developing personalized models for better classification performance.

## 👩‍💻 Team Members

This project was developed by:

- Mayar Alawneh
- Huda Abu Safa
- Roaa Ishash

**Supervisor:** Dr. Ali Malkawi

**University:** Yarmouk University

---

⭐ *CrySense – Using Artificial Intelligence to better understand infant communication.*
