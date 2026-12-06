# Специфікація процесу та поведінки системи (Завдання 4)

## 1. Обраний бізнес-процес та обґрунтування нотації
- **Процес:** Оформлення та оплата замовлення (**UC-02: Checkout Order**), що деталізує сценарії взаємодії з Завдання 2 та Завдання 3.
- **Обрана форма представлення:** **Activity-діаграма у форматі Mermaid (`flowchart TD` із доріжками `subgraph` та фігурами сигналів)**.
- **Артефакт діаграми:** [process.mmd](./process.mmd)
- **Обґрунтування вибору:** На відміну від машини станів (`stateDiagram-v2`), яка фокусується лише на життєвому циклі однієї сутності `ORDER`, Activity-діаграма дозволяє в одній декларативній формі показати розподіл відповідальності між ролями (swimlanes), вибір способу оплати, цикли повторних спроб, паралельне виконання незалежних операцій (`fork`/`join`) та асинхронний обмін повідомленнями із зовнішнім `PaymentGateway`. Порівняно з BPMN 2.0 XML, Mermaid забезпечує нативний рендеринг безпосередньо в GitHub без втрати читабельності.

## 2. Учасники процесу (Доріжки / Swimlanes)
1. **RegisteredCustomer (Покупець)** — ініціює оформлення замовлення, обирає спосіб оплати (післяплата або онлайн-картка) та за потреби повторює спробу оплати.
2. **System (Внутрішні сервіси системи)** — перевіряє та резервує залишки (`StockService`), створює замовлення та керує його статусами (`OrderController`), обробляє сесії оплати (`PaymentService`) та відстежує 30-хвилинний таймаут для замовлень у `Pending_Payment` (`SystemScheduler`).
3. **PaymentGateway (Зовнішня платіжна система)** — приймає запит на транзакцію (`executeTransaction`) та повертає результат проведення платежу (`Success` або `Payment_Rejected`).

## 3. Кроки, розгалуження та паралельні потоки
1. **Ініціалізація та перевірка залишків:** `RegisteredCustomer` надсилає запит `submitOrder`. Система (`StockService`) перевіряє `stock_quantity` у `PRODUCT_ITEM`.
   - *Розгалуження 1 (`Товару достатньо?`):* Якщо товару бракує (`REQ-02`), система повідомляє покупця про нестачу (`InsufficientStock`), і процес завершується без створення замовлення.
