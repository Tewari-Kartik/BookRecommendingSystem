# 📚 BookRecommendingSystem: Discover Your Next Great Read!

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Flask](https://img.shields.io/badge/Web%20Framework-Flask-black?logo=flask)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Collaborative%20Filtering-orange)
![Render](https://img.shields.io/badge/Deployed%20on-Render-success)

Welcome to the **BookRecommendingSystem**! Tired of endlessly scrolling through book catalogs, unsure of what to read next? This machine learning-powered web application serves as your personal digital librarian, suggesting the perfect books tailored to your reading taste.

By leveraging collaborative filtering and similarity scores, this app finds patterns in reader preferences to recommend books you're almost guaranteed to love.

### 🌐 **[Live Demo: Find your next book here!](https://bookrecommendingsystem.onrender.com/)**

---

## ✨ Features

- **Top Trending Books:** Discover what the reading world is currently obsessed with via our popular books section.
- **Smart Recommendations:** Enter a book you love, and the ML engine will instantly generate a curated list of similar titles.
- **Lightning Fast:** Pre-computed similarity scores ensure you get your recommendations without the wait.
- **Sleek UI:** A clean, intuitive web interface built for a seamless user experience.

---

## 🛠️ Under the Hood (Tech Stack)

* **Data Processing & ML:** Python, Pandas, NumPy, Scikit-Learn (Cosine Similarity)
* **Web Framework:** Flask (`main.py`)
* **Frontend:** HTML/CSS (`templates/`, `static/css/`)
* **Deployment:** Render (configured via `Procfile` and `requirements.txt`)

---

## 📂 Project Structure

Here is a breakdown of the repository's architecture:

```text
📦 BookRecommendingSystem
 ┣ 📂 static/css              # Stylesheets for the web interface
 ┣ 📂 templates               # HTML templates for rendering pages
 ┣ 📜 README.md               # You are here!
 ┣ 📜 books.pkl               # Serialized dataframe containing book metadata
 ┣ 📜 main.py                 # The core Flask application and routing
 ┣ 📜 popular.pkl             # Serialized data for the top trending books
 ┣ 📜 pt.pkl                  # Pivot table mapping users to book ratings
 ┣ 📜 similarity_scores.pkl   # Pre-computed cosine similarity matrix 
 ┣ 📜 Procfile                # Render deployment instructions
 ┗ 📜 requirements.txt        # Python dependencies
