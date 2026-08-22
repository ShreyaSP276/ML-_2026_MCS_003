
# Imbalance Handling Techniques testing and comparision for XRAY images.

## **Dataset details:**
* **NIH CXR-8 dataset**, downsampling to **20%** of the original class size
* **Classes:** No Finding (majority), Infiltration, Cardiomegaly, and Hernia

## **Architecture:**
* **DenseNet-121** pre-trained on **ImageNet**
* Uses a **double linear classification layer**
* **Mixed pooling** is used concatenating both **max and average pooling** for more accurate results

## **Techniques Evaluated:**
1. **Loss level:** Weighted Loss, Focal Loss, LDAM Loss.
2. **Data augmentations:** Image level augmentations, and Feature Level SMOTE comparision
3. **Ensemble and Hybrid model testing:** XGBoost Head

## **Evaluation metrics:**
* Balanced Accuracy, Macro F1, Per class recall, PR AUC, confusion matrix
-> more advanced techniques are required for severely imbalanced classes since standard metrics like accuracy are misleading and biased towards the majority classes

