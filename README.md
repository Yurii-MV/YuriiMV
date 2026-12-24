# YuriiMV — мобільний каталог послуг і приймання замовлень

## Структура
- `index.html` — адаптивний сайт, каталог, категорії, пошук, сортування, пагінація, кошик та checkout.
- `Code.gs` — Google Apps Script API для публічного каталогу та приватного створення замовлень.

## Важливо перед запуском
Сайт побудований під структуру завантаженої книги:
- `cities(city_id, city_name, country)`
- `service_categories(category_id, category_name, description)`
- `services(service_id, service_name, category_id, unit_type, current_price, is_active)`
- `clients(client_id, company_name, contact_person, email, phone, city_id, created_at)`
- `orders(order_id, client_id, order_date, status, notes, order_total)`
- `order_items(order_item_id, order_id, service_id, quantity, unit_price_at_purchase, line_total)`

Аркуші та заголовки колонок мають збігатися точно. Дані `clients`, `orders`, `order_items` не публікуються в API каталогу.

## Підключення Google Sheets
1. Завантажте `База даних - послуги.xlsx` на Google Drive і відкрийте як Google Таблицю (або використайте вже створену таблицю).
2. Скопіюйте ID таблиці з URL: `https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit`.
3. Відкрийте Extensions → Apps Script.
4. Замініть вміст редактора кодом із `Code.gs`.
5. У `SPREADSHEET_ID` вставте ID таблиці.
6. Збережіть проєкт. Deploy → New deployment → Web app.
7. Execute as: Me. Who has access: Anyone. Розгортайте лише код, якому довіряєте: endpoint створення замовлень буде публічно доступний.
8. Скопіюйте URL Web app, який закінчується на `/exec`.
9. У `index.html` задайте `const API_URL = 'https://script.google.com/macros/s/.../exec';`.
10. Опублікуйте `index.html` на GitHub Pages.

## API
- `GET ?action=catalog` повертає тільки активні послуги, категорії та міста.
- `POST` з JSON `action: createOrder` записує/оновлює клієнта, створює замовлення зі статусом `Нове` та рядки `order_items`.
- Ціна та сума повторно обчислюються на сервері з актуального `services.current_price`; ціна фіксується в `unit_price_at_purchase`.
- Кількість може бути дробовою (наприклад 1.5 години) від 0.01 до 10 000 одиниць.

## Тестування
Спочатку тестуйте на копії таблиці, не на робочій базі. Перевірте:
1. Відкриття каталогу та показ лише `is_active = TRUE`.
2. Зміну ціни й додавання послуги — сайт має оновити каталог (період оновлення 5 хвилин; перезавантаження сторінки оновлює одразу).
3. Додавання кількох послуг у кошик і зміну кількості.
4. Відхилення замовлення без контактної особи, без Email і телефону, з неактивною послугою або некоректною кількістю.
5. Створення клієнта, замовлення та всіх позицій у відповідних аркушах.
6. Зміну ціни після замовлення — старий `unit_price_at_purchase` має залишитися незмінним.

## Обмеження першої версії
- Немає кабінету адміністратора, онлайн-оплати, CAPTCHA, email/Telegram-сповіщень або автоматичного керування статусами.
- Публічний Apps Script endpoint має базову валідацію та блокування паралельних записів, але це не повноцінний антиспам-захист. Перед активним комерційним запуском варто додати CAPTCHA/обмеження частоти та перевірку згоди з політикою конфіденційності.
- Після зміни коду Apps Script потрібно створити нову версію deployment.
