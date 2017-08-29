# ТЗ

Написание приложение, которое позволяет создавать и делиться свой визиткой с другими пользователями. 

Основной функционал:
* Регистрация/Аутентификация (с сохранением полученного токена, для повторного входа без ввода пароля)
* Редактирование своего профиля
* Список профилей
* Добавление/Просмотр профилей других пользователей
* Отобразить QR-код по которому можно поделиться своей визиткой
* Считать QR-код для добавления нового пользователя

Дополнительно:
* Расшарить в социальные сети публичную визитку с другими пользователями

# API

## Endpoint

`https://itweekandroiddemo.herokuapp.com/`

Обязательно в Header должно быть следующее поле:
`Content-Type`: `application/json`

## Аутентифкация

Токен подставляется в Header, `Authorization`:`{token}`. Токен получите при регистрации пользователя или аутентификации пользователя

## Ошибки
```json
{
  "error" : "message"
}
```

## Регистрация пользователя

POST `/signup`

### Запрос

```json
{
  "username" : "string",
  "password" : "string"
}
```
### Ответ

```json
{
  "token" : "string"
}
```

## Аутентификация пользователя

POST `/signin`

### Запрос

```json
{
  "username" : "string",
  "password" : "string"
}
```
### Ответ

```json
{
  "token" : "string"
}
```

## Получить свой профиль

GET `/profile`

### Запрос

### Ответ

```json
{
    "user_id" : "string",
    "firstName" : "string",
    "lastName" : "string",
    "middleName" : "string",
    "contacts" : [ 
        {
            "type" : "string, enum(vk,fb,twitter,skype,github,instagram,linkedin)",
            "url" : "string" 
        } 
    ],
    "page_id" : "string",
    "page_url" : "string"
}
```

## Получить профиль пользователя

GET `/profile/{page_id}`

### Запрос

`page_id` - идентификатор страницы

### Ответ

```json
{
    "user_id" : "string",
    "firstName" : "string",
    "lastName" : "string",
    "middleName" : "string",
    "contacts" : [ 
        {
            "type" : "string, enum(vk,fb,twitter,skype,github,instagram,linkedin)",
            "url" : "string" 
        } 
    ],
    "page_id" : "string",
    "page_url" : "string"
}
```

## Обновить профиль

POST `/profile`

### Запрос

```json
{
    "user_id" : "string",
    "firstName" : "string",
    "lastName" : "string",
    "middleName" : "string",
    "contacts" : [ 
        {
            "type" : "string, enum(vk,fb,twitter,skype,github,instagram,linkedin)",
            "url" : "string" 
        } 
    ],
    "page_id" : "string",
    "page_url" : "string"
}
```

### Ответ

```json
{
    "user_id" : "string",
    "firstName" : "string",
    "lastName" : "string",
    "middleName" : "string",
    "contacts" : [ 
        {
            "type" : "string, enum(vk,fb,twitter,skype,github,instagram,linkedin)",
            "url" : "string" 
        } 
    ]
}
```

## Адрес профиля

`https://itweekandroiddemo.herokuapp.com/public/{page_id}`

Например: https://itweekandroiddemo.herokuapp.com/public/ktw34bwvc0xk