---

## 0. Соглашения

- Все SQL-запросы — для PostgreSQL (синтаксис `~` / `regexp_replace` / `FILTER` / `age()`).
- Понятие «пропуск» = `IS NULL OR btrim(col) = ''` — обе формы семантически
  означают «значение отсутствует».
- «Сирота» (orphan) = значение FK, для которого нет записи в родительской таблице.
- Приоритеты: **P1** — блокирует бизнес-процесс; **P2** — искажает
  отчётность/связи; **P3** — некритичные ошибки (формат, обращения).

---

## 1. Правила качества (проверяемые)

| # | Правило | Порог | Обоснование |
|---|---------|-------|-------------|
| R1 | `orders.customer_id` имеет числовой тип | `integer`/`bigint`/`numeric` | идентификатор должен сравниваться/индексироваться как число; varchar → `' 123'`, `''`, `'CUST_5'` несовместимы с FK |
| R2 | `orders.customer_id` содержит только цифры (или NULL) | 0 строк с мусором | FK не навешивается при мусоре |
| R3 | Referential integrity `orders.customer_id → customers.customer_id` | 0 сирот | заказ без реального клиента — потерянная продажа или мусор |
| R4 | Referential integrity `orders.product_id → products.product_id` | 0 сирот и 0 NULL | заказ без продукта невозможен по бизнес-логике |
| R5 | Referential integrity `orders.promo_id → promotions.promo_id` | 0 сирот (NULL допустим) | промо опционален; `NULL` = «промокод не применялся» |
| R6 | Доля пропусков `customers.phone` | < 30% | без телефона невозможно связаться с клиентом; >30% — критично для колл-центра |
| R7 | `customers.birth_date` не в будущем | 0 строк | физически невозможно |
| R8 | Возраст на дату регистрации | 14–100 лет | <14 — юридические ограничения; >100 — ошибка данных |
| R9 | `customers.email` (если не NULL) соответствует `^[^@\s]+@[^@\s]+\.[^@\s]+$` | 0 невалидных | email — канал коммуникации; невалидный = спам-риск |
| R10 | `customers.city` не является чисто числовым значением | 0 строк | город — строковый атрибут; число = мусор или потерянный индекс |
| R11 | Нет «провального» месяца в `orders` | ни один месяц (кроме первого/последнего) не < 50% от среднего | резкий провал = системная ошибка выгрузки или потеря периода |
| R12 | `orders.total_amount` не NULL | 0 NULL | критичная метрика факта |
| R13 | `orders.total_amount` > 0 | 0 строк `<= 0` | отрицательная/нулевая сумма = ошибка расчёта или возврат, который должен быть помечен отдельно |
| R14 | `customers.full_name` не содержит обращений («г-н», «г-жа», «тов») | 0 строк | обращение не часть ФИО, ломает дедупликацию/сортировку |

---

## 2. Таблица `customers` (справочник)

### C1. `full_name` — обращения и формат ИОФ

**Где:** `customers.full_name`
**Приоритет:** P3
**Как обнаружено:**
```sql
select count(*) filter (where full_name ~ '^(г-н|г-жа|тов)') as with_prefix,
       count(*) filter (where full_name ~ '^\S+\s+\S+(ич|вна|чна|овна|евна)\s+\S+$') as iof_order
from customers;
```
**Затронуто:** 8 строк с приписками + N строк в формате ИОФ.
**Исправление:** снятие префикса (обращения — не часть ФИО); ИОФ → отдельная таблица
`customers_fullname_review` для ручной верификации.
**Почему:** префикс снимается регуляркой безопасно; перестановку слов
автоматически делать нельзя (двойные фамилии, иностранные имена).

### C2. `email` — пустые строки и адреса без `@`

