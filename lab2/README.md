# Лабораторная работа №2. Классификация

Работа выполнена в [lab02_classification.ipynb](lab02_classification.ipynb). [HTML-версия](lab02_classification.html) содержит выполненные ячейки, таблицы и графики и открывается без Python.

## Запуск ноутбука

Из папки `lab2` можно запустить ноутбук с окружением первой работы:

```bash
../lab1/.venv/bin/python -m jupyterlab lab02_classification.ipynb
```

Для отдельной установки выполните из папки с ноутбуком:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements_lab02.txt
python -m jupyterlab lab02_classification.ipynb
```

В JupyterLab выберите **Restart Kernel and Run All Cells**. Работа проверена с Python 3.12.2. Исходный CSV включён в комплект.

## Результаты классификации

Локальный test содержит 179 пассажиров. Для дерева и бустинга сравнили исходные признаки, титул, RBF-признаки и их сочетание. Настройки и пороги выбирали по F1 объединённых прогнозов вне обучающих фолдов (OOF). Локальное разбиение осталось прежним для сопоставимости.

| Модель | Accuracy test | Precision test | Recall test | F1 test |
|---|---:|---:|---:|---:|
| Dummy baseline | 0,6145 | 0,0000 | 0,0000 | 0,0000 |
| Decision Tree | 0,8324 | 0,8000 | 0,7536 | 0,7761 |
| Random Forest | 0,8101 | 0,8723 | 0,5942 | 0,7069 |
| Gradient Boosting | 0,7877 | 0,7067 | 0,7681 | 0,7361 |
| SVM | 0,8045 | 0,8269 | 0,6232 | 0,7107 |
| KNN | 0,7933 | 0,7667 | 0,6667 | 0,7132 |

Все пять обучаемых моделей прошли порог F1 > 0,70 на локальном test. Наибольший F1 OOF у бустинга (0,7958). На локальном test лидирует дерево (0,7761). Для дерева выбран титул, для бустинга — титул и RBF-признаки. Общую тестовую выборку курса оценивает преподаватель.

## Данные и условие

- 891 пассажир, 12 исходных колонок. Файл `data/Titanic-Dataset.csv`. SHA-256: `7d118fef8b6ccf7f81111877bc388536f7b1e498a655e3d649d19aaa010e9f6f`. [Titanic Dataset, Kaggle, CC0](https://www.kaggle.com/datasets/yasserh/titanic-dataset)
- [ТЗ ЛР №2](https://github.com/lesopylka/ml_course_mai/blob/a82609506d9d9d0e041934dcb7a13be256799b7c/classification/lab02.pdf)