2. **Створення замовлення та резервування:** Якщо товару достатньо, система зменшує `stock_quantity`, створює `ORDER` у статусі `Pending_Payment` разом із позиціями `ORDER_ITEM` (відповідно до обов'язкової участі `ORDER ||--|{ ORDER_ITEM` в ER-моделі).
3. **Вибір способу оплати (Сценарій 1a / 1b із З2):**
   - *Розгалуження 2 (`Спосіб оплати?`):*
     - Якщо обрано **післяплату**, звернення до `PaymentGateway` не відбувається — замовлення залишається у статусі `Pending_Payment`, клієнт отримує підтвердження оформлення, і процес завершується.
     - Якщо обрано **онлайн-оплату**, система (`PaymentService`) надсилає сигнал `executeTransaction` до `PaymentGateway`.
4. **Контроль таймауту резерву (30 хв — `REQ-05`):**
   - Фоновий планувальник `SystemScheduler` відстежує замовлення, які понад 30 хвилин перебувають у статусі `Pending_Payment` без підтвердженої оплати (зокрема при відсутності відповіді платіжного шлюзу або затримці повторної спроби). При спрацюванні події часу система переводить `ORDER` у `Cancelled_Expired` та повертає зарезервований товар у `stock_quantity`.
5. **Обробка результату платежу:**
   - *Розгалуження 3 (`Результат від PaymentGateway`):* Якщо отримано `Payment_Rejected` (`REQ-04`), замовлення залишається у `Pending_Payment` із активним резервом, а покупець може повторити оплату іншою карткою або відмовитися від замовлення (зі скасуванням `ORDER` у `Cancelled` та поверненням резерву).
6. **Паралельна гілка (`fork` / `join`) при успішній оплаті:**
   - Після отримання сигналу `Success` потік розпаралелюється (`fork`): в одній гілці оновлюється статус `ORDER` на `Processing` і фіксується запис про оплату в `PAYMENT`, а в другій — остаточно списується зарезервований залишок `PRODUCT_ITEM`.
   - Після синхронізації гілок (`join`) клієнт отримує фінальне підтвердження оплати та чек.

## 4. Обмін повідомленнями та подіями (Message & Event Flow)
| Повідомлення / Подія | Відправник | Отримувач | Реакція на подію / повідомлення |
| :--- | :--- | :--- | :--- |
| `submitOrder` | `RegisteredCustomer` | `System` | Перевірка залишків `PRODUCT_ITEM` або повернення відмови `InsufficientStock`. |
| `executeTransaction` | `System` | `PaymentGateway` | Ініціація карткової транзакції на суму замовлення (лише при виборі онлайн-оплати). |
| `Success` | `PaymentGateway` | `System` | Паралельне переведення `ORDER` у `Processing` із записом у `PAYMENT` та фінальне списання залишків. |
| `Payment_Rejected` | `PaymentGateway` | `System` | Збереження замовлення в `Pending_Payment` та перехід до вибору іншої картки або скасування зі зняттям резерву. |
| `Таймаут 30 хв (Pending_Payment)` | `System` (`SystemScheduler`) | `System` | Автоматичне скасування простроченого замовлення (`Cancelled_Expired`) та повернення `stock_quantity`. |

## 5. Критерії прийняття моделі (Acceptance Criteria)
- **AC-01 (Цілісність даних при створенні замовлення):** Позиції `ORDER_ITEM` фіксуються одночасно зі створенням `ORDER` у статусі `Pending_Payment` до етапу оплати відповідно до ER-моделі (`ORDER ||--|{ ORDER_ITEM`).
- **AC-02 (Підтримка післяплати — Сценарій 1 З2):** Діаграма містить розгалуження за способом оплати, де вибір післяплати веде до підтвердження замовлення в статусі `Pending_Payment` без виклику `PaymentGateway`.
- **AC-03 (Досяжність таймауту 30 хв — `REQ-05`):** Подія часу 30 хв ініціюється фоновим планувальником для замовлень у `Pending_Payment` (незалежно від наявності відповіді шлюзу) і гарантує перехід у `Cancelled_Expired` та повернення резерву.
- **AC-04 (Цикл повторної оплати та зняття резерву — Сценарій 4 З2):** Після сигналу `Payment_Rejected` додано розгалуження `Спробувати іншу картку?`: вибір «Так» повертає потік до введення картки (під дією спільного 30-хвилинного таймера резерву), а вибір «Ні» переводить `ORDER` у `Cancelled` і повертає `stock_quantity` через `ReleaseStock`.
- **AC-05 (Змістовна паралельність):** Блок `fork` / `join` після `Success` розпаралелює незалежні дії (оновлення `ORDER` + запис `PAYMENT` та остаточне списання залишків `PRODUCT_ITEM`).
- **AC-06 (Коректність нотації Теми 9):** Міжкомпонентні сигнали та подія часу оформлені фігурами сигналів (`>...]` у Mermaid), а в доріжці `RegisteredCustomer` відсутні тривіальні дії «Отримати...».

## 6. Візуальне представлення діаграми діяльності (`process.mmd`)

```mermaid
%%{init: {'theme': 'dark'}}%%
flowchart TD
    %% Початковий вузол
    Start((Початок)) --> InitCheckout[Ініціювати оформлення замовлення]

    subgraph RegisteredCustomer [Покупець / RegisteredCustomer]
        InitCheckout
        PayMethod{Спосіб оплати?}
        ViewCODConfirm[Переглянути підтвердження замовлення Pending_Payment]
        EnterCard[Ввести дані картки]
        FixCart[Переглянути повідомлення про нестачу товару]
        RetryPay[Переглянути помилку оплати]
        RetryDecision{Спробувати іншу картку?}
        GetConfirm[Переглянути підтвердження оплати та чек]
    end

    subgraph System [Система / Order & Stock & Payment Services]
        CheckStock[Перевірити stock_quantity у PRODUCT_ITEM]
        IsStockOk{Товару достатньо?}
        ReserveAndCreate[Створити ORDER = Pending_Payment, ORDER_ITEM та зарезервувати залишки]
        SendPayReq>"Надіслати executeTransaction"]
        Timer30m>"Подія часу: Таймаут 30 хв у Pending_Payment (REQ-05)"]
        CancelTimeout[Таймаут REQ-05: Змінити ORDER на Cancelled_Expired]
        CancelRejected[Відмова покупця: Змінити ORDER на Cancelled]
        ReleaseStock[Повернути залишки до stock_quantity]
        RecvSuccess>"Отримано Success"]
        RecvRejected>"Отримано Payment_Rejected"]
        ForkSuccess[[fork]]
        SavePaymentAndOrder[Оновити ORDER = Processing та зафіксувати PAYMENT]
        CommitStock[Списати зарезервований залишок у PRODUCT_ITEM]
        JoinSuccess[[join]]
        NotifyConfirm[Сформувати підтвердження замовлення]
    end

    subgraph PaymentGateway [Зовнішня платіжна система / PaymentGateway]
        ProcessGateway[Обробити транзакцію за карткою]
        GatewayDecision{Транзакція успішна?}
    end

    %% Потік виконання та обмін повідомленнями
    InitCheckout -->|submitOrder| CheckStock
    CheckStock --> IsStockOk

    %% Гілка 1: Нестача товару (REQ-02)
    IsStockOk -->|Ні / InsufficientStock| FixCart
    FixCart --> EndFailStock((Кінець))

    %% Гілка 2: Резервування та вибір способу оплати (Сценарій 1a / 1b)
    IsStockOk -->|Так| ReserveAndCreate
    ReserveAndCreate --> PayMethod

    %% Гілка 2а: Післяплата (замовлення лишається в Pending_Payment)
    PayMethod -->|Післяплата| ViewCODConfirm
    ViewCODConfirm --> EndCOD((Кінець))

    %% Гілка 2б: Онлайн-оплата
    PayMethod -->|Онлайн-оплата| EnterCard
    EnterCard --> SendPayReq
    SendPayReq --> ProcessGateway
    ProcessGateway --> GatewayDecision

    %% Гілка 3: Таймаут 30 хв для Pending_Payment (REQ-05)
    EnterCard -.->|Очікування оплати| Timer30m
    Timer30m --> CancelTimeout
    CancelTimeout --> ReleaseStock
    ReleaseStock --> EndTimeout((Кінець))

    %% Гілка 4: Відповідь шлюзу — цикл повторної оплати або скасування зі зняттям резерву (REQ-04)
    GatewayDecision -->|Ні| RecvRejected
    RecvRejected --> RetryPay
    RetryPay --> RetryDecision
    RetryDecision -->|Так / Повторити оплату| EnterCard
    RetryDecision -->|Ні / Скасувати| CancelRejected
    CancelRejected --> ReleaseStock

    %% Гілка 5: Успішна оплата + паралельна гілка (fork / join)
    GatewayDecision -->|Так| RecvSuccess
    RecvSuccess --> ForkSuccess
    ForkSuccess --> SavePaymentAndOrder
    ForkSuccess --> CommitStock
    SavePaymentAndOrder --> JoinSuccess
    CommitStock --> JoinSuccess

    JoinSuccess --> NotifyConfirm
    NotifyConfirm -->|200 OK / Підтвердження| GetConfirm
    GetConfirm --> EndSuccess((Кінець))

    %% Стилізація початкового та кінцевих вузлів
    style Start fill:#1f6feb,stroke:#58a6ff,color:#fff
    style EndSuccess fill:#238636,stroke:#3fb950,color:#fff
    style EndCOD fill:#238636,stroke:#3fb950,color:#fff
    style EndFailStock fill:#da3633,stroke:#f85149,color:#fff
    style EndTimeout fill:#d29922,stroke:#e3b341,color:#fff
