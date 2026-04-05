

# 📄 Resume Ranker using Machine Learning & NLP

## 📌 Overview

This project is an **AI-powered Resume Ranking System** that uses **Machine Learning (ML)** and **Natural Language Processing (NLP)** to automatically evaluate and rank resumes based on their relevance to a given job description.

It helps recruiters save time by filtering and prioritizing the most suitable candidates efficiently.

---

## 🚀 Features

* 📑 Resume parsing and text extraction
* 🧠 NLP-based text processing
* 🔍 Keyword matching with job descriptions
* 📊 Resume ranking based on similarity score
* ⚡ Fast and automated candidate screening
* 💾 Scalable and reusable ML pipeline

---

## 📂 Project Structure

```
Resume_ranker/
│
├── resumes/                     # Folder containing resumes (PDF/Text)
├── job_description.txt          # Input job description
├── resume_ranker.ipynb          # Main ML + NLP notebook
├── model.pkl                    # Saved model (if applicable)
├── requirements.txt             # Dependencies
├── Capture.jpg                  # Output screenshot
├── Outcome.mp4                  # Demo video
└── README.md                    # Project documentation
```

---

## 🧠 Key Concepts Used

* Natural Language Processing (NLP)
* Text Vectorization (TF-IDF / CountVectorizer)
* Cosine Similarity
* Feature Extraction
* Machine Learning Pipeline

---

## ⚙️ Technologies Used

* 🐍 Python
* 📦 NumPy, Pandas
* 🧠 Scikit-learn
* 📄 NLTK / spaCy
* 📊 Matplotlib (optional visualization)

---

## 🔬 Workflow

1. **Resume Collection**

   * Gather resumes in PDF/Text format

2. **Text Extraction**

   * Extract text from resumes

3. **Preprocessing**

   * Lowercasing, removing stopwords, tokenization

4. **Feature Engineering**

   * Convert text into numerical vectors (TF-IDF)

5. **Similarity Calculation**

   * Compare resumes with job description using cosine similarity

6. **Ranking**

   * Rank resumes based on similarity score

---

## 📈 Results

* Automatically ranked resumes based on relevance
* Improved efficiency of candidate screening
* Reduced manual effort in hiring process

---

## ▶️ How to Run

### 🔧 Step 1: Clone Repository

```
git clone https://github.com/your-username/resume-ranker.git
cd resume-ranker
```

### ▶️ Step 2: Run the Project

```
python app.py
```

---

## 📸 Output

* 🖼️ Check `Capture.jpg` for results
* 🎥 Watch `Outcome.mp4` for demo

---

## 📌 Future Improvements

* 🌐 Deploy as a web app (Flask / Streamlit)
* 📊 Add visualization of ranking scores
* 🤖 Use advanced NLP models (BERT, Transformers)
* 📄 Support multiple job descriptions

---

## 📄 Use Cases

* 🏢 HR Recruitment Automation
* 🎓 Internship Screening
* 💼 Job Portals
* 🤖 AI-based Hiring Systems

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork this repository and submit a pull request.

---

## 📧 Contact

For any queries or collaboration, feel free to reach out!


✨ *This project demonstrates how Machine Learning and NLP can transform traditional hiring processes into intelligent, automated systems.*
