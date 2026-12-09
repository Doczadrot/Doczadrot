# Иван — Backend-разработчик

Python (Django, DRF) и TypeScript (React). Разработаю REST API и веб-интерфейсы.
Тестирую код и измеряю его качество: pytest, Vitest, cyclomatic complexity,
mutation coverage.

## Избранные проекты

### DashbordGrandfayans
Аналитическая панель качества продаж для маркетплейсов.
- Стек: React 18, TypeScript, Vite, Chart.js, Vitest.
- Данные загружаются из XLSX/CSV/TXT прямо в браузере, без бэкенда.
- 34 модульных и компонентных теста; типы и сборка проверяются в GitHub Actions.
- Демо: https://dashbordgrandfayans.vercel.app

### RPRZbOT
Telegram-бот системы безопасности производственного объекта.
- Стек: Python, python-telegram-bot v20, Flask (webhook), Docker, pytest.
- Приём тревожных сообщений, геолокация, выдача ближайших укрытий, PDF-памятки.

### api_library
REST API библиотечного учёта.
- Стек: Django, DRF, SimpleJWT, PostgreSQL, drf-spectacular, Docker.
- Читатели, книжные фонды, экземпляры, выдачи и штрафы. Тесты моделей и API.

### Tracker_habits
Backend трекера привычек по мотивам «Атомных привычек».
- Стек: Django, DRF, JWT, Celery, Docker, nginx, GitHub Actions.

## Инструменты качества
git-filter-repo, coverage.py, мутационное тестирование (mutator),
детекторы дублирования (dryer), метрика CRAP (crapper).
