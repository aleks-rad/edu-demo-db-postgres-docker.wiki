На данной странице размещены различные варианты SQL-запросов для тестовой БД.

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