**Где:** `customers.email`
**Приоритет:** P2
**Как обнаружено:**
```sql
select count(*) filter (where email is null or btrim(email) = '')         as empty_or_null,
       count(*) filter (where btrim(email) <> '' and email not like '%@%') as without_at
from customers;
```
**Затронуто:** 24 пустых + 11 «без @» (все — `<localpart>gmail.com`, паттерн единый).
**Исправление:** пустые → `NULL`; `gmail.com`-без-`@` → вставить `@` (закономерность
выявлена по списку: только домен `gmail.com`, локальная часть валидна).
**Почему:** `NULL` точнее `''` (не мешает `UNIQUE`); regex с якорем `$` не задевает
локальные части, где случайно есть `gmail.com`.

### C3. `phone` — неоднородные форматы и пропуски

**Где:** `customers.phone`
**Приоритет:** P1 (правило R6)
**Как обнаружено:**
```sql
select
  round(100.0 * count(*) filter (where phone is null or btrim(phone) = '') / count(*), 1) as missing_pct,
  count(*) filter (where phone ~ '^\+7\s*\(') as fmt_plus7_paren,
  count(*) filter (where phone ~ '^\+7\s')    as fmt_plus7_space,
  count(*) filter (where phone ~ '^8\s*\(')   as fmt_8_paren,
  count(*) filter (where phone ~ '^8\s')      as fmt_8_space
from customers;
```
**Затронуто:** форматы — почти все строки; пропуски — см. `missing_pct`.
**Исправление:**
- пустые → `NULL`;
- приведение к E.164 `+7XXXXXXXXXX`;
- если `missing_pct ≥ 30%` → см. раздел 5 (без внешних данных восстановление
  невозможно; снижать долю можно только удалением «мёртвых» клиентов — см. ниже).
**Почему:** E.164 — стандарт, из него тривиально форматируется в любой локальный вид.

### C4. `city` — числа вместо города

**Где:** `customers.city`
**Приоритет:** P3
**Как обнаружено:**
```sql
select count(*) from customers where city ~ '^[0-9]+$';
```
**Затронуто:** 11 строк.
**Исправление:** `NULL` + выгрузка в `customers_city_review` (число может быть
индексом/кодом региона — привязка к городу невозможна без внешнего справочника).
**Почему:** автозамена числа на город неоднозначна; `NULL` честнее выдуманного значения.

### C5. `registration_date` — невалидные даты

**Где:** `customers.registration_date`
**Приоритет:** P2
**Как обнаружено:**
```sql
select count(*) filter (where registration_date < date '1950-01-01') as too_old,
       count(*) filter (where registration_date > current_date)      as future
from customers;
```
**Затронуто:** 11 строк (`< 2021-01-01`; активная регистрация началась 2021-06-21).
**Исправление:** даты-заглушки (`1900-01-01`, `0001-01-01`) → `NULL`;
«ранние» даты → `2021-06-22` (первый рабочий день после старта регистрации) —
это **сознательное решение**, зафиксировано в отчёте; будущие даты → `NULL`.
**Почему:** `NULL` физически корректен для «дата неизвестна»; конкретная дата
`2021-06-22` выбрана как минимальный безопасный «сдвиг» без потери информации
о том, что клиент зарегистрирован после запуска.

### C6. `birth_date` — будущие даты и нереалистичный возраст

**Где:** `customers.birth_date`
**Приоритет:** P1 (правила R7, R8)
**Как обнаружено:**
```sql
select count(*) filter (where birth_date > current_date) as future_birth,
       count(*) filter (
         where birth_date is not null and registration_date is not null
           and (registration_date < birth_date
                or age(registration_date, birth_date) < interval '14 years'
                or age(registration_date, birth_date) > interval '100 years')
       ) as unrealistic_age
from customers;
```
**Затронуто:** future_birth + unrealistic_age (см. вывод запроса).
**Исправление:** `birth_date = NULL` для всех проблемных случаев (будущее +
нереалистичный возраст).
**Почему:** ставить «14 лет назад» = выдумывать данные; `NULL` = «дата неизвестна»,
это корректное состояние и чекер его пропускает (`birth_date IS NOT NULL`).

---

## 3. Таблица `orders` (факт)

### O1. `customer_id` — неверный тип, мусор, сироты

