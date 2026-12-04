<img src="./banner.svg" width="100%" alt="Наиль Ходжаев — системный аналитик">

Системный аналитик с инженерным прошлым: 4+ года в автоматизации тестирования на Python.
Перевожу бизнес-задачу в требования, которые разработка может реализовать, а тестирование — проверить.
Проектирую API и модели данных, сам проверяю гипотезы на данных через SQL и Python.

<p>
  <img src="https://img.shields.io/badge/Требования-User_Story_·_Use_Case-0F172A?style=flat-square">
  <img src="https://img.shields.io/badge/Интеграции-REST_·_OpenAPI_·_Kafka-0F172A?style=flat-square">
  <img src="https://img.shields.io/badge/Данные-PostgreSQL_·_SQL-0F172A?style=flat-square">
  <img src="https://img.shields.io/badge/Моделирование-BPMN_·_UML_·_ER-0F172A?style=flat-square">
  <img src="https://img.shields.io/badge/Python-pandas_·_requests_·_pytest-0F172A?style=flat-square&logo=python&logoColor=white">
</p>

## Компетенции

| Область | Что делаю | Инструменты |
|---|---|---|
| Требования | Выявляю и формализую требования, пишу User Story и Use Case с критериями приёмки | Confluence, Jira |
| Интеграции | Проектирую REST API, описываю контракты, ошибки и последовательность вызовов | OpenAPI / Swagger, Postman, Kafka |
| Данные | Строю модели данных, нормализую, пишу аналитические запросы | PostgreSQL, ER-диаграммы |
| Процессы | Описываю бизнес-процессы и поведение системы | BPMN, UML: sequence, activity, state |
| Python | Разбираю и сверяю данные, проверяю API, автоматизирую рутину | pandas, requests, pytest |
| Качество | Пишу тестируемые требования: граничные случаи и сценарии проверки закладываю сразу | Pytest, Selenium, Jenkins |

## Портфолио

| Проект | Артефакты | Что показывает |
|---|---|---|
| [Модель данных соцсети](./sql-bookstore/social_network_db_schema.sql) | ER-диаграмма, схема БД, запросы | Связи «многие ко многим», статусная модель заявок, целостность через FK |
| [HR-аналитика](./sql-bookstore/hr_analytics_queries.sql) | Аналитические SQL-запросы | Агрегации, CTE, ROLLUP — ответы на вопросы бизнеса из данных |
| [Модель учебного заведения](./sql-bookstore/higher_education_schema.sql) | Схема БД | Наследование сущностей, предметная модель |
| [Коллекция API](https://cloudy-sunset-892463.postman.co/workspace/My-Workspace~989518e9-1052-4dea-851a-9bc2a2dc22cb/collection/43339964-fdd4e765-454b-4714-9984-f9af7e606bd5?action=share&creator=43339964&active-environment=43339964-fb6fe106-d732-42f1-a87b-7a0073ff2552) | Postman-коллекция | Работа с REST: запросы, окружения, проверка ответов |
| [Автотесты на Python](https://github.com/KhodzhaevN/JenkinsQA_Python_2025_spring) | Командный проект | Python, Pytest, Selenium, CI в Jenkins |
| [Тестовая документация](https://docs.google.com/spreadsheets/d/16TPd2RqftH_OMmKhMAbOFnoWpVzqsEspNw5EU92ZmKY/edit?gid=162495111#gid=162495111) | Тест-кейсы, чек-листы, баг-репорты | Декомпозиция требований в проверяемые сценарии |

<details>
<summary><b>ER-диаграмма: модель данных соцсети</b></summary>

```mermaid
erDiagram
    USERS ||--o{ MESSAGES : "отправляет / получает"
    USERS ||--o{ FRIEND_REQUESTS : "инициирует / получает"
    USERS ||--o{ USERS_COMMUNITIES : "состоит"
    COMMUNITIES ||--o{ USERS_COMMUNITIES : "включает"

    USERS {
        int id PK
        varchar firstname
        varchar lastname
        varchar email UK
    }
    MESSAGES {
        int id PK
        int from_user_id FK
        int to_user_id FK
        text body
        timestamp created_at
    }
    FRIEND_REQUESTS {
        int initiator_user_id PK,FK
        int target_user_id PK,FK
        enum status "requested | approved | unfriended"
        timestamp requested_at
        timestamp updated_at
    }
    COMMUNITIES {
        int id PK
        varchar name
    }
    USERS_COMMUNITIES {
        int user_id PK,FK
        int community_id PK,FK
    }
```
</details>

## Контакты

[![Email](https://img.shields.io/badge/Nail3301@yandex.ru-0F172A?style=flat-square&logo=maildotru&logoColor=white)](mailto:Nail3301@yandex.ru)
[![Telegram](https://img.shields.io/badge/@zoom9595-0F172A?style=flat-square&logo=telegram&logoColor=white)](https://t.me/zoom9595)
