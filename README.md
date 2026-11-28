# flask-devops-demo

Учебный демо-проект на **Flask**, в котором я отрабатывал базовую контейнеризацию, настройку перезапуска сервиса в Docker Compose и автоматическую проверку через GitHub Actions.

## Чему я здесь научился

* **Flask (`site.py`)**: поднятие простого веб-сервера на порту `5000` с ответом на корневой маршрут `/`.
* **Контейнеризация (`Dockerfile`, `.dockerignore`)**: упаковка приложения на базе `python:3.12-slim` с установкой зависимостей и исключением лишних файлов при сборке.
* **Docker Compose (`compose.yaml`)**: описание сервиса `web`, проброс порта `5000:5000` и политика перезапуска `restart: unless-stopped`.
* **CI в GitHub Actions (`.github/workflows/ci.yml`)**: автоматическая установка зависимостей, проверка конфигурации Compose, запуск `pytest` и сборка Docker-образа при пуше в `develop`.

## Запуск локально

```bash
git clone git@github.com:unrivalled-max/flask-devops-demo.git
cd flask-devops-demo
git checkout develop
docker compose up --build
