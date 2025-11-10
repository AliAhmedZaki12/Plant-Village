
## (Plant Disease Classification) 

##  (Overview)

This project implements a **deep learning model** to classify plant leaf images from the **PlantVillage dataset** into multiple disease categories.
Using **Transfer Learning** with **MobileNetV2**, the model achieves high accuracy while remaining efficient and lightweight — suitable for real-world agricultural applications.

---

## (Features)

* **MobileNetV2 Backbone:**
  Pre-trained on ImageNet for strong feature extraction with minimal computational cost.

* **Two-Phase Training:**

  1. Train only the new classifier head.
  2. Fine-tune the entire model with a lower learning rate.

* **Data Augmentation:**
  Rotation, flipping, zooming, and brightness adjustment to improve generalization.

* **Model Evaluation:**
  Includes accuracy metrics, confusion matrix, and classification report.

---

## (Model Architecture)

* **Base Model:** MobileNetV2 (without top layers)
* **Classifier:** Global Average Pooling → Dense (ReLU + Dropout) → Softmax Output
* **Optimizer:** Adam
* **Loss:** Categorical Crossentropy

---

## (Tech Stack)

* **Languages:** Python
* **Frameworks:** TensorFlow / Keras
* **Libraries:** NumPy, Pandas, Matplotlib, Scikit-learn

---

## (Results)

* Achieved **high validation accuracy** after fine-tuning.
* **Minimal overfitting** through dropout and early stopping.
* Strong **generalization** on unseen test images.

---


ه
