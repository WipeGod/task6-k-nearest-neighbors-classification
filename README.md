# K-Nearest Neighbors (KNN) Classification - Iris Dataset

##  Overview
This project implements the **K-Nearest Neighbors (KNN)** classification algorithm using the **Iris dataset**.  
The goal is to classify iris flowers into three species (`Iris-setosa`, `Iris-versicolor`, `Iris-virginica`) based on their features.

The code:
- Reads data from `Iris.csv`
- Normalizes features
- Tests different values of **K** to find the best one
- Evaluates model performance using **accuracy** and **confusion matrix**
- Visualizes decision boundaries (for first 2 features)

---

##  Dataset
**File:** `Iris.csv`  
**Columns:**
- **Id** (removed during processing)
- **SepalLengthCm**
- **SepalWidthCm**
- **PetalLengthCm**
- **PetalWidthCm**
- **Species** (Target)

---

##  Steps Implemented
1. **Import Libraries**  
   Pandas, NumPy, Matplotlib, Scikit-learn

2. **Load Dataset**  
   Read `Iris.csv` into a Pandas DataFrame

3. **Preprocessing**  
   - Dropped the `Id` column
   - Normalized feature columns using `StandardScaler`

4. **Split Data**  
   - 80% Training  
   - 20% Testing

5. **Train KNN Model**  
   - Tested **K** from 1 to 20
   - Selected **K** with highest accuracy

6. **Evaluation**  
   - Accuracy Score
   - Confusion Matrix

7. **Visualization**  
   - Accuracy vs. K plot
   - Decision boundary plot for first two features

---

##  Results
- **Best K Value:** - 2
- **Accuracy:** - 100%

---



