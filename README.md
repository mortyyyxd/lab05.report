# Лабораторна робота №05
## Керування БД, оптимізація продуктивності та автоматизація

**Виконав:** Пахольчук Максим, група ІПЗ-33
**Рівень виконання:** 3

---

## 0. Середовище та тестові дані

- СУБД: PostgreSQL 16.16 (Ubuntu), база `company_db`.
- Схема: `users(user_id, username, email, status, created_at)` та `orders(order_id, user_id → users, order_date, total_amount)`.
- Тестові дані: **100 000** користувачів і **500 000** замовлень (генерація `generate_series`, як у методичці), після цього `ANALYZE`.
- Для відтворюваності порівнянь у сеансі встановлено `SET max_parallel_workers_per_gather = 0;` (щоб плани були без паралельних вузлів і порівнювались «чисто»).
- Усі замірки зроблено командою `EXPLAIN (ANALYZE, BUFFERS)`. Абсолютні значення часу залежать від машини, важливі відносні зміни та типи планів.

```sql
CREATE TABLE users (
    user_id    SERIAL PRIMARY KEY,
    username   VARCHAR(50)  NOT NULL UNIQUE,
    email      VARCHAR(100) NOT NULL,
    status     VARCHAR(20)  NOT NULL DEFAULT 'active',
    created_at TIMESTAMP    NOT NULL DEFAULT NOW()
);
CREATE TABLE orders (
    order_id     SERIAL PRIMARY KEY,
    user_id      INTEGER NOT NULL REFERENCES users(user_id),
    order_date   TIMESTAMP NOT NULL DEFAULT NOW(),
    total_amount NUMERIC(10,2) NOT NULL
);
```

---

# Рівень 1

## 1. Аналіз продуктивності трьох запитів (до оптимізації)

На початковому етапі в таблицях є лише індекси первинних ключів і `UNIQUE (username)`. Для зовнішнього ключа `orders.user_id` PostgreSQL індекс автоматично **не створює**.

### Запит 1 — активність нових користувачів (JOIN + GROUP BY + HAVING + ORDER BY)

```sql
SELECT u.username, COUNT(o.order_id) AS order_count, SUM(o.total_amount) AS total_spent
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
WHERE u.created_at > NOW() - INTERVAL '30 days'
GROUP BY u.user_id, u.username
HAVING COUNT(o.order_id) > 2
ORDER BY total_spent DESC;
```

Ключові рядки плану:

```
Sort  (actual time=138.683..139.015 rows=2592)
  -> HashAggregate  (actual time=134.894..137.271 rows=2592)
       -> Hash Right Join  (actual time=16.254..122.636 rows=14881)
            -> Seq Scan on orders o  (actual time=0.024..45.715 rows=500000)   Buffers: shared hit=3185
            -> Hash
                 -> Seq Scan on users u  (actual time=0.013..15.627 rows=3003)
                      Filter: (created_at > (now() - '30 days'::interval))
                      Rows Removed by Filter: 96997
Execution Time: 139.669 ms
```

Висновок: двічі виконується Sequential Scan — по `users` (відкидається 96 997 рядків із 100 000) і по всій таблиці `orders` (500 000 рядків, щоб потім з’єднати лише ~15 000).

### Запит 2 — найбільші замовлення (фільтр + сортування + LIMIT)

```sql
SELECT order_id, user_id, order_date, total_amount
FROM orders
WHERE total_amount > 4990
ORDER BY total_amount DESC
LIMIT 20;
```

```
Limit
  -> Sort  (Sort Method: top-N heapsort  Memory: 27kB)
       -> Seq Scan on orders  (actual time=0.027..57.318 rows=957)
            Filter: (total_amount > '4990'::numeric)
            Rows Removed by Filter: 499043
Execution Time: 57.860 ms
```

Висновок: для 20 потрібних рядків прочитано всю таблицю (3185 буферів) і відсортовано відфільтровані 957 рядків.

### Запит 3 — замовлення конкретного користувача (JOIN за зовнішнім ключем)

```sql
SELECT u.username, u.email, o.order_id, o.order_date, o.total_amount
FROM orders o
JOIN users u ON u.user_id = o.user_id
WHERE o.user_id = 4242
ORDER BY o.order_date DESC;
```

```
Sort
  -> Nested Loop
       -> Index Scan using users_pkey on users u   (actual time=0.008..0.014 rows=1)
       -> Seq Scan on orders o  (actual time=0.617..38.940 rows=14)
            Filter: (user_id = 4242)
            Rows Removed by Filter: 499986
Execution Time: 39.072 ms
```

