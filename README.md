# 🌍 Syllable Transliteration System

A web-based multilingual syllable transliteration application that allows users to search English words and view their syllable segmentation and corresponding language outputs.

## 📌 Project Overview

The **Syllable Transliteration System** is designed to demonstrate syllable-based word processing and multilingual language mapping. Users can enter an English word, and the application searches the predefined dataset to retrieve its syllable breakdown and corresponding outputs in Hindi, Latin, Greek, Marathi, and French.

The system uses a Flask backend to process requests and a React frontend to provide a simple and interactive user interface.

## ✨ Features

- **Word Search:** Search for English words available in the predefined dataset.
- **Syllable Segmentation:** Displays the syllable breakdown of the entered word.
- **Syllable Counting:** Shows the total number of syllables.
- **Multilingual Output:** Provides corresponding outputs in five languages.
- **Dataset-Based Processing:** Retrieves results from a structured JSON dataset.
- **Input Validation:** Handles empty inputs and invalid word searches.
- **Interactive Interface:** Simple and user-friendly React frontend.

## 🌐 Supported Languages

| Language | Output |
|---|---|
| English | Syllable breakdown |
| Hindi | Devanagari script |
| Latin | Latin language output |
| Greek | Greek language output |
| Marathi | Devanagari script |
| French | French language output |

## 🛠️ Technologies Used

**Frontend**
- React.js
- JavaScript
- HTML
- CSS

**Backend**
- Python
- Flask
- Flask-CORS

**Dataset**
- JSON (JavaScript Object Notation)

## 📂 Project Structure

```text
syllable-transliteration/
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   └── transliteration_data.json
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   │
│   ├── src/
│   │   ├── App.js
│   │   └── index.js
│   │
│   └── package.json
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

Navigate into the project directory:

```bash
cd syllable-transliteration
```

### 2. Setup the Backend

Open a terminal and execute:

```bash
cd backend
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Start the Flask server:

```bash
python app.py
```

Backend server:

```text
http://127.0.0.1:5000
```

### 3. Setup the Frontend

Open a second terminal:

```bash
cd frontend
```

Install the dependencies:

```bash
npm install
```

Start the React application:

```bash
npm start
```

Frontend application:

```text
http://localhost:3000
```

**Note:** Both the Flask backend and React frontend must run simultaneously.

## 🔍 How It Works

1. The user enters an English word into the React application.
2. The frontend sends the word to the Flask backend.
3. The backend searches for the word in the JSON dataset.
4. If the word exists, its syllable breakdown and language outputs are retrieved.
5. The results are displayed on the frontend.
6. If the word is unavailable, the application displays a word-not-found message.

## 🧪 Example

**Input:**

```text
phone
```

**Output:**

| Parameter | Result |
|---|---|
| English Word | phone |
| Syllables | phone |
| Syllable Count | 1 |
| Hindi | फोन |
| Latin | phone |
| Greek | τηλέφωνο |
| Marathi | फोन |
| French | téléphone |

## 🎯 Project Objectives

- To explore syllable-based word processing.
- To implement multilingual word mapping using a structured dataset.
- To develop a frontend and backend integrated web application.
- To demonstrate the use of Python Flask APIs and React.
- To provide a simple platform for multilingual word exploration.

## 🔮 Future Enhancements

- Expand the multilingual dataset.
- Support additional languages.
- Implement advanced syllable segmentation techniques.
- Improve transliteration accuracy.
- Introduce audio pronunciation support.
- Develop a more advanced language-processing interface.
