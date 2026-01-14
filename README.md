<h1>Symptom-Based Disease Prediction Web App (Flask + ML)</h1>

<h2>Overview</h2>
<p>
This repository contains a <b>learning-focused machine learning deployment project</b> built using Flask.
The application predicts a possible disease based on user-selected symptoms and displays predefined
medical information such as descriptions, precautions, medications, diet, and workout suggestions.
</p>

<p>
This project exists strictly for <b>educational purposes</b> to demonstrate:
</p>
<ul>
  <li>Basic machine learning workflow</li>
  <li>Flask-based web deployment</li>
  <li>End-to-end ML demo integration</li>
</ul>

<p><b>This is not a medical system.</b></p>

<hr>

<h2>Project Scope Disclaimer</h2>
<p>
<strong>Important:</strong> This project is <b>NOT</b> intended for:
</p>
<ul>
  <li>Clinical usage</li>
  <li>Medical diagnosis</li>
  <li>Real-world healthcare decision-making</li>
</ul>

<p>
Predictions are generated using a simple supervised learning model trained on a limited dataset
and must not be treated as medical advice.
</p>

<hr>

<h2>Features</h2>
<ul>
  <li>Symptom-based disease prediction</li>
  <li>Flask web interface</li>
  <li>Disease description display</li>
  <li>Precaution recommendations</li>
  <li>Medication information</li>
  <li>Diet and workout suggestions</li>
  <li>Static informational pages (About, Blog, Contact, Developer)</li>
</ul>

<hr>

<h2>Tech Stack</h2>
<ul>
  <li>Python</li>
  <li>Flask</li>
  <li>Scikit-learn</li>
  <li>Pandas</li>
  <li>NumPy</li>
  <li>HTML & Bootstrap</li>
</ul>

<hr>

<h2>Project Structure</h2>
<pre>
Medical_System/
│
├── main.py
├── description.csv
├── Medicine Recommendation System.ipynb
│
├── templates/
│   ├── about.html
│   ├── blog.html
│   ├── contact.html
│   └── developer.html
│
├── README.md
├── .gitignore
</pre>

<hr>

<h2>Machine Learning Details</h2>
<ul>
  <li><b>Model type:</b> Classical supervised learning model</li>
  <li><b>Input:</b> One-hot encoded symptom vectors</li>
  <li><b>Output:</b> Single disease label</li>
  <li><b>Training:</b> Offline, static dataset</li>
</ul>

<p><b>What the model does:</b></p>
<ul>
  <li>Maps symptom combinations to a disease present in the dataset</li>
</ul>

<p><b>What the model does NOT do:</b></p>
<ul>
  <li>Handle uncertainty</li>
  <li>Rank multiple diagnoses</li>
  <li>Learn from user input</li>
  <li>Perform clinical reasoning</li>
</ul>

<hr>

<h2>Limitations</h2>
<ul>
  <li>Uses a simple ML model with limited predictive capability</li>
  <li>Small and static dataset</li>
  <li>No evaluation metrics included</li>
  <li>No clinical or medical validation</li>
  <li>No handling of ambiguous or incomplete symptoms</li>
  <li>No real personalization despite the project name</li>
</ul>

<p>
These limitations are acknowledged and intentional due to the learning-focused nature of the project.
</p>

<hr>

<h2>How to Run Locally</h2>

<h3>1. Clone the repository</h3>
<pre>
git clone &lt;repo-url&gt;
cd Medical_System
</pre>

<h3>2. Create a virtual environment</h3>
<pre>
python3 -m venv venv
source venv/bin/activate
</pre>

<h3>3. Install dependencies</h3>
<pre>
pip install flask pandas numpy scikit-learn
</pre>

<h3>4. Run the application</h3>
<pre>
python3 main.py
</pre>

<h3>5. Open in browser</h3>
<pre>
http://127.0.0.1:5000
</pre>

<hr>

<h2>Why This Repository Exists</h2>
<p>
This repository documents early-stage experimentation with machine learning deployment and Flask-based
web applications. It represents a learning milestone, not a production-ready system.
</p>

<hr>

<h2>License</h2>
<p>
This project is provided for educational and learning purposes only.
Use, modification, and experimentation are allowed with proper attribution.
</p>

<hr>

<h2>Final Note</h2>
<p>
This project should be evaluated strictly as a <b>learning project</b>.
It is not a capstone, not research, and not a medical product.
</p>
