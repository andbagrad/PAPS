# Лабораторная работа №2. C4 model для проектирования архитектуры программной системы

## Титульный блок

| Поле | Значение |
|---|---|
| **Студент** | Голованов Максим Алексеевич |
| **Группа** | РИС-23-4 |
| **Вариант** | 28. Платформа для прозрачных сборов пожертвований |
| **Ссылка на ЛР №1** | https://github.com/andbagrad/PAPS/blob/main/Lab%20Work%201/docs/lab1.md |
| **Репозиторий** | https://github.com/andbagrad/PAPS |
| **Инструмент диаграмм** | C4-PlantUML |

**Тема:** Использование нотации C4 model для проектирования архитектуры программной системы.

**Цель:** Получить опыт использования графической нотации для фиксации архитектурных решений.

---

## Краткое описание системы

Разрабатываемая система — веб-платформа для благотворительного фонда, обеспечивающая прозрачные сборы пожертвований. НКО создают кампании и загружают подтверждающие документы, доноры совершают разовые и регулярные взносы, а платформа публикует отчётность о расходовании средств, проводит верификацию сборщиков и формирует выгрузки для аудиторов и налоговых служб. Подробное описание и требования приведены в [ЛР №1](./README.md).

**Ключевые NFR из ЛР №1, влияющие на архитектуру:** NFR-01 (Security, ФЗ-152), NFR-02 (Cost ≤ $100/мес), NFR-03 (Maintainability), NFR-04 (Performance при пиковых нагрузках).

---

## Оглавление

