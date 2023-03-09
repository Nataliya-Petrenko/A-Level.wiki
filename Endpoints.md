### Користувач хоче створити машину з полями - марка, колір, ціна. У відповідь отримує інформацію про створену машину

Тип запиту: POST

URL: http://example.com/cars

Body: 
```
{
"manufacturer" = "name",
"color": "RED",
"price": "1000000",
}
```

Response: 
```
{
  "id": "4f0e4ef5-32d5-411f-94f9-2c143021ffe9",
  "manufacturer": "name",
  "engine":
    {
      "type": "TRUCK",
      "power": "350"
    },
  "color": "RED",
  "count": "5",
  "price": "1000000",
  "loadCapacity": "20000"
}
```

Код відповіді: 201 (Created)

### Користувач хоче побачити інформацію про конкретну машину в конкретному магазині

Тип запиту: GET

URL: http://example.com/stores/277d8b96-31c8-40e4-a873-965fe852bc07/cars/4f0e4ef5-32d5-411f-94f9-2c143021ffe9

Response: 
```
{
  "id": "4f0e4ef5-32d5-411f-94f9-2c143021ffe9",
  "manufacturer": "name",
  "engine":
    {
      "type": "TRUCK",
      "power": "350"
    },
  "color": "RED",
  "count": "5",
  "price": "1000000",
  "loadCapacity": "20000"
}
```

Код відповіді: 200 (Ok)

### Користувач хоче оновити інформацію про свій профіль

Тип запиту: PUT

URL: http://example.com/users/277d8b96-31c8-40e4-a873-965fe852bc07

Body: 
```
{
"name": "Name",
"email": "newmail@gmail.com",
"phone_number": "+380123456789"
}
```

Response: 
```
{
"id": "277d8b96-31c8-40e4-a873-965fe852bc07",
"name": "Name",
"email": "newmail@gmail.com",
"phone_number": "+380123456789"
}
```

Код відповіді: 200 (Ok)

### Користувач хоче видалити конкретну машину з конкретного замовлення

Тип запиту: DELETE

URL: http://example.com/orders/12a91179-23aa-4371-b123-5f26d089bdef/cars/ccc77859-13fc-4edb-a187-0e233cd2b5fd

Код відповіді: 204 (No Content)

### Користувач хоче подивитися всі машини, але отримує помилку сервера

Тип запиту: GET

URL: http://example.com/cars

Response: 
```
{
"message": "Server error occurred"
}
```

Код відповіді: 500 (Internal Server Error)

### Користувач хоче змінити свій профіль, але отримує помилку відсутності прав

Тип запиту: PUT

URL:  http://example.com/users/277d8b96-31c8-40e4-a873-965fe852bc07

Body: 
```
{
"id": "277d8b96-31c8-40e4-a873-965fe852bc07",
"name": "Name",
"email": "newmail@gmail.com",
"phone_number": "+380123456789"
}
```

Response: 
```
{
"message": "No rights to perform this action"
}
```

Код відповіді: 401 (Unauthorized)