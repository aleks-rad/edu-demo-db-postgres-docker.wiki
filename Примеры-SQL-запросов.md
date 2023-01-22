На данной странице размещены различные варианты SQL-запросов для тестовой БД.

### GROUP BY
Группировка. Используется с агрегирующими функциями.

**Пример:** подсчитать кол-во рейсов для каждого вида самолета

```sql
select aircraft_code, count(flight_id) 
from flights
group by aircraft_code;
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