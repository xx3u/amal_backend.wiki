# amal_backend

# Описание API Endpoints 
## Students
* GET /students - получение списка всех студентов;
```
[
  {
    "id": 1,
    "firstName": "John",
    "lastName": "Doe",
    "middleName": null,
    "grade": 10,
    "language": "ENG",
    "school": "71",
    "parentsContacts": "grandpa, +77777777",
    "stream": "SAT",
    "address": null,
    "telephone": null,
    "email": null,
    "createdAt": "2021-06-26T05:48:11.255Z",
    "updatedAt": "2021-06-26T05:48:11.255Z"
  },
  {
    "id": 2,
    "firstName": "Jane",
    "lastName": "Doe",
    "middleName": null,
    "grade": 5,
    "language": "KZ",
    "school": "121",
    "parentsContacts": "mother, +77017777",
    "stream": "NISH",
    "address": null,
    "telephone": null,
    "email": null,
    "createdAt": "2021-06-26T05:48:11.255Z",
    "updatedAt": "2021-06-26T05:48:11.255Z"
  }
]
```
* POST /students - создание нового студента;

Через postman можно отправить post запрос на `http://localhost:8080/students` при этом обязательными полями являются:
```
{
    "firstName": "test2",
    "lastName": "test",
    "grade": 5,
    "language": "KZ",
    "parentsContacts": "father",
    "stream": "SAT"
}
```
Вы получите в ответ нового студента:
```
{
    "id": 5,
    "firstName": "test2",
    "lastName": "test",
    "grade": 5,
    "language": "KZ",
    "parentsContacts": "father",
    "stream": "SAT",
    "updatedAt": "2021-06-28T11:35:18.991Z",
    "createdAt": "2021-06-28T11:35:18.991Z",
    "middleName": null,
    "school": null,
    "address": null,
    "telephone": null,
    "email": null
}
```
* GET /students/:id - получение данных конкретного студента по primary key (pk). Например, get запрос на `http://localhost:8080/students/2`:
```
{
  "id": 2,
  "firstName": "Jane",
  "lastName": "Doe",
  "middleName": null,
  "grade": 5,
  "language": "KZ",
  "school": "121",
  "parentsContacts": "mother, +77017777",
  "stream": "NISH",
  "address": null,
  "telephone": null,
  "email": null,
  "createdAt": "2021-06-26T05:48:11.255Z",
  "updatedAt": "2021-06-26T05:48:11.255Z"
}
```
* PUT /students/:id - изменение данных по конкретному студенту. Например, у нашего предыдущего студента не указан email. 

При отправке put запроса на `http://localhost:8080/students/2` с данными:
```
{
    "email": "jane.doe@test.com"
}
```
Мы получим в ответ студента с обновленными данными:
```
{
    "id": 2,
    "firstName": "Jane",
    "lastName": "Doe",
    "middleName": null,
    "grade": 5,
    "language": "KZ",
    "school": "121",
    "parentsContacts": "mother, +77017777",
    "stream": "NISH",
    "address": null,
    "telephone": null,
    "email": "jane.doe@test.com",
    "createdAt": "2021-06-26T05:48:11.255Z",
    "updatedAt": "2021-06-28T11:40:54.488Z"
}
```

---------------------------------------------------------------------------------------------------------------------------------------
### Основные команды sequelize:
#### Создание модели
При помощи команды `model:create` генерируются 2 файла: __model__ - файл модели и соответствующий __migration__ - файл миграции.
```
sequelize model:create --name User --attributes first_name:string,last_name:string,bio:text
```
Отметки `--name` и `--attributes` говорят программе создать новую модель под названием `User`, у которой имеются 3 свойства и типы данных:
  - `first_name`, type: `string`
  - `last_name`, type: `string`
  - `bio`, type: `text`
#### Запуск миграций
```
sequelize db:migrate
```
#### Создание фикстурных данных
Для создания фикстурных данных, используйте команду:
```
sequelize seed:create --name my-seed-file
```
Для запуска фикстурных данных используйте:
```
sequelize db:seed:all
```
#### Изменение таблиц и запуск миграций
```
sequelize migration:create --name update-name-fields-for-student
```
#### Отмена миграций
Отмена последней миграции:
```
sequelize db:migrate:undo
```
Отмена конкретной миграции с указанием наименования в --to:
```
sequelize db:migrate:undo:all --to XXXXXXXXXXXXXX-create-posts.js
```


Перед тем как проверять другую ветку на работоспособность, вызвать след команды:

```
npm run seed:undo
npm run migrate:undo:all
npm run migrate
npm run seed
```
