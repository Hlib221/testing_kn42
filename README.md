[![Tests](https://github.com/Hlib221/testing_kn42/actions/workflows/python-app.yml/badge.svg)](https://github.com/Hlib221/testing_kn42/actions/workflows/python-app.yml)
[![Manual workflow](https://github.com/Hlib221/testing_kn42/actions/workflows/manual.yml/badge.svg)](https://github.com/Hlib221/testing_kn42/actions/workflows/manual.yml)
[![Coverage](https://github.com/Hlib221/testing_kn42/actions/workflows/coverage.yml/badge.svg)](https://github.com/Hlib221/testing_kn42/actions/workflows/coverage.yml)
[![Multiple jobs](https://github.com/Hlib221/testing_kn42/actions/workflows/multi_jobs.yml/badge.svg)](https://github.com/Hlib221/testing_kn42/actions/workflows/multi_jobs.yml)

# Тестування ПС та К — КН-42
**Студент:** Бейгул Володимир, група КН-42

| Робота | Папка | Звіт |
|---|---|---|
| Загальне тестування та Unit тестування | [`01_general_and_unittest`](./01_general_and_unittest) | [README](./01_general_and_unittest/README.md) |
| Тестування з використанням бібліотеки pytest | [`02_pytest`](./02_pytest) | [README](./02_pytest/README.md) |
| Покриття коду (Coverage) | [`03_coverage`](./03_coverage) | [README](./03_coverage/README.md) |
| Інтеграційне тестування | [`04_integration_testing`](./04_integration_testing) | [README](./04_integration_testing/README.md) |
| Автоматизація запуску тестів через GitHub Actions | [`08_github_actions`](./08_github_actions), [`.github/workflows`](./.github/workflows) | [README](./08_github_actions/README.md) |

## Запуск локально
```bash
pip install -r 04_integration_testing/requirements.txt -r 03_coverage/requirements.txt
cd 01_general_and_unittest && python -m unittest -v && cd ..
cd 02_pytest && pytest -v && cd ..
cd 03_coverage && pytest --cov=app --cov-branch --cov-report=term-missing && cd ..
cd 04_integration_testing && pytest -v && cd ..
```