Висновок: щоб знайти 14 замовлень, перечитується вся таблиця — класична ситуація «немає індексу на FK».

## 2. Створення індексів

```sql
CREATE INDEX idx_users_created_at ON users(created_at);        -- для WHERE у Запиті 1
CREATE INDEX idx_orders_user_id   ON orders(user_id);          -- для JOIN / WHERE у Запитах 1 і 3
CREATE INDEX idx_orders_amount    ON orders(total_amount DESC);-- для WHERE + ORDER BY у Запиті 2
ANALYZE;
```

### Результати після створення індексів (етап A)

| Запит | Було, мс | Стало, мс | Покращення | Зміна плану |
|---|---:|---:|---:|---|
| Q1 | 139.669 | 93.998 | 32.7 % | `Seq Scan on users` → `Bitmap Index Scan on idx_users_created_at` (2.9 мс замість 15.6 мс); `orders` усе ще читається повністю |
| Q2 | 57.860 | 0.062 | 99.9 % | `Seq Scan + Sort` → `Index Scan using idx_orders_amount` (індекс уже відсортований, читається лише 20 рядків) |
| Q3 | 39.072 | 0.106 | 99.7 % | `Seq Scan on orders` → `Bitmap Index Scan on idx_orders_user_id` |

Відсоток покращення рахувався як `(було − стало) / було × 100 %`.

### Додаткова оптимізація Запиту 1 (етап B — покриваючий індекс)

Після етапу A Запит 1 покращився лише на третину: оптимізатор і далі обирав Hash Join із повним скануванням `orders`, бо для кожного рядка треба було б ходити в таблицю за `order_id` і `total_amount`. Тому індекс `idx_orders_user_id` було замінено на **покриваючий** (`INCLUDE`), що містить усі потрібні запиту стовпці:

```sql
DROP INDEX idx_orders_user_id;
CREATE INDEX idx_orders_user_id ON orders(user_id) INCLUDE (order_id, total_amount);
VACUUM ANALYZE orders;   -- оновлює карту видимості, потрібну для Index Only Scan
```

```
Nested Loop Left Join  (actual time=0.545..16.197 rows=14881)
  -> Bitmap Heap Scan on users u  (rows=3003)
       -> Bitmap Index Scan on idx_users_created_at
  -> Index Only Scan using idx_orders_user_id on orders o  (loops=3003)
Execution Time: 22.742 ms
```

| Запит | Було, мс | Етап A, мс | Етап B, мс | Підсумкове покращення |
|---|---:|---:|---:|---:|
| Q1 | 139.669 | 93.998 | **22.742** | **83.7 %** |
| Q2 | 57.860 | 0.062 | 0.114 | 99.8 % |
| Q3 | 39.072 | 0.106 | 0.148 | 99.6 % |

(Невеликі коливання Q2 і Q3 між етапами — шум вимірювання на мілісекундних масштабах.)

### Обґрунтування індексів і їх вартість

| Індекс | Розмір | Для чого |
|---|---:|---|
| `idx_users_created_at` | 2.2 МБ | фільтр за датою реєстрації (Q1) |
| `idx_orders_user_id` (INCLUDE order_id, total_amount) | 15 МБ | JOIN за FK, пошук замовлень користувача, Index Only Scan для агрегатів (Q1, Q3) |
| `idx_orders_amount` | 11 МБ | фільтр і сортування за сумою (Q2) |

Ціна: кожен індекс сповільнює `INSERT/UPDATE/DELETE` і займає місце, тому індекси створювалися лише під виміряні проблемні запити.

## 3. Представлення (VIEW)

```sql
-- Просте: лише активні користувачі
CREATE VIEW active_users AS
SELECT user_id, username, email, created_at
FROM users
WHERE status = 'active';

-- Складне: агрегована статистика по користувачу
CREATE VIEW user_statistics AS
SELECT u.user_id, u.username,
       COUNT(DISTINCT o.order_id)        AS total_orders,
       COALESCE(SUM(o.total_amount), 0)  AS total_spent,
       MAX(o.order_date)                 AS last_order_date
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id
GROUP BY u.user_id, u.username;
```

Перевірка:

```
SELECT * FROM active_users LIMIT 3;
 user_id | username |       email        |         created_at
---------+----------+--------------------+----------------------------
       1 | user_1   | user_1@example.com | 2024-09-01 08:21:35.06824
       2 | user_2   | user_2@example.com | 2025-12-22 20:01:56.950624
       3 | user_3   | user_3@example.com | 2024-03-26 04:32:15.048746

SELECT * FROM user_statistics ORDER BY total_spent DESC LIMIT 3;
 user_id |  username  | total_orders | total_spent |      last_order_date
---------+------------+--------------+-------------+----------------------------
   48493 | user_48493 |           14 |    48783.87 | 2026-11-23 02:25:05.895258
   69726 | user_69726 |           14 |    48034.00 | 2026-07-09 17:34:30.030198
   40214 | user_40214 |           18 |    46475.64 | 2026-10-27 13:01:10.328178
```

