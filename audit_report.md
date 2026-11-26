
-----customers-----
в full_name перед 8-ю именами есть приписки г-н г-жа или тов, так же некоторые фио написаны в формате иоф

select count(*)
from customers c 
where c.full_name ~~ 'г%' or c.full_name ~~ 'т%';

Решение

update customers
set full_name = regexp_replace(full_name, '^(г-н|г-жа|тов)\.?\s+', '')
where full_name ~ '^(г-н|г-жа|тов)\.?\s';

в email есть 24 пустые строки и почты без @

select count(*)
from customers c 
where c.email not like '%@%';

Решение

-- Исправляем email. Пустые строки → NULL, чтобы в дальнейшем было проще смотреть на клиентов с незаполненной почтой
update customers set email = null where btrim(email) = '';

-- Восстанавливаем @ перед gmail.com, тк нашли, что некорректные email встречаются только с таким доменом
update customers
set email = regexp_replace(email, '(gmail\.com)$', '@\1', 'i')
where email is not null
and btrim(email) <> ''
and email NOT LIKE '%@%'
and email ~ '^[a-zA-Z0-9._%+-]+gmail\.com$';

в phone номера записаны через +7(), +7 , +7, 8(), 8 , 8, так же много пустых строк

select c.phone 
from customers c; 

Решение

-- Пустые -> null
update customers
set phone = NULL
where btrim(phone) = '';

--Приводим к общему виду
update customers
set phone = '+7' || right(regexp_replace(phone, '\D', '', 'g'), 10)
where btrim(phone) <> '' and length(regexp_replace(phone, '\D', '', 'g')) >= 10;

city - в 11 полях написаны числа

select count(*) 
from customers c  
where c.city ~ '^[0-9]+$';

Решение

Эти значения невозможно ни к чему привязать, поэтому удаляем их

update customers
set city = null
where c.city ~ '^[0-9]+$';

11 registration_date имеют невалидные значения

select count(*)
from customers c 
where c.registration_date < '2021-01-01';

Решение

Активная регистрация началась с 2021-06-21, поэтому установим невалидные значения на следующий день, тк информация не критическая 

update customers
set registration_date = '2021-06-22'
where registration_date < '2021-01-01';

-----orders-----
customer_id не int, из-за чего есть значения с пробелами, пустые строки и значения по типу CUST_x

select count(*)
from orders o
where o.customer_id ~~ 'CUST%' or o.customer_id ~ '^ [0-9]';

В результате этого запроса получаем 161 строку

Решение

-- Чисто числовые значения — trim + cast
update orders
set customer_id = btrim(customer_id)
WHERE btrim(customer_id) ~ '^\d+$';

-- CUST_<N> → <N> (после проверки, что такие id есть в customers)
update orders
set customer_id_int = substring(customer_id from '\d+$')
where customer_id ~* '^cust_\d+$';

-- Удаляем пустые строки
delete from
orders
where customer_id = '';

-- обновляем тип данных
alter table orders alter column customer_id type integer using customer_id::integer;

-- проверка есть ли записи, которых нет в таблице customers

select o.order_id, o.customer_id
from orders o
where o.customer_id is not null
  and btrim(o.customer_id) <> ''
  and not exists (
      select 1
      from customers c
      where btrim(c.customer_id) = btrim(o.customer_id)
  )
order by o.order_id;

promo_id - есть 775 пустых поля

select count(o.promo_id)
from orders o; 

total_amount - 64 пустых поля

select count(o.total_amount)
from orders o; 

Можно заполнить пустые поля исходя из таблицы products и количества, указанного в таблице

update orders o
set total_amount = sub.s
from (
  select order_id, sum(price * quantity) AS s
  from orders o join
    products p on
    p.product_id = o.product_id
  group by order_id
) sub
where o.id = sub.order_id
  and o.total_amount is null;


  Есть product_id, отсутствующие в таблице products
