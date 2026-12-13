# Лабораторна робота 1. Робота з СУБД PostgreSQL та основи SQL

## Загальна інформація

**Здобувач освіти:** [Шавирін Ярослав Олексійович]
**Група:** [ІПЗ-31]
**Обраний рівень складності:** [2]

## Виконання завдань

### Список таблиць

# РІВЕНЬ 1

```sql
-- 1)  Отримати всі записи з таблиці customers
SELECT *
FROM customers;

```

Результат: Отримано 15 записів клієнтів, включаючи як фізичних осіб, так і юридичні особи з різних міст України.

![alt text](1/image-5.png)

...


```sql
-- 2) Вивести тільки назви товарів і їхні ціни з таблиці
SELECT product_name, unit_price
FROM products;
```

Результат: Виведено всього 25 назв товарів, їхні ціни

![alt text](1/image-7.png)

![alt text](1/image-8.png)

...


```sql
-- 3. Показати контактні дані співробітників
SELECT first_name, last_name, phone, email
FROM employees;
```
Результат: Отримано контакти (ім'я, прізвище, телефон та робочу пошту) всіх 8 співробітників магазину без зайвих службових даних.


![alt text](1/image-9.png)

...

```sql
-- 4. Знайти всіх клієнтів з міста Київ
SELECT *
FROM customers
WHERE city = 'Київ';
```

Результат: Знайдено 4 клієнтів із Києва (1 фізичну особу та 3 компанії).

![alt text](1/image-10.png)

...

```sql
-- 5. Вивести товари, які коштують більше 25 000 грн
SELECT product_name, unit_price
FROM products
WHERE unit_price > 25000;
```

Результат: Відібрано 13 товарів преміум-сегменту (флагманські смартфони, ноутбуки, телевізори, холодильник та планшет), ціна яких перевищує 25 000 грн.

![alt text](1/image-11.png)

...

```sql
-- 6. Показати всі замовлення зі статусом 'delivered'
SELECT *
FROM orders
WHERE order_status = 'delivered';
```

Результат: Отримано 26 успішно доставлених замовлень за період із січня по липень 2024 року (5 поточних замовлень зі статусами processing, pending та shipped відфільтровані).

![alt text](1/image-12.png)

![alt text](1/image-13.png)
...

```sql
-- 7. Знайти співробітників, у назві посади яких є слово «продаж»
SELECT first_name, last_name, title
FROM employees
WHERE title ILIKE '%продаж%';
```

Результат: Знайдено 3 співробітників відділу продажів (усі на посаді «Менеджер з продажу» в Києві, Львові та Харкові).

![alt text](1/image-14.png)

...

```sql
-- 8. Відсортувати товари за зростанням ціни
SELECT product_id, product_name, unit_price
FROM products
ORDER BY unit_price ASC;
```

Результат: Усі 25 товарів вибудувані від мінімальної ціни (699.00 грн) до максимальної (62 999.00 грн).

![alt text](1/image-15.png)

![alt text](1/image-16.png)
...

```sql
-- 9. Показати клієнтів в алфавітному порядку за іменем контактної особи
SELECT customer_id, contact_name, company_name, city, phone
FROM customers
ORDER BY contact_name ASC;
```

Результат: Усіх 15 клієнтів відсортовано за алфавітом за полем contact_name (від «Білоус Дмитро Сергійович» до «Шевченко Віктор Олександрович»).

![alt text](1/image-17.png)

...

```sql
-- 10. Вивести замовлення від найновіших до найстаріших
SELECT order_id, customer_id, order_date, order_status, ship_city
FROM orders
ORDER BY order_date DESC;
```

Результат: Отримано хронологічний список із 31 замовлення у зворотному порядку — від серпневих замовлень 2024 року до січневих.

![alt text](1/image-18.png)

![alt text](1/image-19.png)

...

```sql
-- 11. Показати перші 10 найдорожчих товарів
SELECT product_name, unit_price
FROM products
ORDER BY unit_price DESC
LIMIT 10;
```

Результат: Виведено топ-10 найдорожчих позицій магазину в діапазоні від 62 999.00 грн до 29 999.00 грн.

![alt text](1/image-20.png)

...

```sql
-- 12. Вивести 5 останніх замовлень (за датою)
SELECT order_id, customer_id, order_date, order_status, ship_name
FROM orders
ORDER BY order_date DESC
LIMIT 5;
```

Результат: Отримано 5 останніх за датою замовлень (усі оформлені в серпні 2024 року та перебувають на різних етапах виконання).

![alt text](1/image-21.png)

...

```sql
-- 13. Отримати перших 8 клієнтів в алфавітному порядку
SELECT customer_id, contact_name, company_name, city, email
FROM customers
ORDER BY contact_name ASC
LIMIT 8;
```

Результат: Виведено перші 8 записів клієнтів з алфавітного списку (від літери «Б» до літери «М»).

![alt text](1/image-22.png)

...

# РІВЕНЬ 2

```sql
-- 1. Знайти всіх клієнтів, чиї імена починаються на "Іван"
SELECT customer_id, contact_name, city, phone, email
FROM customers
WHERE contact_name LIKE 'Іван%';
```

Результат: За точним шаблоном 'Іван%' (початок рядка) записів не знайдено, адже в базі ПІБ записані у форматі «Прізвище Ім'я По батькові».

![alt text](1/image-23.png)

...

```sql
-- 2. Вивести товари, в назві яких є слово "phone" або "телефон"
SELECT product_id, product_name, unit_price
FROM products
WHERE product_name ILIKE '%phone%'
   OR product_name ILIKE '%телефон%';
```

Результат: Знайдено 1 товар (iPhone 15 128GB Чорний), у назві якого міститься підрядок phone.

![alt text](1/image-24.png)

...

```sql
-- 3. Самостійно: 3 власні запити з LIKE (початок, кінець, містить)

-- А) Початок рядка (LIKE 'Samsung%') — товари бренду Samsung:
SELECT product_id, product_name, unit_price
FROM products
WHERE product_name LIKE 'Samsung%';

-- Результат: Виведено 4 товари, назва яких починається з Samsung.

-- Б) Кінець рядка (ILIKE '%gmail.com') — клієнти з поштою Gmail:
SELECT customer_id, contact_name, email
FROM customers
WHERE email ILIKE '%gmail.com';

-- Результат: Знайдено 5 клієнтів, чия електронна пошта закінчується на @gmail.com.

-- В) Містить підрядок (ILIKE '%менеджер%') — співробітники-менеджери:
SELECT employee_id, first_name, last_name, title
FROM employees
WHERE title ILIKE '%менеджер%';

-- Результат: Отримано список із 5 співробітників, посада яких містить слово «менеджер».

```

![alt text](1/image-25.png)

![alt text](1/image-26.png)

![alt text](1/image-27.png)

...

```sql
-- 4. Знайти товари дорожчі за 15000 грн і дешевші за 50000 грн
SELECT product_id, product_name, unit_price
FROM products
WHERE unit_price > 15000 AND unit_price < 50000;
```

Результат: Відібрано 14 товарів середнього та верхнього цінового сегментів у заданих межах.

![alt text](1/image-28.png)


...

```sql
-- 5. Вивести клієнтів з Києва або Львова, які є юридичними особами
SELECT customer_id, company_name, contact_name, city, customer_type
FROM customers
WHERE (city = 'Київ' OR city = 'Львів')
  AND customer_type = 'company';
```

Результат: Знайдено 3 компанії-клієнти з Києва; юридичних осіб зі Львова в таблиці немає.

![alt text](1/image-29.png)

...

```sql
-- 6. Самостійно: 4 власні запити з комбінаціями логічних операторів

-- 1) Товари в наявності (units_in_stock > 20) або недорогі (unit_price < 5000), але не зняті з виробництва (NOT discontinued):

SELECT product_id, product_name, unit_price, units_in_stock
FROM products
WHERE (units_in_stock > 20 OR unit_price < 5000)
  AND NOT discontinued;

-- Результат: Отримано 4 активні товари з великим залишком на складі або низькою ціною.

-- 2) Замовлення, доставлені через «Нова Пошта» або «УкрПошта», з вартістю доставки понад 150 грн:
SELECT order_id, ship_via, freight, ship_city, order_status
FROM orders
WHERE (ship_via = 'Нова Пошта' OR ship_via = 'УкрПошта')
  AND freight > 150;

-- Результат: Знайдено 8 замовлень із підвищеною вартістю доставки обраними службами.

-- 3) Співробітники з Києва із зарплатою вище 25000 грн, які не є генеральним директором:
SELECT employee_id, first_name, last_name, title, salary
FROM employees
WHERE city = 'Київ'
  AND salary > 25000
  AND NOT (title = 'Генеральний директор');

-- Результат: Виведено 2 керівних/ключових фахівців у Києві з зарплатою понад 25 000 грн, окрім гендиректора.

-- 4) Клієнти не з Харкова та не з Одеси, зареєстровані у 2023 році:
SELECT customer_id, contact_name, city, registration_date
FROM customers
WHERE NOT (city = 'Харків' OR city = 'Одеса')
  AND registration_date >= '2023-01-01'
  AND registration_date <= '2023-12-31';

-- Результат: Відібрано 9 клієнтів із західного, центрального та дніпровського регіонів, які приєдналися у 2023 році.
```

![alt text](1/image-30.png)

![alt text](1/image-31.png)

![alt text](1/image-32.png)

![alt text](1/image-33.png)

...

```sql
-- 7. Вивести клієнтів з міст Київ, Харків, Одеса, Дніпро
SELECT customer_id, contact_name, city, phone, email
FROM customers
WHERE city IN ('Київ', 'Харків', 'Одеса', 'Дніпро');
```

Результат: Знайдено 12 клієнтів із чотирьох зазначених міст.

![alt text](1/image-34.png)

...

```sql
-- 8. Знайти товари в ціновому діапазоні від 10000 до 30000 грн
SELECT product_id, product_name, unit_price
FROM products
WHERE unit_price BETWEEN 10000 AND 30000;
```

Результат: Отримано 10 товарів у діапазоні від 10 000 до 30 000 грн.

![alt text](1/image-35.png)

...

```sql
-- 9. Самостійно: по 2 запити для кожного оператора (IN, BETWEEN, IS NULL / IS NOT NULL)

-- 1) IN — запит 1 (замовлення зі статусами 'pending' або 'processing'):
SELECT order_id, customer_id, order_date, order_status
FROM orders
WHERE order_status IN ('pending', 'processing');

-- Результат: Виведено 4 незавершені замовлення, які ще очікують обробки або перебувають у процесі.

-- 2) IN — запит 2 (товари з категорій 1 — Смартфони та 6 — Ігрові консолі):
SELECT product_id, product_name, category_id, unit_price
FROM products
WHERE category_id IN (1, 6);

-- Результат: Отримано 8 позицій з категорій смартфонів та ігрових консолей.

-- 3) BETWEEN — запит 1 (замовлення за перше півріччя 2024 року):
SELECT order_id, customer_id, order_date, order_status
FROM orders
WHERE order_date BETWEEN '2024-01-01' AND '2024-06-30';

-- Результат: Знайдено 22 замовлення, оформлені з січня по червень 2024 року.

-- 4) BETWEEN — запит 2 (співробітники із зарплатою від 22000 до 35000 грн):
SELECT employee_id, first_name, last_name, title, salary
FROM employees
WHERE salary BETWEEN 22000 AND 35000;

-- Результат: Виведено 6 співробітників, чия зарплата потрапляє в інтервал від 22 000 до 35 000 грн включно.

-- 5) IS NULL — запит 1 (замовлення, які ще не відправлені — shipped_date IS NULL):
SELECT order_id, customer_id, order_date, shipped_date, order_status
FROM orders
WHERE shipped_date IS NULL;

-- Результат: Знайдено 4 замовлення без дати відправлення.

-- 6) IS NOT NULL — запит 2 (клієнти, які вказали назву компанії — company_name IS NOT NULL):
SELECT customer_id, company_name, contact_name, city
FROM customers
WHERE company_name IS NOT NULL;

-- Результат: Виведено 6 корпоративних клієнтів із заповненою назвою компанії.
```
![alt text](1/image-36.png)

![alt text](1/image-37.png)

![alt text](1/image-38.png)
![alt text](1/image-39.png)

![alt text](1/image-40.png)

![alt text](1/image-41.png)

![alt text](1/image-42.png)
...

```sql
-- 10. Комбінування умов (5 складних запитів)

-- 1) LIKE + AND / OR: ігрові пристрої або телевізори з ціною понад 20 000 грн
SELECT product_id, product_name, unit_price
FROM products
WHERE (product_name ILIKE '%OLED%' OR product_name ILIKE '%QLED%' OR product_name ILIKE '%Mini LED%')
  AND unit_price > 20000;

-- Результат: Знайдено 4 сучасні телевізори дорожчі за 20 000 грн.

-- 2) BETWEEN + IN: доставлені замовлення у великі міста за лютий–квітень 2024 року
SELECT order_id, ship_city, order_date, freight
FROM orders
WHERE order_date BETWEEN '2024-02-01' AND '2024-04-30'
  AND ship_city IN ('Київ', 'Львів', 'Одеса')
  AND order_status = 'delivered';

-- Результат: Відібрано 7 доставлених у лютому–квітні 2024 року замовлень у Київ, Львів та Одесу.   

-- 3) LIKE + IS NOT NULL: корпоративні клієнти з поштою у домені .ua
SELECT customer_id, company_name, contact_name, email
FROM customers
WHERE company_name IS NOT NULL
  AND email LIKE '%.ua';

-- Результат: Підтверджено наявність пошти .ua у всіх 6 компаній-клієнтів.

-- 4) BETWEEN + OR + NOT: товари з ціною 15 000–35 000 грн, але не смартфони (category_id <> 1)
SELECT product_id, product_name, category_id, unit_price
FROM products
WHERE unit_price BETWEEN 15000 AND 35000
  AND NOT (category_id = 1);

-- Результат: Отримано 8 товарів у ціновому діапазоні 15 000–35 000 грн, виключаючи категорію смартфонів.

-- 5) IN + IS NULL + AND: замовлення в процесі (processing або pending) з вартістю доставки від 100 до 500 грн і ще не відправлені
SELECT order_id, customer_id, order_date, freight, order_status
FROM orders
WHERE order_status IN ('pending', 'processing')
  AND freight BETWEEN 100 AND 500
  AND shipped_date IS NULL;

-- Результат: Знайдено 4 невідправлені замовлення з доставкою в межах 100–500 грн.
```
![alt text](1/image-43.png)

![alt text](1/image-44.png)

![alt text](1/image-45.png)

![alt text](1/image-46.png)

![alt text](1/image-47.png)
...

```sql
-- 11. Складне сортування та пагінація

-- 1) Сортування за кількома полями — 1: клієнти за містом (А–Я) та датою реєстрації (від новіших)
SELECT customer_id, contact_name, city, registration_date
FROM customers
ORDER BY city ASC, registration_date DESC;

-- Результат: Отримано список клієнтів із двоступеневим сортуванням за містом та датою реєстрації.

-- 2) Сортування за кількома полями — 2: товари за залишком на складі (спадання) та ціною (зростання)
SELECT product_id, product_name, units_in_stock, unit_price
FROM products
ORDER BY units_in_stock DESC, unit_price ASC;

-- Результат: Каталог відсортовано спочатку за кількістю на складі, а при рівних залишках — за ціною.

-- 3) Сортування за кількома полями — 3: замовлення за статусом та датою замовлення (спадання)
SELECT order_id, order_status, order_date, ship_city
FROM orders
ORDER BY order_status ASC, order_date DESC;

-- Результат: Замовлення впорядковано за статусом виконання та датою створення.

-- 4) Пагінація з OFFSET — 1: друга сторінка товарів (по 5 товарів на сторінку, пропущено перші 5)
SELECT product_id, product_name, unit_price
FROM products
ORDER BY product_id ASC
LIMIT 5 OFFSET 5;

-- Результат: Виведено другу сторінку товарів (рядки з 6-го по 10-й).

-- 5) Пагінація з OFFSET — 2: третя сторінка клієнтів (по 4 клієнти на сторінку, пропущено перші 8)
SELECT customer_id, contact_name, city, email
FROM customers
ORDER BY customer_id ASC
LIMIT 4 OFFSET 8;

-- Результат: Отримано третю сторінку списку клієнтів (рядки з 9-го по 12-й).
```
![alt text](1/image-48.png)

![alt text](1/image-49.png)
![alt text](1/image-50.png)

![alt text](1/image-51.png)
![alt text](1/image-52.png)

![alt text](1/image-53.png)

![alt text](1/image-54.png)

## Висновки

**Самооцінка**: 4

**Обгрунтування**: Під час роботи з 1-м та 2-м рівнями, я освоїв базові та проміжні вибірки в SQL, тому я вважаю що я заслуговую оцінку 4.