## 4. Тригер логування та валідації

Таблиця журналу:

```sql
CREATE TABLE audit_log (
    log_id     SERIAL PRIMARY KEY,
    table_name VARCHAR(50) NOT NULL,
    operation  VARCHAR(10) NOT NULL,
    record_id  INTEGER,
    old_values JSONB,
    new_values JSONB,
    changed_by VARCHAR(100),
    changed_at TIMESTAMP DEFAULT NOW()
);
```

Тригер логування вставки:

```sql
CREATE OR REPLACE FUNCTION log_user_insert() RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO audit_log (table_name, operation, record_id, new_values, changed_by)
    VALUES ('users', TG_OP, NEW.user_id, row_to_json(NEW)::jsonb, current_user);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_user_insert AFTER INSERT ON users
FOR EACH ROW EXECUTE FUNCTION log_user_insert();
```

Тригер валідації email (потрібен також для рівня 2):

```sql
CREATE OR REPLACE FUNCTION validate_user_email() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.email !~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$' THEN
        RAISE EXCEPTION 'Invalid email format: %', NEW.email;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_validate_email BEFORE INSERT OR UPDATE ON users
FOR EACH ROW EXECUTE FUNCTION validate_user_email();
```

Тестування:

```
INSERT INTO users (username, email, status) VALUES ('test_user', 'test@example.com', 'active');
INSERT 0 1

INSERT INTO users (username, email, status) VALUES ('invalid_user', 'invalid-email', 'active');
ERROR:  Invalid email format: invalid-email
CONTEXT:  PL/pgSQL function validate_user_email() line 4 at RAISE

SELECT log_id, table_name, operation, record_id, new_values->>'username' AS username, changed_by
FROM audit_log ORDER BY log_id DESC LIMIT 5;
 log_id | table_name | operation | record_id | username  | changed_by
--------+------------+-----------+-----------+-----------+------------
      1 | users      | INSERT    |    100001 | test_user | postgres
```

Коректний запис додано й залоговано, некоректний відхилено, у журнал не потрапив (транзакція відкотилась).

## 5. Користувач з обмеженими правами

```sql
CREATE USER report_viewer WITH PASSWORD 'Rep0rt_v1ewer#2026';
GRANT CONNECT ON DATABASE company_db TO report_viewer;
GRANT USAGE   ON SCHEMA public TO report_viewer;
GRANT SELECT  ON users, orders TO report_viewer;
GRANT SELECT  ON user_statistics, active_users TO report_viewer;
```

Перевірка (підключення `psql -h localhost -U report_viewer -d company_db`):

```
SELECT username FROM active_users LIMIT 2;          -- OK (user_1, user_2)
INSERT INTO users (username, email) VALUES (...);   -- ERROR: permission denied for table users
UPDATE orders SET total_amount = 0 WHERE order_id = 1; -- ERROR: permission denied for table orders
DELETE FROM users WHERE user_id = 1;                -- ERROR: permission denied for table users
SELECT * FROM audit_log;                            -- ERROR: permission denied for table audit_log
```

Користувач може лише читати вказані таблиці й представлення; змінювати дані та бачити журнал аудиту не може.

---

# Рівень 2

## 6. Представлення з оновленням через правило (RULE)

```sql
CREATE VIEW user_contacts AS
SELECT user_id, username, email, status FROM users WHERE status <> 'deleted';

CREATE RULE user_contacts_update AS
ON UPDATE TO user_contacts DO INSTEAD
    UPDATE users SET email = NEW.email, status = NEW.status
    WHERE user_id = OLD.user_id;
```

Перевірка: спроба змінити одночасно `email` і `username`:

```
UPDATE user_contacts SET email = 'new@example.com', username = 'HACKED' WHERE user_id = 1;
UPDATE 1
SELECT user_id, username, email FROM users WHERE user_id = 1;
 user_id | username |      email
---------+----------+-----------------
       1 | user_1   | new@example.com
```

Правило пропустило лише зміну `email`/`status`, а `username` залишився незмінним — саме для такого контролю й використовують правила. У нових проєктах замість RULE краще застосовувати тригери `INSTEAD OF`.

## 7. Тригер валідації

