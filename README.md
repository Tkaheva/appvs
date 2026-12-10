# VoiceGuard Analytics

> Система анализа качества телефонных разговоров менеджеров автосалона: распознавание речи → скоринг по критериям продаж → персональный план обучения → отчёты и синхронизация с Bitrix24.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Flask](https://img.shields.io/badge/Flask-3.0-lightgrey)
![MySQL](https://img.shields.io/badge/MySQL-8.0-orange)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED)
![License](https://img.shields.io/badge/License-MIT-green)

## Скриншоты
![Дашборд](static/screenshots/dashboard.png)
![Отчёт](static/screenshots/report.png)
![Авторизации в системе VoiceGuard Analytics] <img width="579" height="490" alt="image" src="https://github.com/user-attachments/assets/66956947-45e6-4882-b795-ebd6d10f633a" />



## Проблема
Автосалоны теряют клиентов из-за плохих звонков менеджеров, но ручная прослушка записей не масштабируется. Нужен автоматический разбор разговора: оценка по стандартам продаж и конкретный план обучения сотрудника.

## Решение
Веб-сервис на Flask, который принимает аудио звонка и возвращает структурированный анализ:
-  **STT** — распознавание речи (Google/Sphinx) с предобровкой аудио (нормализация, шумоподавление, сегментация тишиной);
-  **Диаризация** — определение говорящего (менеджер/клиент) по маркерам речи;
-  **Скоринг** — взвешенная оценка по 8 критериям (приветствие, сбор информации, выявление потребности, SPIN, акции, решение, активное слушание, завершение);
-  **Аналитика** — тональность, сложность речи, баланс реплик, вопросы;
-  **Обучение** — автогенерация рекомендаций и персонального курса с модулями, дедлайнами и домашними заданиями;
-  **Экспорт** — отчёты в HTML / PDF / Excel / Word;
-  **CRM** — создание задач на обучение в Bitrix24 через webhook;
-  **Доступ** — сессии, роли (admin/manager/analyst), rate-limiting.

## Архитектура
Flask app factory (create_app)
├── main_bp — загрузка, анализ, API БД, экспорт
├── auth_bp — login / register / logout
└── reports_bp — генерация отчётов
MySQL: users, uploaded_files, analysis_results, criteria_scores, dialogue_segments
Docker + docker-compose (app + mysql)

## Запуск

### Docker (рекомендуется)

cp .env.example .env        # заполните секреты
docker compose up -d --build
# приложение: http://localhost:8080
Локально
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
# запустите MySQL (scripts/start-mysql.ps1) и примените app/database_schema.sql
cp .env.example .env
python run.py
Тестовый вход
admin / admin123 (см. ограничения ниже)
## API
Метод
Путь
Описание
POST
/upload
Загрузка аудио
POST
/analyze/<file_id>
Запуск анализа (async)
GET
/analysis-status/<file_id>
Статус/результат
GET
/api/reports/generate/<file_id>?format=pdf
Отчёт (html/pdf/excel/word)
GET
/api/database/analyses
Список анализов
GET
/api/bitrix24/sync
Синхронизация с CRM
GET
/health
Health-check
## Ограничения (честно)
Хранилище результатов analysis_results_store — in-memory (демо-режим; в проде — только БД).
Фоновая обработка через threading (в проде — Celery/RQ).
STT через speech_recognition требует интернет; confidence частично оценочная.
Пароли в демо не хешируются bcrypt'ом — заменить при продакшене.
