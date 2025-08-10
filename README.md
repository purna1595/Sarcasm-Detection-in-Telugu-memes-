# Sarcasm-Detection-in-Telugu-memes-
A machine learning project for detecting sarcasm in Telugu memes using NLP and computer vision techniques.

## 📌 Overview
This project implements a **multimodal deep learning approach** to detect sarcasm in Telugu memes by combining **image features** from ResNet50 with **tokenized text features** extracted from meme captions.

The model takes:
- **Visual Input:** Meme image
- **Text Input:** Text caption (Telugu/English or code-mixed)

…and classifies the meme as **Sarcastic** or **Non-Sarcastic** (or into multiple sentiment categories).

---

## 🎯 Key Features
- **ResNet50-based image feature extraction** (pre-trained on ImageNet)
- **Tokenization of meme captions** using Keras Tokenizer
- **Feature fusion** of image and text vectors
- **Dense neural network classifier**
- **Evaluation metrics** including accuracy, precision, recall, and classification report
- **Prediction script** for classifying new memes by ID

---

## 🗂 Dataset
- **Images:** Stored locally in `/content/memes/`
- **Metadata:** Meme IDs, text, and labels from an Excel sheet
- **Labels:** Encoded using `LabelEncoder` and converted to one-hot vectors
- **Text:** Preprocessed via tokenization and padding
- **Images:** Resized to `224x224` and normalized

---

## 🔍 Approach

### 1. **Data Loading**
- Mounted Google Drive and extracted `.rar` archive containing meme images
- Read metadata from `Memes.xlsx` using `pandas`

### 2. **Image Preprocessing**
- Loaded each image using OpenCV
- Resized to `(224, 224)`
- Normalized pixel values
- Used **ResNet50 (ImageNet weights, no top layer)** for feature extraction
- Flattened feature maps

### 3. **Text Preprocessing**
- Tokenized meme text using Keras `Tokenizer`
- Converted to sequences and padded to a maximum length of 100
- Managed code-mixed Telugu-English text

### 4. **Feature Fusion**
- Concatenated flattened image features with padded text sequences
- Passed through a fully connected network:
  - Dense(256, ReLU)
  - Dense(128, ReLU)
  - Dense(Output Classes, Softmax)

### 5. **Training**
- Split into train/test sets using `train_test_split`
- Optimizer: **Adam**
- Loss: **Categorical Crossentropy**
- Batch size: 32
- Epochs: 10

### 6. **Evaluation**
- Generated classification report for `Positive` and `Neutral` classes
- Calculated accuracy using `accuracy_score`

### 7. **Inference**
- Given a meme ID:
  - Loads the image from disk
  - Retrieves text from the dataset
  - Extracts image and text features
  - Fuses features and predicts sarcasm label

---

## 📊 Example Prediction
```plaintext
Enter image number (e.g., 1 for 1.JPG): 15
✅ Found image: /content/memes/1-2000/15.jpg
🖼️ Image: 15 → Prediction: Sarcastic