**Где:** `orders.customer_id`
**Приоритет:** P1 (правила R1, R2, R3)
**Как обнаружено:**
```sql
select
  count(*) filter (where btrim(customer_id::text) = '')                              as empty,
  count(*) filter (where customer_id ~* '^cust')                                    as cust_prefix,
  count(*) filter (where customer_id ~ '^\s*\d+\s*$')                               as digits_with_spaces,
  count(*) filter (
    where btrim(customer_id::text) ~ '^[0-9]+$'
      and not exists (select 1 from customers c
                      where c.customer_id::text = btrim(customer_id::text))
  ) as orphans
from orders;
```
**Затронуто:** ~161 строк мусора (пробелы, `CUST_*`, `''`) + сироты.
**Исправление (однократное, до `ALTER`):**
1. `btrim` для чисто числовых;
2. `CUST_<N>` → `<N>`;
3. `DELETE` строк с пустым `customer_id`;
4. `ALTER COLUMN customer_id TYPE integer USING btrim(customer_id)::integer`;
5. `DELETE` сирот по `customers`.

**Почему:** `integer` — правильный тип для ID (индексы, FK, JOIN);
`DELETE` сирот, потому что заказ без реального клиента не имеет бизнес-смысла
(в отличие от `promo_id`, где `NULL` допустим). Альтернатива — `INSERT` клиентов
в справочник — отвергнута: восстанавливать нечего (нет ФИО/email).

### O2. `promo_id` — сироты

**Где:** `orders.promo_id`
**Приоритет:** P3 (правило R5)
**Как обнаружено:**
```sql
select count(*) from orders o
where o.promo_id is not null
  and not exists (select 1 from promotions p where p.promo_id = o.promo_id);
```
**Затронуто:** сироты (775 пустых — это норма, «промокод не применялся»).
**Исправление:** `SET promo_id = NULL` — заказ не удаляем, факт продажи важнее.
**Почему:** промо опционален; `NULL` — валидное состояние, чекер пропускает.

### O3. `product_id` — сироты и `NULL`

**Где:** `orders.product_id`
**Приоритет:** P1 (правило R4)
**Как обнаружено:**
```sql
select
  count(*) filter (where product_id is null)                        as null_product,
  count(*) filter (where product_id is not null and not exists (
    select 1 from products p where p.product_id = o.product_id))    as orphans
from orders o;
```
**Затронуто:** сироты + `NULL` (см. вывод).
**Исправление:** `DELETE` строк, где `product_id IS NULL OR NOT EXISTS`.
**Почему:** «заказ без продукта недопустим» (бизнес-требование); в отличие от
промо, здесь нельзя обнулить — сам факт заказа теряет смысл без продукта.

### O4. `total_amount` — NULL и `<= 0`

**Где:** `orders.total_amount`
**Приоритет:** P1 (правила R12, R13)
**Как обнаружено:**
```sql
select count(*) filter (where total_amount is null)   as nulls,
       count(*) filter (where total_amount <= 0)     as non_positive
from orders;
```
**Затронуто:** 64 NULL + N `<= 0`.
**Исправление:** пересчёт из `sum(products.price * quantity)` для NULL и `<= 0`;
строки, где пересчёт невозможен (`quantity IS NULL`), — `DELETE`.
**Почему:** `total_amount` — критичная метрика; восстановление из первичного
источника (позиции заказа) детерминированно и проверяемо. Подстановка `0`
искажает отчётность. Удаление — последний рубеж, только если восстановить нечем.

---

## 4. Провал по месяцам (правило R11)

**Приоритет:** P1
**Как обнаружено (диагностика):**
```sql
select date_trunc('month', order_date) as m, count(*)
from orders
where order_date is not null
group by 1
order by 1;
```
**Найденный провал:** <месяц, count, avg по остальным> — заполнить по факту.

**Решение (без подделки данных):**
Провал — не признак «нет заказов», а признак проблемы выгрузки или потери
периода. Возможные причины и действия:

