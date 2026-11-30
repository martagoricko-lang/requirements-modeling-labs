# Специфікація архітектури та діаграми компонентів (Завдання 5)

## 1. Мета та архітектурний підхід
Модель описує компонентну архітектуру системи інтернет-магазину, необхідну для реалізації бізнес-процесу оформлення та оплати замовлення (`UC-02: Checkout Order`). 
Обрано **багатошарову модульну архітектуру (Layered Modular Architecture)** із чітким розмежуванням рівнів представлення (UI), прикладного інтерфейсу (API), доменної бізнес-логіки (Services), доступу до даних (Data Access) та сховища (Database), а також виділенням зовнішньої платіжної системи за межами контуру системи.

## 2. Межа системи та зовнішні інтеграції
* **Межа системи (`E-Commerce Platform`):** охоплює клієнтський інтерфейс покупця, серверну частину обробки замовлень, планувальник фонових завдань, репозиторії доступу до даних та реляційну базу даних.
* **Зовнішні системи (`<<external>>`):**
  * **`PaymentGateway`** — зовнішній платіжний провайдер, який приймає запити на проведення транзакцій (`executeTransaction`) та асинхронно повертає статус оплати (`Success` або `Payment_Rejected`).
    
## 3. Внутрішні компоненти та модулі системи
1. **Рівень представлення (UI):**
   * `CheckoutUI` (Web / Mobile Client) — клієнтський застосунок для `RegisteredCustomer`, що формує кошик, надсилає запит на оформлення замовлення (`submitOrder`) та відображає результат (підтвердження, нестачу товару або помилку оплати).
2. **Рівень API (Presentation / Entry Point):**
   * `CheckoutAPI` (`OrderController`) — REST-шлюз, що надає зовнішній контракт `ICheckoutAPI` для клієнта та приймає вхідні webhook-відповіді від платіжного шлюзу через порт `IPaymentCallback`.
3. **Рівень бізнес-логіки (Domain Services):**
   * `OrderService` — координує життєвий цикл сутності `ORDER` (`Pending_Payment` $\rightarrow$ `Processing` або `Cancelled_Expired`) та фіксацію позицій `ORDER_ITEM`.
   * `StockService` — відповідає за перевірку наявності (`stock_quantity` у `PRODUCT_ITEM`), резервування товарів при створенні замовлення та повернення залишків при таймауті.
   * `PaymentService` — ініціює платіжну сесію, взаємодіє з `PaymentGateway` та фіксує результати транзакції в сутності `PAYMENT` (`Success` / `Failed`).
   * `SystemScheduler` — фоновий сервіс контролю таймаутів (`REQ-05`), який відстежує замовлення у статусі `Pending_Payment` понад 30 хвилин і запускає їх автоматичне скасування.
4. **Рівень доступу до даних (Data Access):**
   * `OrderRepository` — інкапсулює CRUD-операції для таблиць `ORDER` та `ORDER_ITEM`.
   * `ProductRepository` — забезпечує транзакційне читання та оновлення залишків у `PRODUCT_ITEM`.
   * `PaymentRepository` — зберігає записи про транзакції у таблиці `PAYMENT`.
5. **Рівень збереження даних (Database):**
   * `EcommerceDB` — реляційна СКБД, що реалізує схему даних із Завдання 1 (`REGISTERED_CUSTOMER`, `ORDER`, `ORDER_ITEM`, `PRODUCT_ITEM`, `PAYMENT`).


 ## 4. Контракти, порти та залежності (`Provided` / `Required` / `Direct`)

| Компонент-постачальник / Порт | Контракт / Тип зв'язку | Компонент-споживач | Призначення та зв'язок із попередніми лабами |
| :--- | :--- | :--- | :--- |
| `CheckoutAPI` (через порт `HTTP in`) | `ICheckoutAPI` (`Provided`) | `CheckoutUI` (`Required`) | Прийом `submitOrder` від клієнта (`UC-02`, `REQ-01`) |
| `CheckoutAPI` (через порт `webhook in`) | `IPaymentCallback` (`Provided`) | `PaymentGateway` (`Required`) | Прийом відповіді `Success` / `Payment_Rejected` від шлюзу (Lab 4) |
| `PaymentGateway` (`<<external>>`) | `IPaymentGatewayAPI` (`Provided`) | `PaymentService` (через порт `PSP out`) | Проведення карткової транзакції `executeTransaction` (Lab 3, Lab 4) |
| `OrderService` | `IOrderManagement` (`Provided`) | `CheckoutAPI`, `SystemScheduler` | Створення, оновлення статусів і скасування `ORDER` (`REQ-05`) |
| `StockService` | `IStockManagement` (`Provided`) | `OrderService` (`Required`) | Перевірка та резервування `stock_quantity` (`REQ-02`) |
| `PaymentService` | `IPaymentProcessing` (`Provided`) | `OrderService`, `CheckoutAPI` | Створення транзакції та обробка результату оплати (`REQ-03`, `REQ-04`) |
| `OrderRepository` | Пряма залежність (`uses`) | `OrderService` | Доступ до конкретної реалізації роботи з `ORDER` та `ORDER_ITEM` (Lab 1) |
| `ProductRepository` | Пряма залежність (`uses`) | `StockService` | Доступ до конкретної реалізації роботи з `PRODUCT_ITEM` (Lab 1) |
| `PaymentRepository` | Пряма залежність (`uses`) | `PaymentService` | Доступ до конкретної реалізації роботи з `PAYMENT` (Lab 1) |
