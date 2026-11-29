# Звіт до роботи
## Тема: Покриття коду (Coverage)
### Мета роботи: навчитися вимірювати покриття коду тестами за допомогою `coverage.py` і `pytest-cov`, читати звіт, розрізняти покриття рядків і розгалужень, налаштовувати `.coveragerc`, поріг покриття та перевірку в CI.

**Виконав:** студент групи КН-42 Бейгул Володимир

---
### Виконання роботи

Файли: [`app.py`](./app.py), [`test_app.py`](./test_app.py) (pytest), [`test_unittest.py`](./test_unittest.py) (unittest), [`.coveragerc`](./.coveragerc), workflow [`coverage.yml`](../.github/workflows/coverage.yml).

#### 1. Встановлення та команди запуску
```bash
pip install -r requirements.txt          # pytest, coverage, pytest-cov
cd 03_coverage

# окремо unittest
coverage erase
coverage run -m unittest discover -v
coverage report -m

# окремо pytest
coverage erase
coverage run -m pytest -v
coverage report -m

# через pytest-cov з порогом
pytest --cov=app --cov-branch --cov-report=term-missing --cov-fail-under=90 -v

# HTML і XML
coverage html
coverage xml
```
Усі ці вимірювання також автоматично виконуються в GitHub Actions (workflow **Coverage**), кожне окремим кроком.

#### 2. Покриття до і після додавання тестів (⭐)
**До:** лише один тест `test_triangle_angles` (`coverage run -m pytest test_app.py -k triangle_angles`):
```text
<<РЕЗУЛЬТАТ_CI_КРОК_1>>
```
Які рядки пропущені до змін і чому:
- **16** `return 4` — квадрат і прямокутник не тестувались;
- **19** `return 0` — запасна гілка для невідомого типу не перевірялась;
- **23–27** — властивість `area` не викликалась жодним тестом;
- **31–33** — функція `main` не викликалась;
- у розгалуженнях `BrPart` показує, що в умові на рядку 15 тест пройшов лише гілку «ні», а на рядку 17 лише гілку «так».

**Після:** параметризовані тести для квадрата, прямокутника і трикутника, тести `area`, `main`, неправильних даних і запасної гілки (`coverage run -m pytest`):
```text
<<РЕЗУЛЬТАТ_CI_КРОК_4>>
```

#### 3. Окремі запуски unittest і pytest
`unittest` (6 тестів з `test_unittest.py`):
```text
<<РЕЗУЛЬТАТ_CI_КРОК_3>>
```
Тести `unittest` не перевіряють `area` і `main`, тому ці рядки залишаються в `Missing`. Набір `pytest` перевіряє їх, тому покриття вище. Перед кожним вимірюванням виконується `coverage erase`, щоб результати двох наборів не змішувались у файлі `.coverage`.

#### 4. Як читати звіт. Рядки та розгалуження
- `Stmts` — кількість виконуваних операторів, `Miss` — скільки з них не виконано;
- `Branch` — кількість можливих переходів між гілками, `BrPart` — умови, для яких пройдено не всі гілки;
- `Missing` — номери рядків (і переходи `15->17`), які не перевірено.

**Line coverage** показує, чи виконувався рядок хоча б раз. **Branch coverage** показує, чи тести пройшли кожен напрямок умови. Наприклад, рядок `if self.type == "трикутник":` може бути виконаний (line coverage = 100%), але якщо умова ні разу не була хибною, гілка до `return 0` не перевірена. Branch coverage це покаже, а line coverage ні.

#### 5. ⭐ `.coveragerc`: `source` і виключення тестів
```ini
[run]
source = .
branch = true

[report]
show_missing = true
omit =
    test_*.py
    conftest.py
    */tests/*
    */__init__.py
    */.venv/*
```
`source = .` охоплює `app.py`, а `omit` прибирає зі звіту самі тести. У таблиці звіту є лише `app.py`.

#### 6. ⭐ `pragma: no cover` (🔥 обґрунтування)
```python
if __name__ == "__main__":  # pragma: no cover
    main()
```
Цей блок виконується лише при запуску `python app.py` і ніколи під час імпорту в тестах. Виключення **не приховує важливу логіку**: уся робота виконується у функції `main()`, а її перевіряє тест `test_main_output` через `capsys`. Без позначки рядок 37 завжди був би в `Missing` і штучно знижував би відсоток, хоча перевіряти там нічого. Інші рядки не виключалися, бо це була б підгонка відсотка.

#### 7. ⭐ HTML і XML звіти
- **HTML** (`coverage html`, папка `htmlcov/`) — для **людей**: у браузері непокриті рядки підсвічені червоним, частково покриті гілки — жовтим;
- **XML** (`coverage xml`, файл `coverage.xml`) — для **інструментів**: CI-систем і сервісів на кшталт Codecov.

Обидва звіти зберігаються як артефакт `coverage-html-xml` у кожному запуску workflow **Coverage** (вкладка `Actions` → запуск → `Artifacts`). У репозиторій вони не комітяться (`.gitignore`).

![HTML-звіт](./pictures/htmlcov.png)

#### 8. 🔥 Поріг покриття та перевірка в CI
```bash
pytest --cov=app --cov-branch --cov-report=term-missing --cov-fail-under=90 -v
```
```text
<<РЕЗУЛЬТАТ_CI_КРОК_6>>
```
У workflow `coverage.yml` цей крок завершується з помилкою, якщо покриття менше 90%. Тоді статус workflow стає червоним (❌), а бейдж у README показує failing.

#### 9. Чого coverage не доводить
Тест `test_calls_get_angles_no_assert` викликає `get_angles` для всіх фігур, але **нічого не перевіряє**:
```python
def test_calls_get_angles_no_assert():
    for name in Figure.FIGURES:
        Figure(name, 1).get_angles
```
```text
<<РЕЗУЛЬТАТ_CI_КРОК_2>>
```
Він покриває `get_angles` так само, як і `test_get_angles`, але якби `get_angles` повертав `5` замість `4`, тест усе одно пройшов би. `test_get_angles` з `assert ... == expected_angles` гарантує **правильне значення**, а не лише те, що код виконався. Тому навіть 100% line coverage не означає відсутності помилок: coverage показує, що код виконувався, а не що результат правильний.

---
### Висновок:
- **Що зроблено:** виміряно покриття окремо для `unittest` і `pytest`, порівняно покриття до і після додавання тестів, налаштовано `.coveragerc`, `pragma: no cover`, HTML/XML звіти та поріг 90% у GitHub Actions.
- **Чи досягнуто мети:** так.
- **Нові знання:** цикл `erase → run → report`, стовпці `Stmts/Miss/Branch/BrPart/Missing`, різниця між line і branch coverage, `pytest-cov` і `--cov-fail-under`.
- **Чи виконано всі завдання:** так, основні, ⭐ і 🔥.
- **Складності:** без `coverage erase` результати різних запусків додавались один до одного.
- **Feedback / Suggestions:** корисно бачити підсвічування в HTML-звіті. Можна додати приклад порівняння локального і CI-звітів.
