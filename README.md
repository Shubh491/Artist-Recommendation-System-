# 🎵 Music Recommendation System

A simple **Content-Based Music Recommendation System** built using **Python**, **Pandas**, and **Scikit-Learn** that recommends similar artists and songs based on user input using **Cosine Similarity**.

---

## 📌 Features

* Load artist/song data from CSV file
* Preprocess music data using one-hot encoding
* Recommend similar artists based on:

  * Genre
  * Popularity
* Fast recommendation using cosine similarity
* HTML formatted output for frontend integration

---

## 🛠 Tech Stack

* Python 3.x
* Pandas
* NumPy
* Scikit-Learn

---

## 📂 Project Structure

```bash
Music-Recommendation-System/
│
├── recommendation.py
├── latest_db.music.csv
├── requirements.txt
└── README.md
```

---

## 📊 Dataset Format

The CSV file should contain the following columns:

```csv
name,genre,popularity,song
Arijit Singh,Bollywood,95,Tum Hi Ho
KK,Bollywood,90,Zara Sa
Taylor Swift,Pop,98,Lover
Ed Sheeran,Pop,96,Perfect
```

### Column Description

| Column     | Description      |
| ---------- | ---------------- |
| name       | Artist Name      |
| genre      | Music Genre      |
| popularity | Popularity Score |
| song       | Popular Song     |

---

## ⚙️ Installation

### Clone Repository

```bash
git clone <repository-url>
cd Music-Recommendation-System
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

Or manually:

```bash
pip install pandas numpy scikit-learn
```

---

## ▶️ Usage

### Import Function

```python
from recommendation import out
```

### Get Recommendations

```python
result = out("Arijit Singh")
print(result)
```

---

## 🧠 How It Works

### Step 1: Load Dataset

The system loads artist data from CSV.

```python
df = pd.read_csv(CSV_FILE)
```

---

### Step 2: Normalize Artist Names

Converts artist names into title case for consistent matching.

Example:

* arijit singh → Arijit Singh

---

### Step 3: Data Preprocessing

Genre column is converted into numerical features using **One-Hot Encoding**.

Example:

| Artist       | Bollywood | Pop |
| ------------ | --------- | --- |
| Arijit Singh | 1         | 0   |
| Taylor Swift | 0         | 1   |

---

### Step 4: Feature Engineering

Recommendation is based on:

* Genre
* Popularity

---

### Step 5: Similarity Calculation

Cosine similarity is used to calculate similarity between artists.

Formula:

```text
Similarity = cosine(user_features, artist_features)
```

Higher score = More similar artist.

---

## 📌 Example Output

```html
Artist: Arijit Singh
Popularity: 95
Song: Tum Hi Ho
```

---

## 🚀 Future Improvements

Current recommendation is based only on:

* Genre
* Popularity

Future upgrades:

* Mood-based recommendations
* Language-based filtering
* Tempo / BPM analysis
* Audio feature extraction
* Hybrid recommendation engine
* Collaborative filtering
* Deep learning recommendation models

---

## 🔥 Potential Advanced Features

* Web frontend using Flask
* User authentication
* Playlist recommendation
* Spotify API integration
* Real-time music suggestions

---

## 📈 Applications

* Music Streaming Apps
* Playlist Generators
* Personalized Song Suggestion Systems
* Smart Music Assistants

---

## 👨‍💻 Author

Developed as a Machine Learning recommendation system project for learning:

* Data Processing
* Feature Engineering
* Recommendation Systems
* Similarity Algorithms

---
