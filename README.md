# Traffic Sign Recognition 🚦

## 📌 Project Description

This project focuses on **classifying German traffic signs** using deep learning techniques. We use the **GTSRB (German Traffic Sign Recognition Benchmark)** dataset to train a **Convolutional Neural Network (CNN)** that can recognize and classify various types of traffic signs.

The project demonstrates key concepts in **computer vision** and **multi-class classification** by applying **image preprocessing, CNN modeling, and evaluation**.

---

## 📂 Dataset

The dataset used is **GTSRB - German Traffic Sign Recognition Benchmark**.
You can download it from Kaggle:
👉 [GTSRB Dataset on Kaggle](https://www.kaggle.com/datasets/meowmeowmeowmeowmeow/gtsrb-german-traffic-sign)

After downloading, extract the dataset and place it inside a folder named `data/` in your project directory.

---

## ⚙️ Features & Workflow

1. **Data Preprocessing**

   * Resize images to a fixed size
   * Normalize pixel values (0–1 scaling)
   * Apply **data augmentation** (rotation, flipping, zooming) to improve performance

2. **Model Training**

   * Implement a **custom CNN** model using **TensorFlow/Keras**
   * Compare performance with a **pre-trained model** (e.g., MobileNet)

3. **Evaluation**

   * Measure **accuracy** on test data
   * Plot **confusion matrix** to analyze class-level performance

---

## 🛠 Tools & Libraries

* **Python**
* **TensorFlow / Keras**
* **OpenCV** (for image preprocessing)
* **Matplotlib** (for visualizations)
* **NumPy / Pandas**

---

## 📊 Covered Topics

* Image preprocessing (resizing, normalization)
* **Convolutional Neural Networks (CNNs)** for image classification
* **Multi-class classification** techniques
* Model evaluation (accuracy, confusion matrix)
* **Transfer learning** with pre-trained models

---

## 🚀 Bonus Implementations

* Data augmentation for robustness
* Comparison between:

  * **Custom CNN**
  * **Pre-trained model (MobileNet)**

---

## ▶️ How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/traffic-sign-recognition.git
   cd traffic-sign-recognition
   ```
2. Install required libraries:

   ```bash
   pip install -r requirements.txt
   ```
3. Download and extract the dataset from Kaggle into the `data/` folder.
4. Run the training script:

   ```bash
   python train.py
   ```
5. Evaluate the model:

   ```bash
   python evaluate.py
   ```

---

## 📌 Results

* Achieved **high classification accuracy** on the test set
* Data augmentation and transfer learning improved robustness
* Model successfully distinguishes between multiple traffic sign classes

---

## 📜 License

This project is for **educational purposes** only.


