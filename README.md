
#  ANN Indoor Localization: Depth vs Width Analysis

This repository presents a **research-driven tutorial** on applying **Artificial Neural Networks (ANNs)** to solve the indoor localization problem using WiFi fingerprinting data.

The project focuses on a key deep learning question:

> **Does increasing network depth improve performance, or can it actually hurt it?**

Using the **UJIIndoorLoc dataset**, we empirically compare **Shallow, Medium, and Deep ANN architectures** and analyze their impact on classification performance.

---

##  Key Highlights

*  Real-world dataset with **520 WiFi features**
*  Class imbalance handled using **SMOTE**
*  Comparison of **3 ANN architectures**
*  Deep model shows **training instability**
*  Medium ANN achieves **best efficiency-performance tradeoff**
*  Evaluation using **F1-score, recall, confusion matrix**

--

## Dataset: UJIIndoorLoc

* **Samples:** 19,937
* **Features:** 520 WiFi Access Points (RSSI)
* **Target:** Floor (0–4) → 5-class classification

###  Key Preprocessing Steps

* Replace missing signals (+100) → **−110 dBm**
* Feature scaling using **StandardScaler**
* Apply **SMOTE** to balance training data only

---

## Handling Class Imbalance

The dataset is moderately imbalanced:

* Floor 4 = only **5.53% of data**

We apply **SMOTE (Synthetic Minority Over-sampling Technique)**:

| Stage        | Samples |
| ------------ | ------- |
| Before SMOTE | 13,556  |
| After SMOTE  | 17,160  |

 Important:
SMOTE is applied **only on training data** to avoid data leakage.

---

##  ANN Architectures Compared

| Model       | Layers | Structure                 |
| ----------- | ------ | ------------------------- |
| Shallow ANN | 1      | 64                        |
| Medium ANN  | 3      | 256 → 128 → 64            |
| Deep ANN    | 5      | 512 → 256 → 128 → 64 → 32 |

###  Common Settings

* Activation: **ReLU**
* Output: **Softmax (5 classes)**
* Dropout: **30%**
* Optimizer: **Adam**
* Loss: **Categorical Crossentropy**
* Early Stopping (patience = 5)

---

## Results

| Model       | Accuracy | F1-Score | Epochs |
| ----------- | -------- | -------- | ------ |
| Shallow ANN | 0.993    | 0.993    | 41     |
| Medium ANN  | 0.992    | 0.992    | 13     |
| Deep ANN    | 0.922    | 0.922    | 5*     |

* Best weights restored from **epoch 1** due to instability

---

## 🔍 Key Insights

###  1. Medium Model is Optimal

* Same performance as shallow
* **3× faster training**
* Best balance of depth & efficiency

### 2. Deep Model Fails

* Severe overfitting
* Validation loss increases early
* Early stopping restores initial weights

 **More layers ≠ better performance**

---

## Model Analysis

###  Confusion Matrix

* Shallow & Medium → near perfect classification
* Deep → errors between adjacent floors

###  Per-Floor Recall

* Shallow & Medium: **~1.00 across all floors**
* Deep: Drops to **0.89 on critical floors**

###  Loss Curves

* Medium → stable convergence
* Deep → divergence (overfitting)

---

##  Key Learnings

* High-dimensional data does **not require deep networks**
* Architecture must match dataset size
* SMOTE significantly improves minority class performance
* Per-class metrics are critical in imbalanced problems

---

## Tech Stack

* Python
* TensorFlow / Keras
* Scikit-learn
* Imbalanced-learn (SMOTE)
* NumPy / Pandas / Matplotlib

---

## How to Run

```bash
git clone https://github.com/mh25afc/ANN_IndoorLoc_tutroial.git
cd ANN_IndoorLoc_tutroial
pip install -r requirements.txt
jupyter notebook
```

---

##  Future Improvements

* Try **CNN / Transformer-based models**
* Feature selection to reduce 520 → important subset
* Real-time indoor navigation system
* Deployment using Flask / Streamlit

---

##  Ethical Considerations

Indoor localization systems must ensure:

* User privacy (no tracking without consent)
*  Fair performance across devices
* Transparency in data collection

---

##  Conclusion

This project demonstrates that:

> **Model architecture matters more than model size**

The **Medium ANN (3 layers)** is the best choice:

* Same performance as shallow
* Faster convergence
* Avoids deep model instability