1. [Диаграмма системного контекста](#1-диаграмма-системного-контекста)
2. [Диаграмма контейнеров](#2-диаграмма-контейнеров)
3. [Диаграмма компонентов](#3-диаграмма-компонентов)
4. [Компоненты второго контейнера](#4-компоненты-второго-контейнера)

---

## 1. Диаграмма системного контекста

На диаграмме уровня C4-L1 изображена проектируемая система «Платформа для прозрачных сборов пожертвований», все пользовательские роли (акторы-люди) из ЛР №1 и внешние системы, с которыми выполняется интеграция. Внутренние модули и технологии хранения данных на этом уровне намеренно не показаны.

### Диаграмма

![System Context](./docs/c4/01-context.png)

### Описание элементов

| Элемент | Тип | Назначение |
|---|---|---|
| Платформа для прозрачных сборов пожертвований | System | Центральная проектируемая система: управление кампаниями, приём пожертвований, верификация НКО, публичная отчётность, экспорт данных |
| НКО (Организатор сбора) | Person | Создаёт кампании, загружает документы, публикует отчёты о расходовании средств |
| Донор | Person | Совершает разовые и регулярные пожертвования, отслеживает расходование средств, скачивает квитанции |
| Администратор платформы | Person | Верифицирует НКО, модерирует кампании, управляет инцидентами и блокировками |
| Аудитор | Person | Проверяет целевое расходование средств, выгружает отчёты |
| Налоговая служба | Person | Проверяет законность пожертвований и вычетов, получает стандартизированные выгрузки |
| Волонтёр | Person | Распространяет информацию о сборах через ссылки и виджеты |
| Платёжный шлюз (ЮKassa / CloudPayments) | External System | Проведение платежей, регулярных списаний, возвратов; отправка вебхуков о статусах транзакций |
| Сервис уведомлений (Email / Push) | External System | Доставка писем и push-уведомлений донорам о ходе кампаний и статусах платежей |

### Внешние интеграции

| Внешняя система | Протокол | Назначение |
|---|---|---|
| Платёжный шлюз | HTTPS/REST, Webhooks | Инициация платежей и подписок; приём асинхронных уведомлений о результате оплаты |
| Сервис уведомлений | HTTPS/REST, SMTP | Отправка транзакционных email и push-уведомлений донорам |
| Экспорт для налоговой/аудиторов | HTTPS (скачивание файлов CSV/XML) | Передача стандартизированных выгрузок через веб-интерфейс (согласно допущению A-03) |

---

## 2. Диаграмма контейнеров

Уровень C4-L2 детализирует внутреннее устройство системы. Выделены отдельно развёртываемые контейнеры: SPA, синхронный Backend API, асинхронный Worker и хранилища данных (PostgreSQL, Redis, S3-совместимое объектное хранилище). Взаимодействие между сервисами организовано по HTTP/REST, через очередь сообщений и SQL/TCP.

### Диаграмма

![Containers](./docs/c4/02-containers.png)

### Описание контейнеров

| Контейнер | Тип | Технология | Назначение | Какие FR покрывает |
|---|---|---|---|---|
| Web SPA | Container: SPA | React 18 + TypeScript + Vite | Пользовательский интерфейс для НКО, доноров, администраторов, аудиторов и волонтёров | FR-01–FR-04, FR-06, FR-08, FR-09 |
| Backend API | Container: API | Node.js 20 + NestJS | Синхронная бизнес-логика, REST API, аутентификация/RBAC, приём вебхуков платёжного шлюза, оркестрация сценариев | FR-01–FR-09 |
| Async Worker | Container: Worker | Node.js 20 + BullMQ | Фоновая обработка: регулярные списания, антифрод-сканирование, рассылка уведомлений, генерация отчётов и квитанций | FR-02 (регулярные), FR-05, FR-06, FR-07, FR-08 |
| Relational Database | Database | PostgreSQL 16 | Хранение пользователей, НКО, кампаний, пожертвований, подписок, отчётов, журналов аудита | — |
| Cache & Message Broker | Cache / Broker | Redis 7 | Очереди BullMQ, кэш публичных страниц кампаний, сессии/rate limiting | — |
| Object Storage | Object Storage | S3-совместимое хранилище (MinIO / Yandex Object Storage) | Документы верификации НКО, прикреплённые отчёты, сгенерированные CSV/XML и PDF-квитанции | — |

---

## 3. Диаграмма компонентов (контейнер `Backend API`)

Для детализации выбран контейнер `Backend API` (NestJS), так как он содержит основную синхронную бизнес-логику и оркестрирует все варианты использования.

### Диаграмма

![Components API](./docs/c4/03-components-api.png)

### Описание компонентов

| Компонент | Роль | Технология | Покрываемые FR |
|---|---|---|---|
| API Controllers | Controller / API Layer | NestJS Controllers + class-validator | FR-01–FR-09 |
| Auth & RBAC Guard | Security / Cross-cutting | Passport.js + JWT | Все FR (разграничение ролей) |
| Campaign Management Service | Application Service | TypeScript (NestJS Provider) | FR-01, FR-03, FR-09 |
| Donation Processing Service | Application Service | TypeScript (NestJS Provider) | FR-02, FR-08 |
| Verification & Moderation Service | Application Service | TypeScript (NestJS Provider) | FR-04, FR-07 |
| Reporting & Export Service | Application Service | TypeScript (NestJS Provider) | FR-03, FR-06 |
| Anti-Fraud Domain Rules | Domain Service | TypeScript (pure domain logic) | FR-07 |
| Repositories | Repository | TypeORM / Prisma | — |
| Payment Gateway Adapter | Integration Adapter | Axios HTTP Client + Webhook Verifier | FR-02 |
| Object Storage Adapter | Integration Adapter | AWS SDK S3 Client | FR-04, FR-06, FR-08 |
| Job Publisher | Event / Message Producer | BullMQ Producer (Redis) | FR-02, FR-05, FR-06, FR-07, FR-08 |

---

## 4. Компоненты второго контейнера (контейнер `Async Worker`)

Для демонстрации применения C4 к контейнеру другого стиля (event-driven worker) детализирован контейнер `Async Worker`. Он потребляет задачи из Redis/BullMQ и выполняет длительные/отложенные операции.

### Диаграмма

![Components Worker](./docs/c4/04-components-worker.png)

### Описание компонентов

| Компонент | Роль | Технология | Покрываемые FR |
|---|---|---|---|
| Queue Consumer & Scheduler | Message Consumer / Scheduler | BullMQ Worker + Cron | FR-02, FR-05, FR-06, FR-07 |
| Recurring Donation Processor | Application Service | TypeScript | FR-02 |
| Anti-Fraud Scanner | Application Service | TypeScript | FR-07 |
| Notification Dispatcher | Application Service | TypeScript | FR-05 |
| Report & Receipt Generator | Application Service | TypeScript (CSV/XML/PDF генерация) | FR-06, FR-08 |
| Worker Repositories | Repository | TypeORM / Prisma | FR-02, FR-06, FR-07, FR-08 |
| Payment & Notification Clients | Integration Adapter | HTTP Client + SMTP Client | FR-02, FR-05 |
| File Storage Client | Integration Adapter | AWS SDK S3 Client | FR-06, FR-08 |
