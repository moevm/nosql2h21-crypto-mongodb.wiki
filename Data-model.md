# Описание нереляционной модели данных
## Графическое представление
<img src="https://github.com/moevm/nosql2h21-crypto-mongodb/blob/main/DataModelNosql.png"> </img>
## Подробное описание
БД содержит коллекцию "Currency"
* _id - уникальный идентификатор криптовалюты
* asset_id - идентификатор криптовалюты в CoinApi
* name - полное наименование криптовалюты
* type_is_crypto - является ли валюта криптовалютой
* data_start - с какой даты начинаются данные
* data_end - на какой дате заканчиваются данные
* data_quot_start - дата и время первого предложения
* data_quot_end - дата и время последнего предложения
* data_orderbook_start - дата и время для первой книги заказов
* data_orderbook_end - дата и время для последней книги заказов
* data_trade_start - дата и время первой сделки
* data_trade_end - дата и время первой сделки
* data_symbols_count - дата и время последней сделки 
* volume_1hrs_usd - сумма объема в долларах США в течение 1 часа 
* volume_1day_usd - сумма объема в долларах США в течение 1 дня 
* volume_1mth_usd - сумма объема в долларах США в течение 1 дня 
* price_usd - текущая цена в долларах США
* history - история курса валюты 
## Оценка объема
* Коллекция "Currency"
    * _id - тип Int64 **V = 8b**
    * Asset_id – тип String **V = 5b**
    * name – тип String **V = 5b**
    * type_is_crypto – тип Int **V = 4b**
    * data_start - тип Date **V = 8b**
    * data_end - тип Date **V = 8b**
    * data_quot_start - тип Date **V = 8b**
    * data_quot_end- тип Date **V = 8b**
    * data_orderbook_start - тип Date **V = 8b**
    * data_orderbook_end - тип Date **V = 8b**
    * data_trade_start - тип Date **V = 8b**
    * data_trade_end - тип Date **V = 8b**
    * data_symbols_count - тип Int **V = 4b**
    * volume_1hrs_usd - тип Double **V = 8b**
    * volume_1day_usd - тип Double **V = 8b**
    * volume_1mth_usd - тип Double **V = 8b**
    * price_usd: Double - тип Double **V = 8b**   

    * time - тип Date **V = 8b**
    * asset_id_base – тип String **V = 5b**
    * asset_id_quote – тип String **V = 5b**
    * rate: Double - тип Double **V = 8b**
    * history - тип Object. V = (8 + 5 + 5 + 8) * X, где X ~ 100, среднее количество курсов. V = 2400 b

Средний объем данных для хранения одной криптовалюты V = 2540b.

## Формула зависимости объема от количества валют:

N – количество валют 
```
2540 * N
```

## Избыточность модели по сравнению с "чистыми" данными
   Посчитаем объем памяти, который занимают дополнительные поля для каждой таблицы:

   Currency: 1 * history

100 – кол-во историй.

12 b - размер поля history типа Object.

100 * 12 = 1200 b

