# Maize Leaf Disease Classification

Deep learning image classification of maize (corn) leaf diseases and nutrient deficiencies using the **Bangladesh Maize Leaf Disease Dataset**.

## Dataset

Field images of maize leaves from Bangladesh, covering diseases, pest damage and nutrient deficiencies, including:

- Healthy leaf
- Curvularia leaf spot, Phaeosphaeria leaf spot, Downy mildew, Goss's wilt
- Fall armyworm symptoms
- Phosphorus deficiency, Potassium deficiency
- Mixed symptoms

The classes are highly imbalanced (from under 10 to several hundred images per class), so the notebook analyses the class distribution and builds a balanced training set.

The dataset is not included in this repository. Attach it from Kaggle or download it from its original source.

## Workflow

1. Dataset exploration: images per label and class-imbalance analysis
2. Class balancing and data-integrity checks (corrupted or unreadable images)
3. Input pipeline in TensorFlow (224x224 images, batch size 32, fixed seed 42)
4. Model training and evaluation

## Tech stack

Python · TensorFlow / Keras · NumPy · Pandas · OpenCV · Matplotlib

## How to run

Open `maize_leaf_disease_classification.ipynb` on Kaggle (GPU recommended), attach the Bangladesh Maize Leaf Disease Dataset, and run the cells in order.

## Author

**Muhammad Tasib Ahasan**, CS graduate, BRAC University  
[LinkedIn](https://www.linkedin.com/in/muhammad-tasib-ahasan-0b1b1121b) · [Kaggle](https://www.kaggle.com/muhammadtasibahasan)
