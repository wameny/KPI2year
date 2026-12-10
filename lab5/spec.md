# Специфікація архітектури: Book Shop

## 1. Межі системи

Ситема Book Shop - це онлайн-магазин книжок різних жанрів, авторів і різних видавництв

- **У межах системи (In-Scope):** клієнтський інтерфейс (`Client UI`), серверний API (`Backend API / Gateway`), бізнес-сервіси (`OrderService, PaymentService, BookService, CatalogService, NotificationService`), шар доступу до даних (`Data Access Layer`) і база даних (`PostgreSQL`)
- **Поза межами системи (External / Out-of-Scope):** користувачі (`Guest`, `Authenticated User`, `Admin`) та зовнішній платіжний шлюз (`External Payment Gateway`)

## 2. Внутрішні компоненти (Модулі)

1. **Client UI:** відображення каталогу, формування замовлення, запуск оплати, виведення статусів замовлення та повідомлень
2. **Backend API / Gateway:** прийом запитів від клієнта та колбеків/відповідей від платіжного шлюзу, первинна перевірка даних і повернення помилок
3. **OrderService:** ведення замовлень, збереження ціни одиниці на момент оформлення, контроль статусу замовлень та відсутності активних платежів
4. **PaymentService:** створення платіжних спроб, обмін запитами й результатами з платіжним шлюзом, оновлення статусів платежу та підтримка повторних спроб оплати (створення нового незалежного запису `Payment` зі статусом `PENDING` допускається лише для замовлення у статусі `PROCESSED` за відсутності активних платежів зі статусом `PENDING` або `SUCCESS`)
5. **BookService:** контроль наявності книг, резервування примірників, зняття броні та зменшення залишків після успішної оплати
6. **CatalogService:** робота з книгами, авторами та категоріями
7. **NotificationService:** підготовка та надсилання клієнту сповіщень про результат платежу.
8. **Data Access Layer:** шар репозиторіїв і транзакцій поверх БД для сутностей
9. **Database (PostgreSQL):** зберігання реляційних таблиць і підтримка зв'язків та цілісності

## 3. Зовнішні інтеграції

- **External Payment Gateway:** виконання списання коштів за запитом системи та передача результату транзакції

## 4. Інтерфейси (Provided / Required)

- **Client UI**
  - Provides: немає (кінцевий клієнтський інтерфейс)
  - Requires: `ClientAPI`
- **Backend API / Gateway**
  - Provides: `ClientAPI`, `GatewayWebhook`
  - Requires: `OrderOps`, `PaymentOps`, `BookOps`, `CatalogOps`
- **OrderService**
  - Provides: `OrderOps`
  - Requires: `StockReservation`, `AlertDispatch`, `StorageAccess`
- **PaymentService**
  - Provides: `PaymentOps`
  - Requires: `OrderOps`, `StockReservation`, `AlertDispatch`, `GatewayClient`, `StorageAccess`
- **BookService**
  - Provides: `BookOps`, `StockReservation`
  - Requires: `StorageAccess`
- **CatalogService**
  - Provides: `CatalogOps`
  - Requires: `StorageAccess`
- **NotificationService**
  - Provides: `AlertDispatch`
  - Requires: `StorageAccess`
- **Data Access Layer (DAL)**
  - Provides: `StorageAccess`
  - Requires: `DatabaseDriver`
- **Database (PostgreSQL 15+)**
  - Provides: `DatabaseDriver`
  - Requires: немає
