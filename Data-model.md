# Описание нереляционной модели данных
## Графическое представление
<img src="https://github.com/moevm/nosql2h21-crypto-mongodb/blob/main/DataModelNosql.png"> </img>
## Подробное описание
БД содержит коллекцию "Currency"
* _id - уникальный идентификатор криптовалюты
* asset_id - сокращенное наименование валюты
* name - полное наименование криптовалюты
* type_is_crypto - является ли валюта криптовалютой
* data_start - 
* data_end - 
* data_quot_start - 
* data_quot_end - 
* data_orderbook_start -
* data_orderbook_end - 
* data_trade_start -
* data_trade_end - 
* data_symbols_count - 
* volume_1hrs_usd -
* volume_1day_usd -
* volume_1mth_usd -
* price_usd - 
* history -
    * rate - 
        * time -
        * asset_id_base - 
        * asset_id_quot - 
        * rate - 
## Оценка объема
## Запросы
# Аналогичная реляционная модель
## Графическое представление
<img src="https://github.com/moevm/nosql2h21-crypto-mongodb/blob/main/DataModelSql.png"> </img>
## Подробное описание
## Оценка объема
## Запросы
# Сравнение моделей