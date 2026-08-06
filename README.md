# 🎓 Personalized Learning Recommendation System

An AI-powered educational recommendation system that analyzes a student's academic performance and automatically suggests personalized learning resources for their weakest subjects. Built using **Machine Learning (Random Forest)**, **Python**, **Scikit-learn**, **Google Colab**, and **Gradio**, this project helps students focus on areas that need improvement through intelligent, data-driven recommendations.



## Project Overview

The **Personalized Learning Recommendation System** is a Machine Learning project that recommends learning resources based on a student's academic performance. The system analyzes subject scores, attendance, study hours, and assignment completion to identify the student's weakest subject and provide personalized learning recommendations.

This project is developed using **Python**, **Scikit-learn**, **Google Colab**, and **Gradio**, making it suitable for beginners and college mini-projects.

---

# Problem Statement

Students often struggle to identify the best learning resources for subjects in which they are weak. This project automates that process by using Machine Learning to recommend personalized learning materials.

---
### ✨ Key Features

* 📊 Predicts the student's weakest subject
* 🤖 Uses a Random Forest machine learning model
* 📚 Recommends personalized learning resources
* 📈 Considers attendance, study hours, and assignment completion
* 🌐 Interactive Gradio web interface
* 💾 Saves the trained model using Joblib
* ☁️ Fully compatible with Google Colab
* 🚀 GitHub-ready project structure
 

# Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Joblib
* Gradio

---

# Project Workflow

```
Student Dataset
        │
        ▼
Load Dataset
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Train-Test Split
        │
        ▼
Random Forest Classifier
        │
        ▼
Model Evaluation
        │
        ▼
Save Model (.pkl)
        │
        ▼
Gradio Interface
        │
        ▼
Learning Recommendation
```

---

# Dataset Features

| Feature               | Description                     |
| --------------------- | ------------------------------- |
| Math_Score            | Mathematics marks               |
| Science_Score         | Science marks                   |
| English_Score         | English marks                   |
| Programming_Score     | Programming marks               |
| Attendance            | Attendance percentage           |
| Study_Hours           | Daily study hours               |
| Assignments_Completed | Number of completed assignments |

### Target Variable

**Recommendation**

Possible output classes:

* Mathematics
* Science
* English
* Programming
* General Revision

---

# Machine Learning Algorithm

The project uses the **Random Forest Classifier** because it:

* Produces high accuracy
* Handles multiple input features
* Reduces overfitting
* Works well on educational datasets
* Is easy to interpret

---

# Evaluation Metrics

The trained model is evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

# Learning Resource Recommendations

| Weak Subject     | Recommended Resources                |
| ---------------- | ------------------------------------ |
| Mathematics      | Khan Academy, NPTEL Mathematics      |
| Science          | Khan Academy Science, Physics Wallah |
| English          | BBC Learning English, Grammarly      |
| Programming      | freeCodeCamp, W3Schools              |
| General Revision | Mock Tests, Weekly Revision Plan     |

---

# Sample Input

```
Mathematics Score : 38

Science Score : 72

English Score : 84

Programming Score : 65

Attendance : 70%

Study Hours : 1.5

Assignments Completed : 4
```

---

# Sample Output

```
Weak Subject:
Mathematics

Recommended Category:
Mathematics

Recommended Learning Resources

• Khan Academy – Algebra

• NPTEL Mathematics

• Practice Algebra Questions

• Revise Important Formulae

• Previous Year Question Papers
```

---

# Project Folder Structure

```
Personalized-Learning-Recommendation/

│── student_learning_dataset.csv
│── recommendation_model.pkl
│── model_features.pkl
│── Personalized_Learning_Recommendation.ipynb
│── app.py
│── requirements.txt
│── README.md
```

---

# Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Personalized-Learning-Recommendation.git
```

Move into the project folder:

```bash
cd Personalized-Learning-Recommendation
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

---

# Google Colab

1. Upload the notebook.
2. Upload the dataset.
3. Run all cells.
4. Train the model.
5. Launch the Gradio interface.

---

# Future Improvements

* Student login system
* Recommendation history
* Personalized learning dashboard
* Deep Learning-based recommendations
* Integration with online learning platforms
* Progress tracking
* AI chatbot for learning assistance
* Performance analytics

---

# Expected Output

* Predicts the student's weakest subject.
* Provides personalized learning resources.
* Generates useful study suggestions.
* Displays recommendations through a user-friendly Gradio interface.

---

# Project Highlights

* End-to-end Machine Learning project
* Google Colab compatible
* Random Forest Classifier
* Personalized recommendations
* Gradio deployment
* Beginner-friendly implementation
* GitHub-ready project structure

---

# Author

**Hemanth Kumar M B**

Data Science & Machine Learning Project

---

# License

This project is intended for educational and learning purposes.
