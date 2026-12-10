# Специфікація архітектури: Book Shop

## 1. Межі системи

Ситема Book Shop - це онлайн-магазин книжок різних жанрів, авторів і різних видавництв

- **У межах системи (In-Scope):** клієнтський інтерфейс (`Client UI`), серверний API (`Backend API / Gateway`), бізнес-сервіси (`OrderService, PaymentService, BookService, CatalogService, NotificationService`), шар доступу до даних (`Data Access Layer`) і база даних (`PostgreSQL`)
- **Поза межами системи (External / Out-of-Scope):** користувачі (`Guest`, `Authenticated User`, `Admin`) та зовнішній платіжний шлюз (`External Payment Gateway`)
