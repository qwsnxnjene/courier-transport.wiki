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
В качестве query-параметра необходимо передать логин и пароль пользователя<br>
`{`<br>
  `"password": "your-password"`<br>
`}`<br>
Проверяет переданный логин и пароль и, если он совпадает с ожидаемым (хранится в БД), генерирует и возвращает JWT-токен. В противном случае возвращает ошибку.<br>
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

### handlers.SignUpHandler
Данный хэндлер обрабатывает POST-запросы по пути /api/auth/signup<br>
В качестве query-параметра необходимо передать логин и пароль пользователя<br>
`{`<br>
  `"login": "your-login"`<br>
  `"password": "your-password"`<br>
`}`<br>
Проверяет переданный логин и пароль на корректность и добавляет его в БД. В противном случае возвращает ошибку.<br>
В случае успеха возвращает:<br>
`{`<br>
  `"message":"Пользователь успешно зарегистрирован"`<br>
`}`<br>

В случае неудачи:<br>
`{`<br>
  `"error":"Логин должен быть не короче 3 символов"`<br>
`}`<br>
Или<br>
`{`<br>
  `"error":"Пароль должен быть не короче 8 символов"`<br>
`}`<br>
Или<br>
`{`<br>
`"error":"Логин уже занят"`<br>
`}`<br>
Или<br>
`{`<br>
`"error":"Внутренняя ошибка сервера"`<br>
`}`<br>

### handlers.ProfileInfoHandler
Данный хэндлер обрабатывает GET-запросы по пути /api/profile<br>
Необходимо передать в заголовке jwt-токен<br>
Токен будет проверен, и, если всё верно, то вернется информация о пользователе:
`{`<br>
		`Login       string   'json:"name"'`<br>
		`Rating      int      'json:"rating"'`<br>
		`Status      string   'json:"status"'`<br>
		`Preferences []string 'json:"transportPreferences"'`<br>
		`Documents   struct {`<br>
			&nbsp;`Passport      string 'json:"passport"'`<br>
			&nbsp;`DriverLicense string 'json:"driverLicense"'`<br>
		`} 'json:"documents"'`<br>
		`RentalStats struct {`<br>
			&nbsp;`TotalRentals   int 'json:"totalRentals"'`<br>
			&nbsp;`CurrentBalance int 'json:"currentBalance"'`<br>
			&nbsp;`VehicleStats   struct {`<br>
				&nbsp;&nbsp;`E_scooter int 'json:"e-scooter"'`<br>
				&nbsp;&nbsp;`Bike      int 'json:"bike"'`<br>
				&nbsp;&nbsp;`E_bike    int 'json:"e-bike"'`<br>
			`} 'json:"vehicleStats"'`<br>
		`}`<br>
	`}`<br>
В случае ошибки могут вернуться следующие ответы:
`{"error":"Пользователь не найден"}`
или
`{"error":"Внутренняя ошибка сервера"}`

### handlers.AddRideHandler
Данный хэндлер добавляет в БД данные о прошедшей поездке по пути /api/add-ride<br>
В теле запроса необходимо передать следующую информацию:<br>
`{`<br>
		&nbsp;`UserID      int    json:"user_id"`<br>
		&nbsp;`TransportID int    json:"transport_id"`<br>
		&nbsp;`StartTime   string json:"start_time"`<br>
		&nbsp;`EndTime     string json:"end_time"`<br>
		&nbsp;`Total       int    json:"total"`<br>
`}`<br>

В случае ошибки вернётся ответ следующего типа:<br>
`{"error":"*описание ошибки*"}`<br>

### handlers.RideInfoHandler
Данный хэндлер возвращает список поездок пользователя по пути /api/rides<br>
В теле запроса необходимо передать логин пользователя<br>
Ответ имеет вид списка структур:<br>
`{`<br>
	&nbsp;`Start string json:"start"`<br>
	&nbsp;`End   string json:"end"`<br>
	&nbsp;`Total int    json:"total"`<br>
	&nbsp;`Type  string json:"type"`<br>
`}`<br>
В случае ошибки вернётся ответ следующего типа:<br>
`{"error":"*описание ошибки*"}`<br>