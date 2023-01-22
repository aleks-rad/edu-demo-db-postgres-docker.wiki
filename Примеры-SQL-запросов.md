На данной странице размещены различные варианты SQL-запросов для тестовой БД.

### GROUP BY
Группировка. Используется с агрегатными функциями.

**Пример:** подсчитать кол-во рейсов для каждого вида самолета

```sql
select aircraft_code, count(flight_id) 
from flights
group by aircraft_code;
```

### HAVING
Похоже на условие WHERE, только применяется к результирующему набору после выполнения агрегатных функций.

**Пример:** дополним предыдущий запрос having для выборки записей с кол-вом рейсов больше 5000

```sql
select aircraft_code, count(flight_id) 
from flights
group by aircraft_code
having count(flight_id) > 5000;
```

### CASE
Оператор условия

**Пример:** обновить значение дальности полета самолета в соответствии с условием:

* если дальность больше 10000, то ограничить значением 10000
* если меньше 2000, ограничить 2000
* во всех остальных случаях оставить без изменений

```sql
update aircrafts_data
set "range" =
case 
	when "range" > 10000 then 10000
	when "range" < 2000 then 2000
	else "range"
end;
```

### Self JOIN
Используется для объединения таблицы с самой собой, как будто бы из 2х разных таблиц.

**Пример:** объединить аэропорты с такой же timezone как и у искомого

```sql
select ad1.airport_code, ad2.airport_code, ad1.timezone
from airports_data ad1, airports_data ad2
where ad1.timezone = ad2.timezone
and ad1.airport_code <> ad2.airport_code
and ad1.airport_code = 'MJZ';
```