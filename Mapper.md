# Маппер

В этот статье мы говорим о тебе и твоих комплексах. Или о содержании маппера и какие там методы. Пока хз, увидим


## Глобальные методы для работы с коллекциями


```js

------

// Если ничего не передаешь, то получаешь список коллекций (названий). 
// Иначе ищешь объекты в коллекции с заданными параметрами. 
collections : async (name?:String, offset?:Number, limit?:Number, query?:String) => Array

------

// Посчитать количество объектов
count : async (name:String, query?:String) => Number

------

// Обновить один объект в коллекции. (query = обновленные данные, как json !!СТРОКА!!)
collectionUpdate : async (name:String, id:String, query:String) => Void

------

// Удаляет объект из коллекции. Тут везде name - имя коллекции
collectionDelete : async (name:String, id:String) => Void

------

// Инсертит новый объект
collectionInsert : async (name:String, query:Object) => Void

------

// Есть ли у нас такая группа
checkGroup : async(group:String) => Boolean

```

## Расписание

```js

// Возвращает расписание челов по группе и подгруппе
getAll : async (group:String, sub:String) => Array<Object>

------

// Возвращает расписание челов на неделю (текущую)
getWeek : async (group:String, sub:String) => Array<Object>

------

// Возвращает расписание челов по группе и подгруппе в конкретный день (включая нижнюю/верхнюю неделю)
getDay : async (group:String, sub:String, day:Date) => Array<Object>

------

// Возвращает расписание челов по группе и подгруппе в день недели (по индексу), причем обе недели
getDayBig: async (group:String, sub:String, day_of_week:Number) => Array<Object>

```

## Пользователи


```js

// Регаем нового пользователя. sub - число!!
register : async (vk_id:Number, group:String, sub:Number) => Void

------

// Пользователя по vkId получаем
user : async (vk_id:Number) => Object

------

// Обновляем любую инфу о пользователе
userSet : async (vk_id:Number, set:Object) => Void

------

// Всех пользователей по группе и подгруппе получаем
userByGroup : async (gr:String, sub:String) => Array<Object>

------

// Удаляет пользователя
delete: async (vk_id:Number) => Void

```

## Логирование


```js

// Логирует баги. id - кто сообщил или на ком упало. test - какое-то сообщение. lvl - насколько мы в дерьме.
logBug : async (vk_id:Number, text:String, lvl:Number) => Void

------

// Записываем баг
logNow : (msg:String) => Void

------

// Тут идет пайплайн событий, эта функция не пишет в бд, но запоминает сообщения как единую цепь событий
log : async (msg:String) => Void

------

// Записываем цепь событий в бд 
logDown : async () => Void

------

// Вытаскиваем логи из коллекции с пагинацией. from и to - даты в цифрах. msg - строка поиска.
getLog : async (offset:Number, limit:Number, from:Number, to:Number, msg?:String) => Array<Object>

```

## Линки и обновления

При обновлении вычисляется hash и создает эвенты на всех челов в группах, где hash поменялся. 
linkIdx:
+ [0] = Первый курс
+ [1] = Второй курс
+ [2] = Третий курс
+ [3] = Четвертый курс
+ [4] = Мага

```js

// Проверяем устарела ли линка, если да, то перезаписываем и возвращаем false. id - linkIdx
checkLink : async (id:Number, href:String) => Boolean

------

// Изменилось ли расписание у группы, через hash предметов. 
// Тоже перетирает hash, если он изменился и возвращает false
checkHash : async (gr:String,sub:String, hash:String) => Boolean

------

// Получает линку по индексу
link : async (link_idx:Number) => String|Object

------

// Все линки
linkAll : async () => Array<String|Object>

------

// Сносим всю коллекцию линков
dropLink: async () => Void

------

// Читает файлы из outtmp и обновляет db
update() => Void

```

## События

```js

// Забираем из бд все события данного типа
getEvent : async (type:String|Number) => Object

------

// Последняя дата простукивания сайта
getLastCheckDate : async () => Object|Date

```

## Экзамены

```js

// Вот тут я совсем обленился))) Просто инсерт данных в таблицу)
renewExams : async (data:Array<Object>) => Void

------

// Ну вот опять же просто вся коллекция)
allExams : async () => Array<Object>

------

// Экзамены для конкретной группы и подгруппы
getExams : async (group:String, sub:String) => Array<Object>

```

## Неведомая хернь

```js

// Что-то там для логина
stat : async () => Object

------

// Хз, говно какое-то
userOption : async (id, op) => ????

``` 



``` -------------------------- SoNiceElijah [2020] -------------------------- ```