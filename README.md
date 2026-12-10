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
![Авторизации в системе VoiceGuard Analytics] <img width="579" height="490" alt="image" src="https://github.com/user-attachments/assets/66956947-45e6-4882-b795-ebd6d10f633a" /> <img width="622" height="398" alt="image" src="https://github.com/user-attachments/assets/a6ad2cc9-5aec-4479-ad29-d1d9f57114be" />

![Дашборд с общей статистикой и списком последних анализов] <img width="790" height="515" alt="image" src="https://github.com/user-attachments/assets/a1ae52bf-7895-4eeb-afec-0fb8f079790b" />
![Интерфейс загрузки аудиофайлов для анализа/Окно с загруженным файлом] <img width="837" height="390" alt="image" src="https://github.com/user-attachments/assets/132e2e49-8dd7-46c6-b8ec-2574bf5186fb" />
<img width="645" height="305" alt="image" src="https://github.com/user-attachments/assets/da0e308d-3bc6-49f0-bf2c-cb720cb21015" />
![Результат AI-анализа телефонного разговора] <img width="543" height="654" alt="image" src="https://github.com/user-attachments/assets/c06fab1a-a064-4ddc-be50-6b985485a3f3" />
<img width="688" height="551" alt="image" src="https://github.com/user-attachments/assets/4bb8bc0e-abf5-4067-a035-a8fa58a4edb0" />
![Расширенная таблица с результатами анализа конкретного звонка] <img width="873" height="391" alt="image" src="https://github.com/user-attachments/assets/a1b14628-be82-4b79-a947-87ed0b73a1a4" />
<img width="452" height="552" alt="image" src="https://github.com/user-attachments/assets/866221ea-15d8-42ac-99ce-a471eb61e1d0" />
![Административный интерфейс управления базой данных] <img width="1118" height="570" alt="image" src="https://github.com/user-attachments/assets/154e8c76-4538-457d-bfa7-3f523e669385" />
![Таблицы базы данных] <img width="464" height="114" alt="image" src="https://github.com/user-attachments/assets/9b00eb3f-1953-4056-98f1-2c1f01c33f26" />
<img width="460" height="91" alt="image" src="https://github.com/user-attachments/assets/be9df45e-8dea-4143-ba3f-7d2cbeafc8fb" />
<img width="718" height="172" alt="image" src="https://github.com/user-attachments/assets/22fad543-d43c-44fe-a489-754bf69ea806" />
<img width="638" height="167" alt="image" src="https://github.com/user-attachments/assets/23ca58a8-7d41-4a12-90e7-5a552c45b004" />
<img width="656" height="145" alt="image" src="https://github.com/user-attachments/assets/55adfa39-ee8d-4183-a4c2-2d4c825d1fd1" />
<img width="655" height="203" alt="image" src="https://github.com/user-attachments/assets/466a3595-9571-49de-891a-c02d2f0037d8" />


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
