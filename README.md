# 🇮🇳 Migrant Pulse: Real-Time Urban Migration Tracker
### 🏆 Submission for Aadhaar Data-Driven Innovation Hackathon 2026

---

## 💡 The "Why" Behind This Project
India is on the move. Every day, thousands of people migrate from villages to cities in search of better opportunities. However, our primary data source—the Census—is collected only once every 10 years. This creates a massive **"Data Blindspot."** City planners and government officials often don't realize a district is overcrowding until water runs out or hospitals are overwhelmed.

**We asked a simple question:** *Can we use Aadhaar activity to see migration happening in real-time?*

**Migrant Pulse** is our answer. It transforms standard administrative data into a live dashboard for urbanization, helping the government prepare for the future, not just react to the past.

---

## 🧠 How It Works
We analyzed the relationship between **New Enrolments** (mostly births/children) and **Demographic Updates** (often adults changing addresses). 

Our hypothesis is simple:
*   **High Enrolments + Low Updates** = A stable, growing family population (Source District).
*   **High Updates + Low Enrolments** = A sudden influx of adults (Migration Hub).

We fed this data into an **Unsupervised Machine Learning model (K-Means Clustering)** to let the data speak for itself. The model automatically segments India's districts into three categories: "Source Regions," "Stable Zones," and "High-Stress Migration Hubs."

---

## 🚀 Key Features

### 🔍 1. The Migration Proxy Ratio (MPR)
We engineered a custom metric that acts as a "speedometer" for population flux. It instantly highlights districts where update velocity outpaces natural growth.

### 🤖 2. AI-Driven Segmentation
No manual guessing. We use **K-Means Clustering** to mathematically group districts based on their behavioral patterns. This helps identify not just the obvious metros (like Mumbai), but the *emerging* Tier-2 cities that are quietly becoming hubs.

### 🔮 3. Future Forecasting
Why wait for a crisis? Our system includes a **Predictive Forecasting** module that projects migration trends 3-4 months into the future. This gives the administration a head start to allocate resources.

### 🗺️ 4. 3D Visualization
We moved beyond flat charts. Our 3D clustering visualization reveals the depth of the divide between "Source" and "Destination" districts, making the data easy to interpret for non-technical policymakers.

---

## 🛠️ Tech Stack
*   **Core Logic:** Python 3.x
*   **Data Manipulation:** Pandas & NumPy
*   **Machine Learning:** Scikit-Learn (K-Means, StandardScaler)
*   **Visualization:** Matplotlib & Seaborn
*   **Data Source:** UIDAI Enrolment & Update Data (OGD Platform)

---

## 📊 Impact & Real-World Application
This isn't just a data exercise; it has real-world implications:
1.  **One Nation, One Ration Card (ONORC):** Helps the Food Supply Department route grain stocks to migration hubs *before* shortages occur.
2.  **Urban Planning:** Alerting municipal corporations to upgrade water and sewage infrastructure in rapidly growing Tier-2 cities.
3.  **Aadhaar Services:** Optimizing where to place "Update Centers" (in cities) versus "Enrolment Camps" (in villages).

---

## 📂 How to Run the Analysis
1.  Clone this repository.
2.  Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn`
3.  Run the script: `python migrant_pulse.py`
4.  *Note: If no dataset is provided, the script runs in "Demo Mode" using simulated data based on real-world trends.*

---

**Team:** [sigma solvers]  
**Hackathon Theme:** Data-Driven Innovation
