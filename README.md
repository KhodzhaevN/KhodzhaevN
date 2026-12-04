<p align="center">
  <img src="https://raw.githubusercontent.com/KhodzhaevN/KhodzhaevN/main/banner.png" style="width: 100%; max-width: 100%;" alt="Banner">
</p>

<div align="center">
  <h1>Привет 👋 Я Наиль</h1>
  <p><b>Системный аналитик · Python · SQL · API</b></p>
</div>

## Обо мне

Системный аналитик с инженерным бэкграундом: более 4 лет в QA Automation на Python.
Знаю систему изнутри — от требований до проверки результата. Перевожу задачу бизнеса
в понятные для разработки требования, проектирую интеграции и модели данных,
а данные и гипотезы проверяю сам: SQL-запросом или скриптом на Python.

**Чем полезен команде**
- Сбор и формализация требований: User Story, Use Case, критерии приёмки
- Проектирование REST API и интеграций: контракты, OpenAPI/Swagger, sequence-диаграммы
- Моделирование данных: ER-диаграммы, нормализация, SQL (JOIN, CTE, оконные функции)
- Описание процессов: BPMN, UML (sequence, activity, state)
- Python для аналитики и автоматизации: разбор данных, проверка API, скрипты для рутины
- Тестируемые требования: благодаря QA-опыту сразу закладываю сценарии проверки и граничные случаи

## 🛠 Инструменты

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,postgres,postman,kafka,docker,git,jenkins,grafana" height="50">
</div>

<p align="center">
  Confluence · Jira · draw.io · Swagger/OpenAPI · BPMN · UML · Pytest · Selenium
</p>

## 📐 Портфолио аналитика

### Модель данных: социальная сеть
Схема и запросы — в [sql-bookstore](https://github.com/KhodzhaevN/KhodzhaevN/tree/main/sql-bookstore)
(`social_network_db_schema.sql`). ER-диаграмма построена по этой схеме:

```mermaid
erDiagram
    USERS ||--o{ MESSAGES : "отправляет"
    USERS ||--o{ MESSAGES : "получает"
    USERS ||--o{ FRIEND_REQUESTS : "инициирует"
    USERS ||--o{ FRIEND_REQUESTS : "получает"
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

### SQL-аналитика
- [HR-аналитика](https://github.com/KhodzhaevN/KhodzhaevN/blob/main/sql-bookstore/hr_analytics_queries.sql): зарплаты и возраст по отделам, агрегаты, CTE, ROLLUP
- [Подзапросы и CTE](https://github.com/KhodzhaevN/KhodzhaevN/blob/main/sql-bookstore/sql_employees_cte_subqueries_examples.sql)
- [Схема учебного заведения](https://github.com/KhodzhaevN/KhodzhaevN/blob/main/sql-bookstore/higher_education_schema.sql): сущности, связи, внешние ключи

### API
- [Postman-коллекция](https://cloudy-sunset-892463.postman.co/workspace/My-Workspace~989518e9-1052-4dea-851a-9bc2a2dc22cb/collection/43339964-fdd4e765-454b-4714-9984-f9af7e606bd5?action=share&creator=43339964&active-environment=43339964-fb6fe106-d732-42f1-a87b-7a0073ff2552): запросы, окружения, проверки ответов

### Python
- [Автотесты на Python](https://github.com/KhodzhaevN/JenkinsQA_Python_2025_spring): командный проект, Pytest + Selenium, CI в Jenkins

### Требования и тестовая документация
- [Тест-кейсы, баг-репорты, чек-листы](https://docs.google.com/spreadsheets/d/16TPd2RqftH_OMmKhMAbOFnoWpVzqsEspNw5EU92ZmKY/edit?gid=162495111#gid=162495111)

---

## 📫 Контакты
- 📧 Email: Nail3301@yandex.ru
- 💻 Telegram: [@zoom9595](https://t.me/zoom9595)

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=80&section=footer&animation=fadeIn" alt="Footer">
</div>
