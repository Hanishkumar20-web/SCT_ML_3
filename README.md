# Cat vs Dog Image Classification using Machine Learning

## 📌 Overview
This project is developed as part of the SkillCraft Technology Machine Learning Internship (Task 03).

The objective is to classify images of cats and dogs using Machine Learning techniques. Images are preprocessed and converted into HOG (Histogram of Oriented Gradients) features, which are then used to train multiple machine learning models.

---

## 🚀 Features
- Image Classification (Cat vs Dog)
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- HOG Feature Extraction
- Model Training & Evaluation
- Hyperparameter Tuning
- Model Comparison
- Model Saving for Future Deployment

---

## 🛠️ Technologies Used
- Python
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Joblib

---

## 📂 Dataset
Dataset Structure:

```text
PetImages/
│
├── Cat/
│   ├── 0.jpg
│   ├── 1.jpg
│   └── ...
│
└── Dog/
    ├── 0.jpg
    ├── 1.jpg
    └── ...
```

---

## 🔄 Machine Learning Pipeline

1. Data Collection
2. Data Cleaning & Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering using HOG
5. Train-Test Split
6. Model Training
   - Support Vector Machine (SVM)
   - Random Forest
   - K-Nearest Neighbors (KNN)
7. Hyperparameter Tuning (Random Forest)
8. Model Evaluation
9. Model Saving

---

## 📊 Model Performance

| Model | Accuracy |
|---------|---------|
| SVM | 63% |
| Random Forest | 72% |
| KNN | 57% |

### Best Model
🏆 Random Forest Classifier

---

## 📸 Project Outputs

### Dataset Distribution
![Dataset Distribution](Dataset%20distribution.png)

### Model Comparison
![Model Comparison](Model%20comparison.png)

### Confusion Matrix
![Confusion Matrix](Confusion%20Matrix.png)

---

## 📈 Hyperparameter Tuning
GridSearchCV was applied to Random Forest to optimize model performance and select the best parameters.

---

## 💾 Saved Model

```python
best_cat_dog_model.pkl
```

The trained model is saved and can be used for future deployment.

---

## 🎯 Conclusion

This project successfully classifies cat and dog images using machine learning techniques and HOG feature extraction.

Among all tested models, Random Forest achieved the highest accuracy and was selected as the final model.

Future improvements may include:
- Deep Learning (CNN)
- Data Augmentation
- Transfer Learning
- Streamlit Deployment

