# Multilingual Intelligent OCR System

A Deep Learning based OCR system that recognizes English words and sentences from images, performs sentiment analysis on the recognized text, and translates the result from English to Marathi.

This project was developed as part of a Research Internship in Artificial Intelligence and Deep Learning.

---

## Project Overview

The system combines **Computer Vision, Deep Learning, Natural Language Processing, and Machine Translation** into a single pipeline.

The main workflow is:

```text
Input Image
     ↓
Image Preprocessing
     ↓
CNN Feature Extraction
     ↓
Transformer Encoder-Decoder
     ↓
English Text Prediction
     ↓
Sentiment Analysis
     ↓
English → Marathi Translation
     ↓
Final Output
```

The system takes an image containing English text as input and predicts the corresponding word or sentence. The recognized English text is then analyzed for sentiment and translated into Marathi.

---

## Main Features

* English word and sentence recognition from images
* CNN-based visual feature extraction
* Transformer-based sequence prediction
* Data augmentation for OCR training
* Beam Search decoding
* Positive / Neutral / Negative sentiment classification
* English → Marathi translation
* Fuzzy matching for unknown English words
* Model checkpoint saving and loading
* Google Colab based training and inference

---

## System Architecture

### 1. Image Input

The user uploads an image containing English handwritten or text content.

### 2. Image Preprocessing

The image is converted to grayscale and cropped around the text region. It is then resized while maintaining the required input dimensions.

The OCR model uses an input size of:

```text
96 × 1024
```

### 3. Data Augmentation

The training pipeline applies several transformations to character images, including:

* Rotation
* Shearing
* Scaling
* Contrast adjustment
* Brightness adjustment
* Gaussian blur
* Random noise

These transformations help the model learn variations in handwriting and image appearance.

### 4. CNN Feature Extraction

The OCR model uses multiple convolutional blocks to extract visual features from the input image.

The CNN contains convolution, batch normalization, ReLU activation, and max-pooling layers.

The extracted visual features are converted into a sequence that is passed to the Transformer.

### 5. Transformer OCR

The OCR architecture uses a Transformer encoder-decoder.

```text
Input Image
     ↓
CNN Feature Extractor
     ↓
Positional Encoding
     ↓
Transformer Encoder
     ↓
Transformer Decoder
     ↓
Character Prediction
```

The model configuration includes:

```text
Embedding Dimension : 256
Attention Heads     : 8
Encoder Layers      : 4
Decoder Layers      : 4
Feed Forward Dim    : 1024
Dropout             : 0.1
```

### 6. Beam Search

During inference, the model uses **Beam Search with beam size 5** to explore multiple possible character sequences instead of selecting only the highest-probability character at each step.

This helps reduce cascading prediction errors during word or sentence recognition.

---

## OCR Training

The OCR model is trained using:

```text
Optimizer    : AdamW
Learning Rate: 3 × 10⁻⁴
Weight Decay : 1 × 10⁻⁴
Loss         : Cross Entropy Loss
Label Smoothing: 0.1
Epochs       : Up to 50
```

A learning-rate scheduler is also used to reduce the learning rate when validation loss stops improving.

The model saves the checkpoint whenever a better validation loss is obtained.

---

## Sentiment Analysis

After OCR prediction, the recognized English text is passed to a separate sentiment analysis model.

The sentiment classifier uses:

```text
Character Embedding
       ↓
Bidirectional LSTM
       ↓
Fully Connected Layer
       ↓
Sentiment Class
```

The three sentiment classes are:

```text
Negative
Neutral
Positive
```

The model represents each word as a sequence of characters and uses a **BiLSTM** to learn character-level patterns.

### Sentiment Model Parameters

```text
Embedding Dimension : 48
Hidden Dimension    : 96
Number of Classes   : 3
Optimizer           : Adam
Learning Rate       : 0.001
Training Epochs     : 40
```

---

## English → Marathi Translation

The recognized English text is translated using an English-Marathi dictionary stored as a CSV file.

