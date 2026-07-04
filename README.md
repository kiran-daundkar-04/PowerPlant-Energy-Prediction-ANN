# PowerPlant Energy Prediction using ANN

*An Artificial Neural Network (ANN) based deep learning system to predict power plant energy output using environmental parameters.*

---

## 📌 Table of Contents

* <a href="#overview">Overview</a>
* <a href="#problem-statement">Problem Statement</a>
* <a href="#dataset">Dataset</a>
* <a href="#tools--technologies">Tools & Technologies</a>
* <a href="#project-structure">Project Structure</a>
* <a href="#methods">Methods</a>
* <a href="#key-insights">Key Insights</a>
* <a href="#modeloutput">Model / Output</a>
* <a href="#how-to-run-this-project">How to Run this Project</a>
* <a href="#results--conclusion">Results & Conclusion</a>
* <a href="#future-work">Future Work</a>
* <a href="#author--contact">Author & Contact</a>

---

<h2 id="overview">Overview</h2>

PowerPlant Energy Prediction using ANN is an end-to-end deep learning project that predicts the electrical energy output of a Combined Cycle Power Plant (CCPP). The model learns the relationship between environmental conditions and power generation using an Artificial Neural Network (ANN) built with **PyTorch**.

This project demonstrates the complete machine learning workflow including data preprocessing, feature scaling, ANN model development, training, evaluation, and prediction.

---

<h2 id="problem-statement">Problem Statement</h2>

Power plants continuously operate under changing environmental conditions, making it difficult to accurately estimate the electrical energy generated.

Traditional prediction methods often:

* Depend on manual analysis
* Struggle to model complex nonlinear relationships
* Produce less accurate predictions under varying operating conditions

The objective of this project is to develop an intelligent deep learning model capable of accurately predicting power plant energy output using historical operational data.

---

<h2 id="dataset">Dataset</h2>

* File: `powerplant_data.csv` *(not included in repository — added in .gitignore)*
* Total records: **9,568**
* Features include:

  * Ambient Temperature (AT)
  * Exhaust Vacuum (V)
  * Ambient Pressure (AP)
  * Relative Humidity (RH)

* Target variable:

  * Electrical Energy Output (PE)

---

<h2 id="tools--technologies">Tools & Technologies</h2>

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* PyTorch
* Jupyter Notebook
* Git & GitHub

---

<h2 id="project-structure">Project Structure</h2>

```text
PowerPlant-Energy-Prediction-ANN/
│
├── PowerPlant_Energy_Prediction_ANN.ipynb   # Complete ANN implementation
├── README.md                               # Project documentation
├── .gitignore                              # Contains dataset exclusion
├── powerplant_data.csv                     # Dataset (ignored using .gitignore)
```

---

<h2 id="methods">Methods</h2>

### **Data Preprocessing**

* Checked for missing values
* Selected input and target variables
* Split dataset into training and testing sets (80:20)

### **Feature Scaling**

* Applied StandardScaler for feature normalization
* Transformed training and testing datasets

### **Deep Learning Model**

Developed an Artificial Neural Network (ANN) using **PyTorch** consisting of:

* Input Layer (4 Features)
* Hidden Layer 1 (6 Neurons + ReLU)
* Hidden Layer 2 (6 Neurons + ReLU)
* Output Layer (1 Neuron)

### **Model Training**

* Loss Function: Mean Squared Error (MSE)
* Optimizer: Adam
* Epochs: 100
* Batch Size: 32
* Saved the best-performing model using validation loss

### **Evaluation Metrics**

* Mean Squared Error (MSE)
* R² Score

---

<h2 id="key-insights">Key Insights</h2>

* Ambient Temperature has a strong negative impact on power output.
* Feature scaling significantly improved ANN convergence.
* Validation loss consistently decreased throughout training.
* The ANN successfully captured nonlinear relationships between environmental variables and electrical energy output.
* The trained model achieved high prediction accuracy with strong generalization performance.

---

<h2 id="modeloutput">Model / Output</h2>

### Model Architecture

* Input Features → 4
* Hidden Layers → 2
* Hidden Units → 6 neurons each
* Activation Function → ReLU
* Optimizer → Adam
* Loss Function → Mean Squared Error (MSE)

### Final Model Performance

* Training MSE → **19.86**
* Testing MSE → **18.25**
* R² Score → **0.9362 (93.62%)**

### Final Output

The trained ANN predicts the electrical energy output (**PE**) of the power plant using:

* Ambient Temperature
* Exhaust Vacuum
* Ambient Pressure
* Relative Humidity

---

<h2 id="how-to-run-this-project">How to Run this Project</h2>

1. Clone the repository:

```bash
git clone https://github.com/your-username/PowerPlant-Energy-Prediction-ANN.git
```

2. Navigate to the project folder:

```bash
cd PowerPlant-Energy-Prediction-ANN
```

3. Install dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn torch
```

4. Add dataset:

* Place `powerplant_data.csv` inside the project folder

5. Launch Jupyter Notebook:

```bash
jupyter notebook
```

6. Open:

```text
PowerPlant_Energy_Prediction_ANN.ipynb
```

---

<h2 id="results--conclusion">Results & Conclusion</h2>

This project successfully demonstrates the application of **Artificial Neural Networks (ANNs)** for power plant energy prediction.

The trained model achieved excellent predictive performance with an **R² Score of 93.62%**, indicating that it effectively learned the relationship between environmental conditions and electrical energy generation.

The developed system can assist in:

* Improving power generation forecasting
* Supporting operational planning
* Optimizing energy management
* Reducing prediction errors in power plant operations

---

<h2 id="future-work">Future Work</h2>

* Experiment with deeper neural network architectures
* Apply Hyperparameter Optimization
* Compare performance with LSTM and Transformer-based models
* Deploy the model using Flask or Streamlit
* Integrate real-time sensor data for live energy prediction

---

<h2 id="author--contact">Author & Contact</h2>

**Kiran Daundkar**  
AI/ML & Data Science Enthusiast

📧 Email: [kirandaundkar.career@gmail.com](mailto:kirandaundkar.career@gmail.com)

🔗 LinkedIn: linkedin.com/in/kirandaundkar04