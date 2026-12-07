# 🐍 Python Basics: One Notebook a Day
 
A beginner-friendly collection of **daily Jupyter notebooks** that teach the fundamentals of Python step by step. Each notebook focuses on a small set of topics, explains them with short examples, and ends with hands-on exercises so you can practise right away.
 
![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)
 
---
 
## 📖 About
 
Learning to code works best in small, consistent steps. This repository follows a simple idea:
 
> **One day = one notebook = one concept cluster.**
 
Every notebook is:
 
- **Self-contained:** no setup beyond Python and Jupyter
- **Runnable top to bottom:** no `input()` calls blocking the cells
- **Practice-oriented:** each section ends with a *Try it yourself* exercise
- **Presentation-friendly:** clear headings and short cells make it easy to teach from in a workshop or class
 
## 👥 Who is this for?
 
- Absolute beginners starting Python from scratch
- Students who want a quick revision before exams or interviews
- Teachers, mentors, and club leads who need ready-made material for a Python session
 
---
 
## 📁 Repository Structure
 
```
.
├── notebooks/
│   ├── day-01-control-flow-and-lists.ipynb
│   ├── day-02-....ipynb
│   └── ...
├── requirements.txt
├── LICENSE
└── README.md
```
 
---
 
## 🚀 Getting Started
 
### Option 1: Run on your own machine
 
**1. Clone the repository**
 
```bash
git clone https://github.com/TheRoyBar/<repo-name>.git
cd <repo-name>
```
 
**2. (Recommended) Create a virtual environment**
 
```bash
# macOS / Linux
python3 -m venv venv
source venv/bin/activate
 
# Windows
python -m venv venv
venv\Scripts\activate
```
 
**3. Install Jupyter**
 
```bash
pip install notebook
```
 
**4. Launch**
 
```bash
jupyter notebook
```
 
Then open the `notebooks/` folder and pick a day.
 
### Option 2: Run in the browser, no installation
 
Open any notebook in Google Colab by replacing the placeholders in this link:
 
```
https://colab.research.google.com/github/TheRoyBar/<repo-name>/blob/main/notebooks/day-01-control-flow-and-lists.ipynb
```
 
Or add a badge to the table above:
 
```markdown
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TheRoyBar/<repo-name>/blob/main/notebooks/day-01-control-flow-and-lists.ipynb)
```
 
---
 
## 🧭 How to Use These Notebooks
 
1. **Read the markdown cell** to understand the idea.
2. **Run the code cell** with `Shift + Enter` and look at the output.
3. **Change something**, such as a value, a condition, or a range, and run it again.
4. **Attempt the exercise** at the end of each section *before* looking anything up.
5. **Come back the next day** and move on to the next notebook.
 
💡 *Tip:* Don't copy-paste the examples. Typing them out builds muscle memory much faster.
 
---
 
## 🤝 Contributing
 
Suggestions and improvements are welcome!
 
1. Fork the repository
2. Create a branch: `git checkout -b day-XX`
3. Add or improve a notebook
4. Commit your changes: `git commit -m "Add Day XX: topic name"`
5. Push and open a Pull Request
 
When adding a notebook, please:
 
- Follow the `day-XX.ipynb` naming pattern
- Make sure it runs top to bottom without errors (**Kernel → Restart & Run All**)
- Include short explanations and a *Try it yourself* section
 

 
## 👤 Authors
 
**Roy**
GitHub: [@TheRoyBar](https://github.com/TheRoyBar)

**Ayan**
GitHub: [@ayansuvra](https://github.com/ayansuvra)
 
If this repo helped you, consider giving it a ⭐. It helps others find it too!
 