Реалізовано в п. 4 (`trg_validate_email`, `BEFORE INSERT OR UPDATE`, виняток `RAISE EXCEPTION` з повідомленням про некоректне значення).

## 8. Повна система логування (INSERT / UPDATE / DELETE)

Спрощений тригер `trg_user_insert` видалено, щоб вставки не логувались двічі:

```sql
DROP TRIGGER trg_user_insert ON users;

CREATE OR REPLACE FUNCTION comprehensive_audit_log() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'DELETE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_values, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, OLD.user_id, row_to_json(OLD)::jsonb, current_user);
        RETURN OLD;
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_values, new_values, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, NEW.user_id, row_to_json(OLD)::jsonb, row_to_json(NEW)::jsonb, current_user);
        RETURN NEW;
    ELSIF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (table_name, operation, record_id, new_values, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, NEW.user_id, row_to_json(NEW)::jsonb, current_user);
        RETURN NEW;
    END IF;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_comprehensive_audit AFTER INSERT OR UPDATE OR DELETE ON users
FOR EACH ROW EXECUTE FUNCTION comprehensive_audit_log();
```

(На рівні 3 функцію переписано на `SECURITY DEFINER` + `session_user`, див. розділ 12.)

Перевірка послідовністю `INSERT → UPDATE → DELETE`:

```
 log_id | operation | table_name | record_id | old_status | new_status | changed_by
--------+-----------+------------+-----------+------------+------------+------------
      4 | DELETE    | users      |    100003 | inactive   |            | postgres
      3 | UPDATE    | users      |    100003 | active     | inactive   | postgres
      2 | INSERT    | users      |    100003 |            | active     | postgres
```

Для `UPDATE` зберігаються і старі, і нові значення (JSONB), для `INSERT` лише нові, для `DELETE` лише старі; також фіксуються назва таблиці, час (`changed_at`) та користувач.

## 9. Часткові індекси

```sql
CREATE INDEX idx_big_orders ON orders(order_date, user_id) WHERE total_amount > 4900;
CREATE INDEX idx_inactive_users_created ON users(created_at) WHERE status = 'inactive';
```

Для порівняння тимчасово створено повний індекс `idx_full_tmp ON orders(order_date, user_id)` (після вимірювання видалено).

**Запит:**

```sql
SELECT order_date, user_id FROM orders
WHERE total_amount > 4900 AND order_date >= NOW() - INTERVAL '90 days';
```

| | План | Час |
|---|---|---:|
| До (повний `idx_full_tmp` + `idx_orders_amount`) | `BitmapAnd` двох індексів → `Bitmap Heap Scan` | 6.568 мс |
| Після (`idx_big_orders`) | `Index Only Scan using idx_big_orders`, `Heap Fetches: 0` | 0.212 мс |

Покращення: **96.8 %** за часом (6 буферів замість ~990). Розмір індексу: **320 кБ** проти **15 МБ** повного — економія ≈ 98 %, а також менше накладних витрат на запис, бо індекс оновлюється лише для ~2 % замовлень.

Другий частковий індекс обслуговує запит `WHERE status = 'inactive' AND created_at > NOW() - INTERVAL '30 days'`: `Bitmap Index Scan on idx_inactive_users_created`, 0.749 мс, розмір індексу 456 кБ (у повного індексу по `created_at` — 2.2 МБ).

Обмеження: предикат часткового індексу мусить бути IMMUTABLE. Спроба з `NOW()`:

```
CREATE INDEX idx_bad ON orders(order_id) WHERE order_date > NOW() - INTERVAL '30 days';
ERROR:  functions in index predicate must be marked IMMUTABLE
```

Зауваження: запропонований у методичці індекс `WHERE status = 'active'` охоплює 80 % рядків, тож виграшу майже не дає. Часткові індекси ефективні для **рідкісних** значень (`inactive`, великі суми), тому використано саме їх.

## 10. Резервне копіювання та відновлення

```bash
pg_dump -U postgres -d company_db -F c -f backup_20261214.dump     # custom format (11.6 МБ)
pg_dump -U postgres -d company_db -f backup_company.sql            # plain SQL (31 МБ)

createdb -U postgres test_restore
pg_restore -U postgres -d test_restore backup_20261214.dump
```

Перевірка відповідності оригіналу та копії:

```
-- company_db                                -- test_restore
 users  | orders | audit                      users  | orders | audit
--------+--------+-------                    --------+--------+-------
 100001 | 500000 |     4                      100001 | 500000 |     4
```

Кількість рядків збігається, індекси `idx_*` (5 шт.) також відновлено.

---

# Рівень 3

## 11. Матеріалізоване представлення з автоматичним оновленням

