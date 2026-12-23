# Fruits Freshness Detection and Classification using CNN

## Project overview
This AICW project implements a two-class image classifier using a Convolutional Neural Network (CNN) with TensorFlow/Keras. It predicts whether an input fruit image belongs to **FRESH FRUITS** or **ROTTEN FRUITS**.

## Dataset
The submitted notebook expects a ZIP file named `Fruits_Dataset.zip`. After extraction, the expected folder structure is:

```text
Fruits_Dataset/
└── Fruits_Dataset/
    ├── FRESH FRUITS/
    └── ROTTEN FRUITS/
```

The notebook's recorded run contains 25 images in each class (50 total). It uses an 80:20 training-validation split (40 training images and 10 validation images). The dataset itself is not included in this repository bundle; add it only if you have permission to redistribute it, or provide its original source/download instructions.

## Model
- Input: 128 × 128 RGB images
- Rescaling: pixel values divided by 255
- Conv2D: 32 filters + MaxPooling2D
- Conv2D: 64 filters + MaxPooling2D
- Flatten
- Dense: 128 units, ReLU
- Output: 2 units, Softmax
- Optimizer: Adam
- Loss: sparse categorical cross-entropy
- Epochs: 20
- Batch size: 8

## Recorded results
- Validation accuracy: 80.00%
- Validation loss: approximately 0.4766
- Avocado sample: FRESH FRUITS (99.53% model score)
- Strawberry sample: FRESH FRUITS (99.51% model score)

The validation subset contains only 10 images. These results are preliminary and do not establish reliable real-world performance. Training accuracy reached 100%, so overfitting is a concern.

## Requirements
Install the main libraries with:

```bash
pip install tensorflow numpy matplotlib pillow
```

## Run the project
1. Open the notebook in Google Colab or Jupyter.
2. Upload `Fruits_Dataset.zip` when the notebook expects it.
3. Run the notebook cells in order.
4. Upload a fruit image in the prediction cells to see the predicted class.

## Files
- `Fruits_Freshness_Detection_using_CNN.ipynb` — submitted project notebook
- `Project_Report.docx` — project report

## Limitations
This is an educational prototype. It does not identify fruit species, measure spoilage severity, or determine food safety. Do not use its prediction as a food-safety decision.
