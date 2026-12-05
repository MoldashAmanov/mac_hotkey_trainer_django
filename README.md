# Mac Hotkeys Trainer

Django-тренажёр горячих клавиш macOS: курсы, уроки, интерактивная практика,
прогресс пользователя, регистрация и восстановление пароля.

## Возможности

- Курсы и уроки по горячим клавишам macOS
- Тренажёр с выбором правильной комбинации
- Режим тренировки по физической клавиатуре macOS
- Прогресс, точность и статистика
- Django Admin
- Регистрация, вход, выход, восстановление пароля

## Скриншоты

![Главная](docs/screenshots/home.png)
![Урок](docs/screenshots/lesson.png)
![Тренажёр](docs/screenshots/training.png)
![Физическая тренировка](docs/screenshots/physical-training.png)

## Архитектура

```text
Браузер → Django view → сервисы → модели → SQLite
                      ↑
        JavaScript / keydown / fetch
```

## Запуск

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

python manage.py migrate
python manage.py import_hotkeys
python manage.py createsuperuser
python manage.py runserver
```