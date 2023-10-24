# Нереляционная модель
### Графическое представление модели
![NoSQL diagram](https://github.com/moevm/nosql2h23-sewing/assets/47002359/2f7e3fa6-4fe8-4e44-aee5-1f8d3d804e34)

### Подробное описание коллекций и сущностей
БД содержит пять коллекций:
* companies - аккаунт компании, которая принимает заказы
* customers - аккаунт пользователя, формирует заказы
* orders - информация о заказе, какая модель спецодежды рассматривается для пошива, а также чат внутри заказа.
* models - информация о 3Д модели
* messages - сообщение в чате заказа

**Коллекция companies**
* _id - уникальный идентификатор компании
* email - почта
* password_hash - хэш пароля
* TIN - ИНН компании
* name - наименование компании
* contact_person - контактное лицо (ФИО - должность)
* phone - телефон для связи
* status - статус аккаунта
* orders - принятые заказы
* created_at - дата регистрации
* about - о компании

**Коллекция customers**
* _id - уникальный идентификатор пользователя
* email - почта
* password_hash - хэш пароля
* TIN - ИНН компании
* name - наименование компании, в которой работает
* contact_person - контактное лицо (ФИО - должность)
* phone - телефон для связи
* status - статус аккаунта
* orders - созданные заказы
* created_at - дата регистрации
* about - о компании

**Коллекция orders**
* _id - уникальный идентификатор заказа
* id - уникальный идентификатор заказа для отображения пользователю
* created_at - дата создания заказа
* updated_at - дата обновления информации о заказе
* models - модели, необходимые к пошиву в заказе
* status - статус заказа
* messages - сообщения в заказе

**Коллекция models**
* _id - уникальный идентификатор модели
* id - уникальный идентификатор модели для отображения администратору сайта
* path - путь к модели на сервере
* type - тип модели
* attaches_to - к чему можно прикрепить модель
  * key - id модели, к которой можно прикрепить
  * value - координаты крепления
* colors - возможные цвета модели
* created_at - дата добавления модели

**Коллекция messages**
* _id - уникальный идентификатор сообщения
* order_id - id чата, в котором написано сообщение
* from - id отправителя
* to - id получателя
* created_at - дата отправки сообщения
* text - текст сообщения
* attachment - вложения




















### Оценка удельного объёма

**Коллекция companies**
* _id - ObjectId (12 bytes)
* email - string (30 bytes) - средняя длина почты 15 символов
* password_hash - string (16 bytes)
* TIN - string (24 bytes)
* name - string (50 bytes) - средняя длина наименования компании 25 символов
* contact_person - string (100 bytes)  - средняя длина ФИО + должности 50 символов
* phone - string (24 bytes)
* status - string (10 bytes)
* orders - array (28 bytes) - у компании в среднем 7 заказов с ID заказов
* created_at - datetime (8 bytes)
* about - string (200 bytes) - среднее описание компании 100 символов
Средний объем: 502 байта

**Коллекция customers**
* _id - ObjectId (12 bytes)
* email - string (30 bytes)
* password_hash - string (16 bytes)
* TIN - string (24 bytes)
* name - string (50 bytes)
* contact_person - string (100 bytes)
* phone - string (24 bytes)
* status - string (10 bytes)
* orders - array (14 bytes)
* created_at - datetime (8 bytes)
* about - string (200 bytes)
Средний объем: 488 байт

**Коллекция orders**
* _id - ObjectId (12 bytes)
* id - int (4 bytes)
* created_at - datetime (4 bytes)
* updated_at - datetime (4 bytes)
* models - array (32) - в одном заказе по 8 моделей с ID
* status - string (10 bytes)
* messages - array (320 bytes) - по 80 сообщений в заказе с одним ID
Средний объем: 386 байт

**Коллекция models**
* _id - ObjectId (12 bytes)
* id - int (4 bytes)
* path - string (30 bytes) - средняя длина пути до модели 15 символов
* type - string (20 bytes) - средняя длина типа 10 символов
* attaches_to - будет расти по экспоненте от мере роста количества моделей (100 * 28 = 2800 bytes)
  * key - int (4 bytes)
  * value - array[int] (24 bytes) - 6 координат
* colors - array[int] (96 bytes) - по 8 цветов RGB в каждой модели
* created_at - datetime (4 bytes)
Средний объем: 2994 байта

**Коллекция messages**
* _id - ObjectId (12 bytes)
* order_id - int (4 bytes)
* from - int (4 bytes)
* to - int (4 bytes)
* created_at - datetime (4 bytes)
* text - string (200 bytes) - одно сообщение в среднем 100 символов
* attachment - string (30) - 15 символов путь к файлу вложения
Средний объем: 258 байт

Объём всех коллекций увеличивается линейно в зависимости от количества пользователей сайта, за исключением коллекции моделей, которые добавляет администратор. Они увеличиваются линейно из-за взаимосвязи друг с другом.