```sql
CREATE MATERIALIZED VIEW daily_sales_summary AS
SELECT DATE(order_date) AS sale_date, COUNT(*) AS order_count,
       SUM(total_amount) AS daily_revenue, AVG(total_amount) AS average_order
FROM orders GROUP BY DATE(order_date);

CREATE UNIQUE INDEX idx_daily_sales_date ON daily_sales_summary(sale_date);

CREATE OR REPLACE FUNCTION refresh_daily_sales() RETURNS TRIGGER AS $$
BEGIN
    REFRESH MATERIALIZED VIEW CONCURRENTLY daily_sales_summary;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, pg_temp;

CREATE TRIGGER trg_refresh_sales AFTER INSERT OR UPDATE OR DELETE ON orders
FOR EACH STATEMENT EXECUTE FUNCTION refresh_daily_sales();
```

Унікальний індекс потрібен для `REFRESH ... CONCURRENTLY` (оновлення без блокування читання). `SECURITY DEFINER` дозволяє оновлювати представлення навіть користувачам, які не є його власниками.

Перевірка:

```
SELECT sale_date, order_count, daily_revenue FROM daily_sales_summary WHERE sale_date = CURRENT_DATE;
 2026-12-14 |          99 |     259985.71

INSERT INTO orders (user_id, order_date, total_amount) VALUES (1, NOW(), 999.00);

 2026-12-14 |         100 |     260984.71        -- +1 замовлення, +999.00
```

Це навчальне рішення: повне оновлення після кожного оператора на великих таблицях сповільнює запис; у реальних системах використовують розклад (`pg_cron`) або інкрементальну таблицю-підсумок.

## 12. Каскадні тригери

Бізнес-логіка: замовлення змінює підсумки користувача, а при досягненні порогу витрат користувач стає VIP; кожна зміна статусу потрапляє в журнал аудиту.

```
orders ──(trg_orders_to_totals)──▶ user_totals ──(trg_totals_to_vip)──▶ users ──(trg_comprehensive_audit)──▶ audit_log
```

```sql
CREATE TABLE user_totals (
    user_id      INTEGER PRIMARY KEY REFERENCES users(user_id) ON DELETE CASCADE,
    orders_count INTEGER       NOT NULL DEFAULT 0,
    total_spent  NUMERIC(12,2) NOT NULL DEFAULT 0
);
INSERT INTO user_totals (user_id, orders_count, total_spent)
SELECT user_id, COUNT(*), SUM(total_amount) FROM orders GROUP BY user_id;

-- Каскад 1: orders -> user_totals
CREATE OR REPLACE FUNCTION orders_to_totals() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO user_totals (user_id, orders_count, total_spent)
        VALUES (NEW.user_id, 1, NEW.total_amount)
        ON CONFLICT (user_id) DO UPDATE
        SET orders_count = user_totals.orders_count + 1,
            total_spent  = user_totals.total_spent + EXCLUDED.total_spent;
    ELSIF TG_OP = 'DELETE' THEN
        UPDATE user_totals SET orders_count = orders_count - 1,
               total_spent = total_spent - OLD.total_amount
        WHERE user_id = OLD.user_id;
    ELSIF TG_OP = 'UPDATE' THEN
        UPDATE user_totals SET total_spent = total_spent + NEW.total_amount - OLD.total_amount
        WHERE user_id = NEW.user_id;
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, pg_temp;

CREATE TRIGGER trg_orders_to_totals AFTER INSERT OR UPDATE OF total_amount OR DELETE ON orders
FOR EACH ROW EXECUTE FUNCTION orders_to_totals();

-- Каскад 2: user_totals -> users (статус 'vip' при витратах >= 50000)
CREATE OR REPLACE FUNCTION totals_to_vip() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.total_spent >= 50000 THEN
        UPDATE users SET status = 'vip' WHERE user_id = NEW.user_id AND status = 'active';
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, pg_temp;

CREATE TRIGGER trg_totals_to_vip AFTER INSERT OR UPDATE ON user_totals
FOR EACH ROW EXECUTE FUNCTION totals_to_vip();

-- Каскад 3: users -> audit_log (trg_comprehensive_audit). Функцію оновлено:
-- SECURITY DEFINER, щоб запис в audit_log не вимагав прав у користувача,
-- та session_user, щоб у журналі лишався реальний користувач, а не власник функції.
CREATE OR REPLACE FUNCTION comprehensive_audit_log() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'DELETE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_values, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, OLD.user_id, row_to_json(OLD)::jsonb, session_user);
        RETURN OLD;
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_values, new_values, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, NEW.user_id, row_to_json(OLD)::jsonb, row_to_json(NEW)::jsonb, session_user);
        RETURN NEW;
    ELSE
        INSERT INTO audit_log (table_name, operation, record_id, new_values, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, NEW.user_id, row_to_json(NEW)::jsonb, session_user);
        RETURN NEW;
    END IF;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, pg_temp;
```

