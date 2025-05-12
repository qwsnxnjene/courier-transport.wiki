## Документация будет приведена для методов публичного API
### handlers.FreeScootersHandler
Данный хэндлер обрабатывает GET-запросы по пути /api/transport<br>
Возвращает список свободных в данный момент самокатов в формате список структур Scooter<br>
`type Scooter struct {`<br>
	`Latitude     float64 'json:"latitude"'`<br>
	`Longitude    float64 'json:"longitude"'`<br>
	`BatteryLevel int     'json:"batteryLevel"'`<br>
`}`

### handlers.SignInHandler
Данный хэндлер обрабатывает POST-запросы по пути /api/auth/login<br>
В качестве query-параметра необходимо передать пароль пользователя<br>
`{`<br>
  `"password": "your-password"`<br>
`}`<br>
Проверяет переданный пароль и, если он совпадает с ожидаемым (хранится в переменной окружения COURIER_PASSWORD), генерирует и возвращает JWT-токен. В противном случае возвращает ошибку.<br>
В случае успеха возвращает:<br>
`{`<br>
  `"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."`<br>
`}`<br>

В случае неудачи:<br>
`{`<br>
  `"error": "Неверный пароль"`<br>
`}`<br>
Или<br>
`{`<br>
  `"error": "ошибка десериализации <описание>"`<br>
`}`<br>