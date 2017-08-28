## API адрес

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

## Получить профиль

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

`https://itweekandroiddemo.herokuapp.com/profile/{page_id}`