1200/ 2540 = 0.47 = 47%
## Запросы
* Запрос на добавление криптовалюты:
```
db.currency.insertOne(new Document(Map.of(
"_id", _id,
"asset_id", asset_id,
"name", name,
"type_is_crypto", type_is_crypto,
"data_start", data_start,
"data_end", data_end,
"data_quot_start", data_quot_start,
"data_quot_end", data_quot_end,
"data_orderbook_start", data_orderbook_start,
"data_orderbook_end", data_orderbook_end,
"data_trade_start", data_trade_start,
"data_trade_end", data_trade_end,
"data_symbols_count", data_symbols_count,
"volume_1hrs_usd", volume_1hrs_usd,
"volume_1day_usd", volume_1day_usd,
"volume_1mth_usd", volume_1mth_usd,
"price_usd", price_usd)));
```
* Запрос об обновлении данных о криптовалюте:
```
BasicDBObject newData = new BasicDBObject();

newData.put("_id", new_id,
"asset_id", newasset_id,
"name", newname,
"type_is_crypto", newtype_is_crypto,
"data_start", newdata_start,
"data_end", newdata_end,
"data_quot_start", newdata_quot_start,
"data_quot_end", newdata_quot_end,
"data_orderbook_start", newdata_orderbook_start,
"data_orderbook_end", newdata_orderbook_end,
"data_trade_start", newdata_trade_start,
"data_trade_end", newdata_trade_end,
"data_symbols_count", newdata_symbols_count,
"volume_1hrs_usd", newvolume_1hrs_usd,
"volume_1day_usd", newvolume_1day_usd,
"volume_1mth_usd", newvolume_1mth_usd,
"price_usd", newprice_usd);

BasicDBObject searchQuery = new BasicDBObject().append("_id", _id,
"asset_id", asset_id,
"name", name,
"type_is_crypto", type_is_crypto,
"data_start", data_start,
"data_end", data_end,
"data_quot_start", data_quot_start,
"data_quot_end", data_quot_end,
"data_orderbook_start", data_orderbook_start,
"data_orderbook_end", data_orderbook_end,
"data_trade_start", data_trade_start,
"data_trade_end", data_trade_end,
"data_symbols_count", data_symbols_count,
"volume_1hrs_usd", volume_1hrs_usd,
"volume_1day_usd", volume_1day_usd,
"volume_1mth_usd", volume_1mth_usd,
"price_usd", price_usd);

currency.update(searchQuery, newData);
```
* Запрос о добавлении информации о курсах валюты:
```
BasicDBObject newDocument = new BasicDBObject();

newDocument.append("$set", new BasicDBObject().append("history", new Document(Map.of(
"time", time,
"asset_id_base", asset_id_base,
"asset_id_qout", asset_id_quot,
"rate", rate))));
			
BasicDBObject searchQuery = new BasicDBObject().append("_id", old_id);

currency.update(searchQuery, newDocument);
```
* Запрос для поиска валюты по её id:
```
db.currency.find_one({'_id': node})
```
* Запрос для поиска валюты по её assert_id:
```
db.currency.find_one({'assert_id': node})
```
* Запрос для получения курса валюты по заданному времени:
```
currency.find(new Document("history", new Document("date", new Document("$regex", date))))
```
# Аналогичная реляционная модель
## Графическое представление
<img src="https://github.com/moevm/nosql2h21-crypto-mongodb/blob/main/DataModelSql.png"> </img>
## Подробное описание
БД содержит таблицу "Currency"
    * _id - уникальный идентификатор криптовалюты
    * asset_id - идентификатор криптовалюты в CoinApi
    * name - полное наименование криптовалюты
    * type_is_crypto - является ли валюта криптовалютой
    * data_start - с какой даты начинаются данные
    * data_end - на какой дате заканчиваются данные
    * data_quot_start - дата и время первого предложения
    * data_quot_end - дата и время последнего предложения
    * data_orderbook_start - дата и время для первой книги заказов
    * data_orderbook_end - дата и время для последней книги заказов
    * data_trade_start - дата и время первой сделки
    * data_trade_end - дата и время первой сделки
    * data_symbols_count - дата и время последней сделки 
    * volume_1hrs_usd - сумма объема в долларах США в течение 1 часа 
    * volume_1day_usd - сумма объема в долларах США в течение 1 дня 
    * volume_1mth_usd - сумма объема в долларах США в течение 1 дня 
    * price_usd - текущая цена в долларах США
    * history - история курса валюты 

Таблица "history"
    * history_id - уникальный идентификатор истории курса
    * time - время
    * asset_id_base - идентификатор базового актива обменного курса
    * asset_id_quot - идентификатор актива котировки обменного курса
    * rate - курс валюты на заданное время
        
## Оценка объема
* Таблица "Currency"
    * _id - тип Int64 **V = 8b**
    * Asset_id – тип String **V = 5b**
    * name – тип String **V = 5b**
    * type_is_crypto – тип Int **V = 4b**
    * data_start - тип Date **V = 8b**
    * data_end - тип Date **V = 8b**
    * data_quot_start - тип Date **V = 8b**
    * data_quot_end- тип Date **V = 8b**
    * data_orderbook_start - тип Date **V = 8b**
    * data_orderbook_end - тип Date **V = 8b**
    * data_trade_start - тип Date **V = 8b**
    * data_trade_end - тип Date **V = 8b**
    * data_symbols_count - тип Int **V = 4b**
    * volume_1hrs_usd - тип Double **V = ****8b**
    * volume_1day_usd - тип Double **V = 8b**
    * volume_1mth_usd - тип Double V = 8b
    * price_usd: Double - тип Double **V = 8b**   
    * history - тип Object. V = (8 + 8 + 5 + 5 + 8) * X, где X ~ 100, среднее количество курсов. V = 3200b
