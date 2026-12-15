---
status: "accepted"
date: 2026-12-10
decision-makers: Могильный В. А. (архитектор, исполнитель)
consulted: заказчик (plightick)
informed: преподаватель
---

# Использование UML для моделирования статической структуры системы

## Контекст и постановка задачи

После построения динамической модели поведения системы FreelanceDesk (лабораторная работа №5, ADR 0008, сценарий создания счёта) необходимо формализовать статическую структуру приложения на языке UML 2.5: диаграмму классов, диаграмму компонентов и диаграмму развёртывания.

## Драйверы решения

* Согласованность с модульным монолитом на Java 21 / Spring Boot (ADR 0001), Thymeleaf SSR (ADR 0002), PostgreSQL + Flyway (ADR 0003), OpenPDF (ADR 0004), транзакционной нумерацией (ADR 0005), планировщиком `@Scheduled` (ADR 0006) и авансовыми счетами (ADR 0007).
* Изоляция доступа к базе данных за интерфейсом `InvoiceRepository` и внешних служб (`OpenPDF`, `SMTP`) для упрощения тестирования и возможной замены (REQ-MAINT-001).
* Наглядная связь между файлами внутри `freelancedesk.jar`, логическими компонентами и контейнерами Docker Compose (REQ-INST-001, REQ-REL-001).

## Рассмотренные варианты

* Три согласованные векторные диаграммы UML 2.5 (классов, компонентов и развёртывания) в каталогах `lab6/pdf/` и `lab6/img/`.
* Генерация диаграмм классов только после завершения кодирования средствами IDE.
* Описание структуры исключительно таблицами в SDD без графических UML-моделей.

## Итог решения

Построены три векторные диаграммы UML 2.5 (`Диаграмма классов.pdf`, `Диаграмма компонентов.pdf`, `Диаграмма развёртывания.pdf` в `lab6/pdf/` и растровые копии в `lab6/img/`), напрямую увязанные со сценарием создания счёта из лабораторной работы №5.

## Связи и механизмы UML

### Диаграмма классов

Моделирует участников сценария создания счёта: `InvoiceForm`, `InvoiceService`, `NumberingService`, `DocumentCounter`, `InvoiceRepository`, `PgInvoiceRepository`, `Invoice`, `InvoiceItem`.
* **Направленные ассоциации (`->`)**: `InvoiceForm -> InvoiceService`, `InvoiceService -> InvoiceRepository`, `InvoiceService -> NumberingService`.
* **Реализация (`..|>`)**: `PgInvoiceRepository ..|> InvoiceRepository` — отделяет бизнес-логику счетов от PostgreSQL.
* **Зависимости (`..>`)**: `InvoiceService ..> Invoice` (`<<create>>`), `NumberingService ..> DocumentCounter` (`<<use>>`), `InvoiceRepository ..> Invoice`.
* **Композиция (`1 ◆── 1..*`)**: `Invoice` владеет позициями `InvoiceItem` — счёт не может быть пустым, а позиции не существуют отдельно от счёта. Необязательный атрибут `advanceId : Long [0..1]` реализует связь итогового счёта с оплаченным авансовым (ADR 0007).

### Диаграмма компонентов

Подсистема `<<subsystem>> FreelanceDesk` с областью `internal structure` декомпозирована на семь компонентов: `Web UI`, `Accounts`, `Invoice Services`, `Numbering & PDF`, `Projects & Clients`, `Deadlines & Mail`, `Acts & Reports`. Взаимодействие идёт через квадратные порты и сборочные соединители (окружность + дуга): `IAccess`, `IInvoicing`, `INumbering`, `IProjects`, `IActs`. Внешние порты подсистемы выводят контракты `SQL` к `PostgreSQL` и `SMTP` к `SMTP Server`. Общий интерфейс `IProjects` используется одновременно `Invoice Services` и `Deadlines & Mail`, а изоляция `SMTP` гарантирует работу без почтового сервера.

### Диаграмма развёртывания

Показаны три физических устройства `<<device>>` (`Client Device`, `FreelanceDesk Server (Docker Compose)`, `Mail Server`), среды выполнения `<<executionEnvironment>>` (`Application Container / JVM 21` и `DB Container PostgreSQL 16`) и том `Database Volume (pgdata / backups)` с каналами `HTTPS`, `SQL / TCP` и `SMTP`. Внутри контейнера приложения раскрыт архив `<<artifact>> freelancedesk.jar` (`<<folder>> freelancedesk`, файлы `InvoiceService.class` и `OpenPdfService.class`), связанный пунктирными стрелками `<<manifest>>` с компонентами `Invoice Services` и `Numbering & PDF` (соединитель `IPdf`). Отделение контейнера приложения от тома данных сохраняет проекты, счета и резервные копии при обновлении JAR.

## Последствия

* Хорошо: все статические представления SDD (002-composition, 003-logical, 009-deployment) подкреплены строгими векторными UML 2.5 диаграммами.
* Хорошо: выделение `InvoiceRepository`, `IProjects` и `SMTP` подтверждает тестируемость и отказоустойчивость до завершения кодирования.
* Плохо: при добавлении новых модулей в версии 1.1 потребуется синхронно обновлять диаграммы.

## Подтверждение

Проверить соответствие классов сценарию создания счёта (ЛР5) и представлению SDD `003-logical`, компонентов — `002-composition`, узлов развёртывания — `009-deployment` и требованиям REQ-INST-001, REQ-MAINT-001, REQ-REL-001.

## Дополнительная информация

* Материалы лабораторной работы №6: `lab6/pdf/`, `lab6/img/`.
* Связанные представления SDD: `002-composition`, `003-logical`, `004-information`, `009-deployment`.
* Предыдущее решение по UML: `adr/0008-uml-dynamic-modeling.md`.
