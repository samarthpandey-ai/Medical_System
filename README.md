<div align="center">
  <img src="https://cdn-icons-png.flaticon.com/512/2966/2966327.png" width="100" height="100" alt="Medical Logo">
  
  <h1>Symptom-Based Disease Prediction</h1>
  
  <p><b>A Flask-based Machine Learning deployment project for educational medical informatics.</b></p>

  <p>
    <img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
    <img src="https://img.shields.io/badge/Flask-v2.0+-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
    <img src="https://img.shields.io/badge/Scikit--Learn-Latest-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" alt="Sklearn">
    <img src="https://img.shields.io/badge/License-Educational-green?style=flat-square" alt="License">
  </p>

  <h4>
    <a href="#overview">Overview</a> | 
    <a href="#features">Features</a> | 
    <a href="#demo">Getting Started</a> | 
    <a href="#structure">Structure</a>
  </h4>
</div>

<hr />

<section id="disclaimer">
  <div align="center" style="background-color: #fff3cd; padding: 15px; border-radius: 10px; border: 1px solid #ffeeba;">
    <h3 style="color: #856404; margin-top: 0;">⚠️ Medical Disclaimer</h3>
    <p style="color: #856404;">
      This project is strictly for <b>educational purposes</b>. It is not intended for clinical use, diagnosis, or real-world medical decision-making. The predictions are based on a static dataset and do not substitute professional medical advice.
    </p>
  </div>
</section>

<h2 id="overview">📌 Overview</h2>
<p>
  This repository demonstrates an end-to-end Machine Learning workflow. By selecting specific symptoms, the system utilizes a trained model to predict potential diseases and provides supplementary information such as descriptions, precautions, and recommended lifestyle adjustments.
</p>



<h2 id="features">🚀 Key Features</h2>
<ul>
  <li><b>Symptom Analysis:</b> Predicts potential diseases from a predefined list of symptoms.</li>
  <li><b>Health Insights:</b> Automated retrieval of precautions, medications, and diet plans.</li>
  <li><b>Interactive UI:</b> Built with Bootstrap for a responsive, user-friendly experience.</li>
  <li><b>ML Integration:</b> Demonstrates how to bridge a Jupyter Notebook model with a Flask backend.</li>
</ul>

<h2 id="tech-stack">🛠️ Tech Stack</h2>
<table width="100%">
  <tr>
    <td width="50%"><b>Backend:</b> Python (Flask)</td>
    <td width="50%"><b>Data Science:</b> Pandas, NumPy, Scikit-learn</td>
  </tr>
  <tr>
    <td><b>Frontend:</b> HTML5, CSS3, Bootstrap 5</td>
    <td><b>Development:</b> Jupyter Notebooks</td>
  </tr>
</table>

<h2 id="structure">📂 Project Structure</h2>
<pre>
Medical_System/
├── main.py                # Flask Server & Route Logic
├── description.csv        # Disease knowledge base
├── Medicine System.ipynb  # Model training & EDA
├── templates/             # HTML Frontend
│   ├── index.html         # Prediction Dashboard
│   ├── about.html         # Project details
│   └── ... 
└── static/                # CSS & Images
</pre>

<h2 id="demo">💻 Getting Started</h2>

<h3>1. Clone the Repository</h3>
<pre><code>git clone https://github.com/your-username/your-repo-name.git
cd Medical_System</code></pre>

<h3>2. Setup Environment</h3>
<pre><code>python -m venv venv
# Windows
venv\Scripts\activate
# Mac/Linux
source venv/bin/activate
pip install flask pandas numpy scikit-learn</code></pre>

<h3>3. Run the App</h3>
<pre><code>python main.py</code></pre>
<p>Navigate to <code>http://127.0.0.1:5000</code> in your web browser.</p>

<h2 id="limitations">🛑 Known Limitations</h2>
<ul>
  <li><b>Static Dataset:</b> The model only knows diseases present in the training CSV.</li>
  <li><b>No Uncertainty:</b> It predicts the single most likely class without a confidence interval.</li>
  <li><b>Basic Encoding:</b> Uses simple one-hot encoding for symptom inputs.</li>
</ul>

<h2 id="license">📜 License</h2>
<p>
  Distributed under the Educational Purpose License. See <code>LICENSE</code> for more information. Use this project to learn, experiment, and build your portfolio!
</p>

<hr />

<div align="center">
  <p>Developed with passion for Machine Learning & Web Dev 🚀</p>
</div>