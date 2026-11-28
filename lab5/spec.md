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


 ## 4. Контракти та інтерфейси (`Provided` / `Required`)

| Компонент-постачальник | Provided-інтерфейс | Компонент-споживач (`Required`) | Призначення та зв'язок із попередніми лабами |
| :--- | :--- | :--- | :--- |
| `CheckoutAPI` | `ICheckoutAPI` | `CheckoutUI` | Прийом `submitOrder` від клієнта (`UC-02`, `REQ-01`) |
| `OrderService` | `IOrderManagement` | `CheckoutAPI`, `SystemScheduler` | Створення, оновлення статусів і скасування `ORDER` (`REQ-05`) |
| `StockService` | `IStockManagement` | `OrderService` | Перевірка та резервування `stock_quantity` (`REQ-02`) |
| `PaymentService` | `IPaymentProcessing` | `OrderService`, `CheckoutAPI` | Створення транзакції та обробка результату оплати (`REQ-03`, `REQ-04`) |
| `PaymentGateway` (`<<external>>`) | `IPaymentGatewayAPI` | `PaymentService` (через порт) | Проведення карткової транзакції `executeTransaction` (Lab 3, Lab 4) |
| `CheckoutAPI` | `IPaymentCallback` | `PaymentGateway` (через порт) | Прийом відповіді `Success` / `Payment_Rejected` від шлюзу (Lab 4) |
| `OrderRepository` | `IOrderRepository` | `OrderService` | Доступ до сутностей `ORDER` та `ORDER_ITEM` (Lab 1) |
| `ProductRepository` | `IProductRepository` | `StockService` | Доступ до сутності `PRODUCT_ITEM` (Lab 1) |
| `PaymentRepository` | `IPaymentRepository` | `PaymentService` | Доступ до сутності `PAYMENT` (Lab 1) |