* Таблица "History"
    * History_id – уникальный идентификатор узла - тип **Int V = 4b**
    * time - тип Date **V = 8b**
    * asset_id_base – тип String **V = 5b**
    * asset_id_quote – тип String **V = 5b**
    * rate: Double - тип Double **V = 8b**

Средний объем данных для хранения одной криптовалюты V = 3352b.

## Формула зависимости объема от количества валют:

N – количество валют 
```
3352 * N
```

## Избыточность модели по сравнению с "чистыми" данными
     Посчитаем объем памяти, который занимают дополнительные поля для каждой таблицы:
     Currency: 1 * history_id
     History: 100 * history_id
100 – кол-во историй.

8 b - размер поля history_id типа int64.

100 * 8 + 1 * 8 = 808 b

808 / 3352 = 0.24 = 24%

## Запросы
* Запрос на добавление криптовалюты:
```
INSERT currnecy(_id, asset_id, name, type_is_crypto, data_start, data_start, data_quot_start, data_quot_end
, data_orderbook_start, data_trade_start, data_trade_end, data_symbols_count, volume_1hrs_usd,
volume_1day_usd, volume_1mth_usd, price_usd)
	VALUES (_id1, asset_id1, name1, type_is_crypto1, data_start1, data_start1, data_quot_start1, data_quot_end1
, data_orderbook_start1, data_trade_start1, data_trade_end1, data_symbols_count1, volume_1hrs_usd1,
volume_1day_usd1, volume_1mth_usd1, price_usd1)
```
* Запрос об обновлении данных о криптовалюте:
```
UPDATE currency SET 
_id = _id1, asset_id = asset_id1, name = name1, type_is_crypto = type_is_crypto1, data_start = data_start1,
data_quot_start = data_orderbook_start1, data_trade_end = data_quot_end1, data_orderbook_start = data_orderbook_start1,
data_trade_start = data_trade_start1, data_trade_end = data_trade_end1, data_symbols_count = data_symbols_count1,
volume_1hrs_usd = volume_1hrs_usd1, volume_1day_usd = volume_1day_usd1, volume_1mth_usd = volume_1mth_usd1,
price_usd = price_usd1
```
* Запрос о добавлении информации о курсах валюты:
```
INSERT INTO history (rate, history_id)
	VALUES (rate1, history_id1), (rate2, history_id2)
INSERT INTO rate (history_id, time, asset_id_base, asset_id_base, asset_id_qout, rate)
	VALUES (history_idtime1, asset_id_base1, asset_id_base1, asset_id_qout1, rate1),
               (history_idtime2, asset_id_base2, asset_id_base2, asset_id_qout2, rate2),
```
* Запрос для поиска валюты по её id:
```
SELECT * FROM currency WHERE _id = _id1;
```
* Запрос для поиска валюты по её assert_id:
```
SELECT * FROM currency WHERE assert_id = assert_id1;
```
* Запрос для получения курса валюты по заданному времени:
```
SELECT * 
FROM currency
INNER JOIN history 
    ON currency.history = history.rate
INNER JOIN rate
    ON history.history_id = rate.history_id
WHERE currency._id = %id%
    AND   rate.date = %date%
```
# Сравнение моделей
SQL модель данных для требует незначительно больше места. Это связано с тем, что для SQl в каждой таблице необходимо хранить одно уникальное поле, которое выступает в роли ключа для связи с другими таблицами.
SQL модель требует значительно больше запросов для взаимодействия с БД.

Для получения курса валюты по заданному времени в БД потребуется:
* noSQL – 1 запрос.
* SQL – 3 запроса.

Для добавления 100 новых валюты в БД потребуется:
* noSQL – 100 запрос.
* SQL – 200 запросов.

Избыточность моделей по сравнению с чистыми данными:

noSQL - 47 %.

SQL - 24 %.
Объяснить такую разницу можно тем, что количество документов в не реляционной БД крайне мало. 

   Вывод: SQL расходует больше памяти, одни и те же операции требуют больше запросов, чем в MongoDB.
