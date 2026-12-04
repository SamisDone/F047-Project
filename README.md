<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/media/banner-light.svg">
    <img alt="Python Quiz. A 20-question multiple-choice quiz read from a spreadsheet." src="docs/media/banner-light.svg" width="880">
  </picture>
</p>

<p align="center">
  A small Python project: a command-line quiz on Python basics. The questions live in an Excel sheet, the notebook loads them with pandas, asks each one, checks your answer, explains the correct one and prints your score at the end.
</p>

<p align="center">
  <img alt="Python 3" src="https://img.shields.io/badge/Python-3-15181c?style=flat-square">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-read__excel-15181c?style=flat-square">
  <img alt="20 questions" src="https://img.shields.io/badge/questions-20-ca8a04?style=flat-square">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-15181c?style=flat-square"></a>
</p>

## How it works

1. [`basic_python_mcq_questions.xlsx`](basic_python_mcq_questions.xlsx) holds 20 questions, one per row, with the columns `question_text`, `option_a` to `option_d`, `correct_answer` (A to D) and `answer_explanation`.
2. [`Samonwita_Sarker_Python_Project.ipynb`](Samonwita_Sarker_Python_Project.ipynb) reads the sheet into a pandas DataFrame.
3. For each row it prints the question and the four options and asks for A, B, C or D.
4. A right answer adds a point. Either way, the explanation is shown.
5. At the end it prints your score out of 20.

A question from the sheet:

```
What is the correct file extension for Python files?
A: .py   B: .python   C: .pt   D: .p
Answer: A. Python files use the .py extension.
```

To make a quiz on another topic, replace the rows in the spreadsheet and keep the column names.

## Run it

The notebook was written for Google Colab, where the spreadsheet is uploaded to `/content/`.

**In Colab:** open the notebook, upload `basic_python_mcq_questions.xlsx` to the file panel, and run the cells.

**Locally:**

```sh
git clone https://github.com/SamisDone/F047-Project.git
cd F047-Project
pip install pandas openpyxl jupyter
jupyter notebook Samonwita_Sarker_Python_Project.ipynb
```

Then change the path in the second cell from `/content/basic_python_mcq_questions.xlsx` to `basic_python_mcq_questions.xlsx`.

## License

[MIT](LICENSE)