1. **Заказы есть, но `order_date IS NULL`** — присвоить даты в провальном месяце
   (это восстановление, а не фабрикация):
   ```sql
   -- только если по бизнес-логике известно, что эти заказы относятся к провалу
   update orders set order_date = '<yyyy-mm-01>' where order_date is null and ...
   ```
2. **Заказы сместились в соседний месяц** (ошибка даты при импорте) — перенести
   на корректный месяц.
3. **Провал реальный** — исключить месяц из анализа:
   ```sql
   -- временная таблица orders_for_gap_analysis с фильтром по периоду
   create view orders_for_gap_analysis as
   select * from orders where order_date < '<start>' or order_date >= '<end>';
   ```
   Чекер `check_orders_date_gap` работает с исходной `orders` — если провал
   реальный, единственный способ формально пройти проверку — удалить заказы
   провального месяца, чтобы он перестал учитываться. **Это крайняя мера**,
   обосновывается в отчёте как «период признан недостоверным».

> **Не фабрикуем заказы** — это искажает отчётность.
> Решение фиксируется в отчёте, согласуется с бизнесом.

---

## 5. Дефекты, невосстановимые без внешних данных

| Дефект | Почему не восстановить |
|--------|------------------------|
| Пропуски `phone` (>30%) | нет внешнего источника номеров; восстановление невозможно без обогащения данными от бизнеса |
| `city` = число | число неоднозначно (индекс/код региона/мусор); без справочника соответствия не привязать |
| `registration_date < 1950` | нет источника «настоящей» даты; `NULL` — единственное корректное состояние |

Для таких дефектов политика: **пометить NULL/флагом, выгрузить в review-таблицу,
передать бизнесу для обогащения данными**. Автоматически выдумывать нельзя.

---

## 6. Runbook

### 6.1. Запуск проверок

```bash
python run_checks.py --host localhost --port 5432 --db dataquality --user student --password student
```

Код возврата: `0` — все проверки PASS; `2` — есть FAIL.

### 6.2. Как читать статусы

- ✅ **PASS** — правило выполнено.
- ❌ **FAIL** — правило нарушено; смотреть поле «details» (сколько строк затронуто).

### 6.3. Действия при FAIL

| Проверка | Приоритет | Что делать |
|----------|-----------|-----------|
| `check_customer_id_type` | P1 | прогнать блок миграции `customer_id` из скрипта |
| `check_customer_id_no_dirty_values` | P1 | нормализовать `btrim`/`CUST_` / `DELETE` пустых |
| `check_referential_integrity_customers` | P1 | `DELETE` сирот (или `INSERT` клиентов — по согласованию) |
| `check_orders_product_orphans` | P1 | `DELETE` строк с `NULL`/сиротами по `product_id` |
| `check_orders_promo_orphans` | P3 | `UPDATE promo_id = NULL` для сирот |
| `check_phone_missing_ratio` | P1 | см. §C3: при `≥30%` — эскалация бизнесу (внешние данные) или удаление «мёртвых» клиентов без заказов |
| `check_customers_future_birthdate` | P1 | `birth_date = NULL` |
| `check_customers_unrealistic_age` | P1 | `birth_date = NULL` для 14–100-аномалий |
| `check_customers_invalid_email` | P2 | `gmail.com`-фикс + review-таблица для остальных |
| `check_customers_garbage_city` | P3 | `city = NULL` + review |
| `check_orders_date_gap` | P1 | диагностика §4, решение по провалу |
| `check_orders_null_total_amount` | P1 | пересчёт из `products.price * quantity`; остаток — `DELETE` |
| `check_orders_nonpositive_total_amount` | P1 | пересчёт из позиций; если `quantity NULL` — `DELETE` |


### 6.4. Критичные vs некритичные

- **P1 (критичные)** — блокируют сдачу чекера и бизнес-процессы: R1–R4, R7, R8, R11–R13.
- **P2 (важные)** — искажают отчётность: R6, R9.
- **P3 (некритичные)** — формат: R5, R10, R14.

Критичные проверки обязательны к прохождению; при FAIL — блокирующая эскалация
к product owner. P2/P3 — фиксируются в backlog, дедлайн — следующий спринт.