Перевірка: користувач 48493 мав 48 783.87 і статус `active`; додаємо замовлення на 2000.00.

```
-- до
 user_id | status | orders_count | total_spent
   48493 | active |           14 |    48783.87

INSERT INTO orders (user_id, order_date, total_amount) VALUES (48493, NOW(), 2000.00);

-- після (один INSERT запустив увесь ланцюг)
 user_id | status | orders_count | total_spent
   48493 | vip    |           15 |    50783.87

SELECT log_id, operation, table_name, record_id, old_values->>'status', new_values->>'status'
FROM audit_log ORDER BY log_id DESC LIMIT 1;
      5 | UPDATE | users | 48493 | active | vip

SELECT order_count, daily_revenue FROM daily_sales_summary WHERE sale_date = CURRENT_DATE;
        101 |     262984.71          -- матеріалізоване представлення теж оновилось
```

## 13. Ієрархія ролей

| Роль | Успадковує | Права |
|---|---|---|
| `app_user` (звичайний користувач) | — | `CONNECT`, `USAGE` на схему, `SELECT` на `active_users`, `user_statistics`, `daily_sales_summary` |
| `app_moderator` | `app_user` | + `SELECT/INSERT/UPDATE/DELETE` на `users`, `orders`; `SELECT` на `audit_log`, `user_totals`; `USAGE` на послідовності |
| `app_admin` | `app_moderator` | + `ALL PRIVILEGES` на всі таблиці та послідовності, `CREATE` на схемі |

```sql
CREATE ROLE app_user NOLOGIN;
GRANT CONNECT ON DATABASE company_db TO app_user;
GRANT USAGE ON SCHEMA public TO app_user;
GRANT SELECT ON active_users, user_statistics, daily_sales_summary TO app_user;

CREATE ROLE app_moderator NOLOGIN;
GRANT app_user TO app_moderator;
GRANT SELECT, INSERT, UPDATE, DELETE ON users, orders TO app_moderator;
GRANT SELECT ON audit_log, user_totals TO app_moderator;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO app_moderator;

CREATE ROLE app_admin NOLOGIN;
GRANT app_moderator TO app_admin;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO app_admin;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO app_admin;
GRANT CREATE ON SCHEMA public TO app_admin;

ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO app_user;

CREATE USER viewer        WITH PASSWORD 'V1ewer#2026'     IN ROLE app_user;
CREATE USER moderator     WITH PASSWORD 'M0derator#2026'  IN ROLE app_moderator;
CREATE USER administrator WITH PASSWORD 'Adm1n#2026'      IN ROLE app_admin;
```

Права на послідовності для модератора обов’язкові: без `USAGE` на `SERIAL`-послідовності `INSERT` завершується помилкою. Паролі наведено лише для навчальної роботи.

Результати перевірки:

```
-- viewer
SELECT count(*) FROM active_users;      -- 80000
SELECT count(*) FROM orders;            -- ERROR: permission denied for table orders

-- moderator
UPDATE users SET email = 'mod_changed@example.com' WHERE user_id = 2;   -- UPDATE 1
INSERT INTO orders (user_id, total_amount) VALUES (2, 10.00);           -- INSERT 0 1
SELECT operation, changed_by FROM audit_log ORDER BY log_id DESC LIMIT 1; -- UPDATE | moderator
CREATE TABLE hack (id int);             -- ERROR: permission denied for schema public
DELETE FROM audit_log;                  -- ERROR: permission denied for table audit_log

-- administrator
CREATE TABLE admin_test (id int);       -- OK
DROP TABLE admin_test;                  -- OK
```

У `changed_by` записано `moderator` (а не власника функції) завдяки `session_user`.

## 14. Процедура автоматизованого обслуговування

```sql
CREATE TABLE IF NOT EXISTS maintenance_log (
    log_id SERIAL PRIMARY KEY,
    operation TEXT NOT NULL,
    executed_at TIMESTAMP DEFAULT NOW()
);

CREATE OR REPLACE PROCEDURE maintain_database()
LANGUAGE plpgsql
AS $$
DECLARE
    tbl RECORD;
BEGIN
    ANALYZE;  -- оновлення статистики оптимізатора

    FOR tbl IN SELECT schemaname, tablename FROM pg_tables WHERE schemaname = 'public'
    LOOP
        EXECUTE format('REINDEX TABLE %I.%I', tbl.schemaname, tbl.tablename);
    END LOOP;

    INSERT INTO maintenance_log (operation) VALUES ('ANALYZE + REINDEX');
    RAISE NOTICE 'Database maintenance completed successfully';
END;
$$;

CALL maintain_database();
```