The dictionary contains:

```text
English → Marathi
```

The translation process first checks for an exact match.

If an exact match is unavailable, the system uses Python's `get_close_matches()` function to find the closest matching word with a similarity cutoff of `0.75`.

```text
Recognized English Word
          ↓
     Exact Match?
      ↙       ↘
    Yes        No
     ↓          ↓
 Marathi     Fuzzy Match
 Translation     ↓
             Marathi
             Translation
```

If no suitable match is found, the system returns:

```text
Meaning not found
```

---

## Complete Pipeline

The final implemented pipeline is:

```text
                INPUT IMAGE
                     │
                     ▼
             Image Preprocessing
                     │
                     ▼
             CNN Feature Extractor
                     │
                     ▼
           Transformer Encoder
                     │
                     ▼
           Transformer Decoder
                     │
                     ▼
             English Text
                     │
             ┌───────┴────────┐
             ▼                ▼
      Sentiment Analysis   Translation
             │                │
             ▼                ▼
     Positive/Neutral/    English → Marathi
        Negative               │
             │                │
             └───────┬────────┘
                     ▼
                FINAL OUTPUT
```

---

## Example

### Input

An image containing:

```text
Good day
```

### OCR Output

```text
Good day
```

### Sentiment

```text
Positive
```

### Marathi Translation

```text
चांगला दिवस
```

---

## Technologies Used

* Python
* PyTorch
* NumPy
* Pandas
* OpenCV / PIL
* Matplotlib
* Scikit-learn
* NLTK
* Wordfreq
* Google Colab

---

## Project Structure

Since this repository contains the notebook only:

```text
multilingual-intelligent-ocr-system/
│
├── Group1_final(2).ipynb
│
└── README.md
```

The notebook contains the complete implementation of the OCR, sentiment analysis, and translation pipeline.

---

## How to Run

### 1. Open Google Colab

Upload:

```text
Group1_final(2).ipynb
```

### 2. Enable GPU

Go to:

```text
Runtime → Change runtime type → T4 GPU
```

### 3. Mount Google Drive

The notebook uses Google Drive for storing model checkpoints.

### 4. Prepare Required Files

The notebook expects the required character-image dataset and English-Marathi dictionary to be available at the paths specified inside the notebook.

The translation dictionary is expected at:

```text
/content/drive/MyDrive/Dataset/english_marathi_dictionary.csv
```

### 5. Run the Notebook

Run the cells sequentially to:

1. Prepare the OCR dataset
2. Build the glyph bank
3. Train the CNN-Transformer OCR model
4. Save the OCR checkpoint
5. Load the OCR model
6. Train the sentiment classifier
7. Load the sentiment model
8. Upload an input image
9. Predict the English text
10. Perform sentiment analysis
11. Translate the recognized English word into Marathi

---

## Internship Learning

This project was developed after studying several Deep Learning concepts during the research internship, including:

* Artificial Neural Networks
* Perceptron
* Multi-Layer Perceptron
* Convolutional Neural Networks
* Backpropagation
* Stochastic Gradient Descent
* Attention Mechanism
* Transformer Architecture

The internship progression included practical implementation of ANN and CNN fundamentals, perceptron and MLP models, CNN-based image prediction, SGD, and Transformer concepts before developing the final OCR project.

---

## Future Scope

The current implementation can be extended by:

* Adding Marathi/Devanagari image recognition.
* Implementing Marathi → English translation.
* Supporting more Indian languages.
* Improving sentence-level sentiment analysis.
* Replacing dictionary translation with a neural machine translation model.
* Developing a web or mobile interface.
* Supporting real-time camera input.
* Improving recognition for complex handwriting.

---

## Author

**Sushant Kshirsagar**

B.Tech Computer Science & Engineering
Specialization: Cyber Security

---

## Acknowledgement

This project was developed as part of a Research Internship under the guidance of the internship mentor and faculty members of D Y Patil International University.

---

## License

This project is intended for academic and educational purposes.
