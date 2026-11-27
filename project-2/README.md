# Python-based ETL pipeline

## Schemes

                Запуск программы
                      |
                      v
                    main.py
                      |
                      v
                Загрузка настроек (config/settings.py)
                      |
                      v
                Создание объектов (container.py)
                      |
                      v
                Выбор сценария
                      |
                      +----------------------+
                      |                      |
                      v                      v
                HistoricalJob             DailyJob
                      |                      |
                      v                      v
                run()                     run()
                      |                      |
                      v                      v
                Историческая              Ежедневная
                загрузка                  загрузка
                      |                      |
                      +----------+-----------+
                                 |
                                 v
                       Завершение работы
                                 |
                                 v
                       Закрытие ресурсов


**Общая схема**

![Общая схема](schema.png)

**Модель ответственности**

| Компонент | Создаёт / использует |
| :--- | :--- |
| `main.py` | Вызывает Container и выбирает Job |
| `container.py` | Создаёт и связывает объекты |
| `HistoricalJob` | Получает зависимости и выполняет историческую загрузку |
| `DailyJob` | Получает зависимости и выполняет ежедневную загрузку |
| `ApiClient` | Работает с API |
| `Database` | Управляет подключением к PostgreSQL |
| `ActivityRepository` | Выполняет операции с данными в БД |
| `ActivityParser` | Преобразует JSON в нужные модели |
| `MetricsCalculator` | Рассчитывает показатели |
| `GoogleSheets` | Работает с Google Sheets |
| `EmailSender` | Отправляет письма |

**Этапы работы**

| Этап | Что реализовать |
| :---: | :--- |
| **1** | `config/settings.py` — настройки |
| **2** | `database/database.py` — подключение к PostgreSQL |
| **3** | `clients/api_client.py` — получение данных из API |
| **4** | `parsers/activity_parser.py` — обработка JSON |
| **5** | `models/activity.py` — модель активности |
| **6** | `database/repositories/activity_repository.py` — сохранение данных |
| **7** | `jobs/historical_job.py` — историческая загрузка |
| **8** | `jobs/daily_job.py` — ежедневная загрузка |
| **9** | `container.py` — сборка компонентов |
| **10** | `main.py` — управление сценариями |
| **11** | `services/` — расчёты и отчёты |
| **12** | `Cron` — автоматизация |


## Архитектура

        student_activity_tracker/
        │
        ├── main.py
        ├── container.py
        │
        ├── config/
        │   ├── __init__.py
        │   ├── settings.py
        │   └── logging_config.py
        │
        ├── clients/
        │   ├── __init__.py
        │   ├── api_client.py
        │   └── google_sheets_client.py
        │
        ├── database/
        │   ├── __init__.py
        │   ├── database.py
        │   ├── repositories/
        │   │   ├── __init__.py
        │   │   └── activity_repository.py
        │   └── sql/
        │       ├── get_student_activity.sql
        │       └── insert_activity.sql
        │
        ├── parsers/
        │   ├── __init__.py
        │   └── activity_parser.py
        │
        ├── services/
        │   ├── __init__.py
        │   ├── metrics_calculator.py
        │   └── email_sender.py
        │
        ├── models/
        │   ├── __init__.py
        │   ├── activity.py
        │   └── report.py
        │
        ├── jobs/
        │   ├── __init__.py
        │   ├── historical_job.py
        │   └── daily_job.py
        │
        └── tests/
            ├── test_api_client.py
            ├── test_activity_parser.py
            ├── test_metrics_calculator.py
            └── test_activity_repository.py