Результат виконання на 500 000 замовлень (≈1.2 с):

```
NOTICE:  Database maintenance completed successfully
CALL
 log_id |     operation
      1 | ANALYZE + REINDEX
```

`VACUUM` у процедуру не включено: його не можна виконувати всередині блоку транзакції (за це відповідає autovacuum або `vacuumdb` за розкладом). Також `REINDEX TABLE` блокує запис у таблицю на час перебудови, тому на продуктивній системі його запускають у вікно обслуговування.

## 15. Моніторинг продуктивності

Налаштування: у `postgresql.conf` — `shared_preload_libraries = 'pg_stat_statements'`, перезапуск сервера, у БД — `CREATE EXTENSION pg_stat_statements;`.

Файл `monitor.sql`:

```sql
\echo === 1. Невикористані індекси (idx_scan = 0) ===
SELECT schemaname, relname AS table_name, indexrelname AS index_name, idx_scan AS index_scans,
       pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes WHERE idx_scan = 0 ORDER BY pg_relation_size(indexrelid) DESC;

\echo === 2. Використання всіх індексів ===
SELECT relname AS table_name, indexrelname AS index_name, idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes ORDER BY idx_scan DESC LIMIT 10;

\echo === 3. Співвідношення index/seq scan за таблицями ===
SELECT relname, seq_scan, idx_scan,
       round(100.0 * idx_scan / NULLIF(seq_scan + idx_scan, 0), 1) AS idx_scan_pct
FROM pg_stat_user_tables ORDER BY seq_scan DESC;

\echo === 4. Найповільніші запити ===
SELECT left(regexp_replace(query, '\s+', ' ', 'g'), 70) AS query, calls,
       round(total_exec_time::numeric, 1) AS total_ms,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       round(max_exec_time::numeric, 1) AS max_ms
FROM pg_stat_statements
WHERE query NOT ILIKE '%pg_stat%'
ORDER BY mean_exec_time DESC LIMIT 5;
```

Файл `monitor.sh`:

```bash
#!/bin/bash
# Використання: ./monitor.sh [база_даних] [користувач]
DB=${1:-company_db}
USER_=${2:-postgres}
psql -U "$USER_" -d "$DB" -f monitor.sql
```

Вивід скрипту (скорочено):

```
=== 1. Невикористані індекси (idx_scan = 0) ===
 table_name      | index_name           | index_scans | size
 orders          | orders_pkey          |           0 | 11 MB
 maintenance_log | maintenance_log_pkey |           0 | 16 kB

=== 2. Використання всіх індексів ===
 users  | users_pkey                 | 599358 | ...
 orders | idx_orders_user_id         |   6018 | ...
 orders | idx_orders_amount          |     11 | ...
 users  | idx_users_created_at       |      3 | ...
 orders | idx_big_orders             |      1 | ...
 users  | idx_inactive_users_created |      1 | ...

=== 3. Співвідношення index/seq scan за таблицями ===
 orders |  seq_scan 35 | idx_scan 6030   | 99.4 %
 users  |  seq_scan 22 | idx_scan 599364 | 100.0 %

=== 4. Найповільніші запити ===
 INSERT INTO orders (...) SELECT (random() ...   | 1 | 5322.1 мс (генерація 500 000 рядків)
 CALL maintain_database()                        | 1 | 1218.2 мс
 SELECT * FROM user_statistics ORDER BY total_spent DESC LIMIT $1 | 1 | 732.0 мс
```

Аналіз: індекси `idx_orders_user_id` і `users_pkey` використовуються найінтенсивніше; `orders_pkey` не використовувався жодного разу, бо запити звертались до замовлень не за `order_id` (залишати його потрібно — це первинний ключ). `user_statistics` виконується за ~0.7 с, оскільки агрегує всі 500 000 замовлень, тож для частих звернень до такої статистики доцільно використовувати таблицю `user_totals` або матеріалізоване представлення.

---

# Висновки та рекомендації

