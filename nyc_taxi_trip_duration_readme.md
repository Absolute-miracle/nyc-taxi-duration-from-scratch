# 🚕 NYC Taxi Trip Duration Predictor (Built From Scratch)

A Machine Learning project that predicts how long a taxi ride in New York City will take—**built entirely from scratch using pure math and NumPy**, without relying on pre-built machine learning libraries like Scikit-Learn.

---

## 💡 What Does This Project Do? (In Plain English)

Imagine you hail a taxi in New York City. Before the car even moves, you want to know: **"How many minutes will this ride take?"**

Using real historical data from **1.45 million taxi trips**, this project analyzes where the trip starts, where it ends, and what time of day/week it is, then predicts the exact travel time. 

### Why is this impressive?
Instead of using a "black-box" tool to do the heavy lifting, I cleaned the messy real-world data, engineered smart geographical and time-based clues, and coded the mathematical prediction engine myself.

---

## 🧹 Step 1: Cleaning Messy Real-World Data

Real-world data is full of glitches. Before teaching the computer anything, I had to act as a detective and filter out impossible records:

* **Impossible Trip Times:** The raw data contained trips lasting **1 second** and others lasting **40 days**. I filtered the data to keep realistic rides between **1 minute and 2 hours**.
* **GPS Glitches:** Some taxi GPS sensors bugged out and recorded pickups in the ocean or even across the Atlantic (near London!). I restricted the map coordinates strictly to the New York City area.
* **Preventing "Cheating" (Data Leakage):** The dataset included the exact drop-off time. In real life, you don't know when a trip ends before it starts—so I removed it to ensure the model makes honest predictions.

---

## 🧠 Step 2: Teaching the Model to Understand Time & Space

Raw numbers like latitude, longitude, and timestamps don't mean much to a basic math formula. I transformed them into meaningful real-world insights:

1. **Real-World Distance (Haversine Formula):** Converted raw GPS coordinates into the actual straight-line distance (in kilometers) between the pickup and drop-off points, accounting for the curvature of the Earth.
2. **Understanding Clocks & Calendars (Cyclical Encoding):** To a computer, `11:00 PM` (23) and `12:00 AM` (0) look far apart, even though they are only 1 hour apart. Using trigonometry (`sin` and `cos`), I taught the model that time repeats in a smooth circle (hours of the day, days of the week, and months of the year).
3. **Balancing the Scale:** Applied a logarithmic transformation (`log1p`) to trip durations so that unusually long traffic jams wouldn't distort the model's learning.

---

## ⚙️ Step 3: The Math Engine (No ML Libraries Used)

* **Algorithm:** Multiple Linear Regression solved analytically using the **Normal Equation** ($\theta = (X^T X)^{-1} X^T y$ via Moore-Penrose pseudoinverse for numerical stability).
* **Tech Stack:** `Python`, `NumPy`, `Pandas`, `Matplotlib`.
* **Performance:** Achieved a training **RMSLE (Root Mean Squared Logarithmic Error) of `0.5185`**.

---

## 📊 Visual Insights

*(Tip: Export the two charts from your notebook and upload them to an `images/` folder in your repository to display them here!)*

* **Trip Duration Distribution:** Shows how transforming the raw skewed trip times into a logarithmic scale creates a clean, predictable bell curve.
* **NYC Pickup & Drop-off Map:** A scatter plot of GPS coordinates that naturally draws the exact street map of Manhattan and surrounding NYC boroughs.

---

## 🚀 How to Run This Project

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Absolute-miracle/nyc-taxi-trip-duration.git
   cd nyc-taxi-trip-duration
   ```
2. **Install the required libraries:**
   ```bash
   pip install numpy pandas matplotlib jupyter
   ```
3. **Download the dataset:**
   Get `train.csv` and `test.csv` from the [Kaggle NYC Taxi Trip Duration Competition](https://www.kaggle.com/c/nyc-taxi-trip-duration/data) and place them in the project folder.
4. **Run the Notebook:**
   Open the `.ipynb` file in Jupyter Notebook or VS Code and run all cells to generate `submission.csv`.

---

## 👤 Author

**Ahmed Shaban**  
CS Student & ML Developer | Python, Data Analysis & Building ML from Scratch  
[GitHub Profile](https://github.com/Absolute-miracle)