1. **Без індексів** усі три запити виконували повне сканування `orders` (500 000 рядків). Індекси на фільтрованих/з’єднуваних/сортованих стовпцях скоротили час точкових запитів із 39–58 мс до 0.06–0.15 мс (понад 99 %).
2. Для агрегуючого запиту Q1 простий індекс дав лише 32.7 %, а **покриваючий індекс** (`INCLUDE`) із `Index Only Scan` — **83.7 %**. Індекс варто підбирати під конкретний запит і перевіряти по плану, а не за принципом «індекс на кожен стовпець».
3. **Часткові індекси** на рідкісних підмножинах (великі замовлення, неактивні користувачі) були приблизно у 50 разів менші за повні та прискорили запит на 96.8 %; для умов із `NOW()` вони непридатні (потрібен IMMUTABLE-предикат).
4. Тригери автоматизують логування, валідацію та підтримку похідних даних (каскад `orders → user_totals → users → audit_log`), але збільшують вартість запису. Для тригерів, що змінюють таблиці з обмеженими правами, потрібен `SECURITY DEFINER` разом із `SET search_path`, а для коректного аудиту — `session_user`.
5. Права доступу слід видавати за принципом мінімальних привілеїв через ієрархію ролей без входу (`NOLOGIN`), а користувачам призначати відповідну роль; не забувати про права на послідовності.
6. Резервна копія `pg_dump -F c` успішно відновилась (кількість рядків і індекси збіглися). Для PITR потрібні базова копія (`pg_basebackup`) і архів WAL.
7. Рекомендується: запускати `maintain_database()` у вікно обслуговування, періодично перевіряти `monitor.sql` на невикористані індекси, а матеріалізоване представлення в промислових системах оновлювати за розкладом, а не тригером.

---

# Відповіді на контрольні запитання

1. **EXPLAIN vs EXPLAIN ANALYZE.** `EXPLAIN` лише показує оціночний план (запит не виконується) — безпечно для будь-яких запитів. `EXPLAIN ANALYZE` виконує запит і додає фактичний час та кількість рядків; для `INSERT/UPDATE/DELETE` його слід обгортати у `BEGIN ... ROLLBACK`.
2. **Типи індексів.** B-tree (за замовчуванням: `=`, `<`, `>`, `BETWEEN`, `ORDER BY`), Hash (лише `=`), GIN (повнотекстовий пошук, JSONB, масиви), GiST (геодані, діапазони, найближчі сусіди), SP-GiST (нерівномірні структури: префіксні дерева, квадродерева), BRIN (дуже великі таблиці з природною впорядкованістю, наприклад часові ряди).
3. **Часткові індекси** індексують лише рядки, що задовольняють умову. Найбільший виграш — коли умова вибирає невелику частку рядків (статус «неактивний», великі суми, непроцесовані записи) і запити містять той самий предикат.
4. **VIEW vs MATERIALIZED VIEW.** VIEW — збережений запит, виконується при кожному зверненні, дані завжди актуальні (`active_users`). MATERIALIZED VIEW зберігає результат фізично, швидкий, але потребує `REFRESH` (`daily_sales_summary`).
5. **Життєвий цикл тригера:** подія (INSERT/UPDATE/DELETE) → `BEFORE`-тригери (можуть змінити рядок або скасувати операцію) → виконання операції → перевірка обмежень → `AFTER`-тригери. `INSTEAD OF` замінює операцію над представленням.
6. **Обмеження прав** зменшує ризик витоку, помилкових змін і наслідків злому. PostgreSQL розрізняє рівні: кластер (атрибути ролей), база даних, схема, таблиця, стовпець (`GRANT SELECT (col)`), рядок (Row Level Security), функції, послідовності.
7. **Логічне vs фізичне копіювання.** Логічне (`pg_dump`) зберігає SQL-об’єкти й дані, переносне між версіями, дозволяє вибіркове відновлення, але повільніше на великих БД і не дає PITR. Фізичне (`pg_basebackup`, копія каталогу даних) швидше, підтримує інкрементальні копії й PITR, але прив’язане до версії та архітектури й відновлює кластер цілком.
8. **Каскадні тригери** — коли дія одного тригера спричиняє спрацювання інших. Приклад із роботи: замовлення → оновлення підсумків → присвоєння VIP-статусу → запис в аудит.
9. **Вплив індексів на DML.** Кожен індекс треба оновлювати при `INSERT/DELETE` і при `UPDATE` індексованих стовпців, тому запис сповільнюється, зростають розмір БД і обсяг обслуговування. Надмірна індексація шкодить, особливо якщо індекси не використовуються.
10. **PITR.** Потрібні: базова фізична копія (`pg_basebackup`), безперервне архівування WAL (`archive_mode = on`, `archive_command`). Для відновлення: розгорнути базову копію, задати `restore_command` і `recovery_target_time`, створити файл `recovery.signal` та запустити сервер.
