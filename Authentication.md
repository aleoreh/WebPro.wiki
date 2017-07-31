# Аутентификация

Для тестирования используется HTTPie — a command line HTTP client

Установка:
`pip install httpie`

Получение токена: `http POST /api-token-auth/ username=<username> password=<password>`

Запрос с аутентификацией по токену: `http /api/sites/ Authorization:"Token <token>" -v` - запрос с передачей заголовка "Authorization" со значением "Token <token>" (через пробел)

Запрос с простой аутентификацеий (Basic auth): `http /api/sites/ Authorization:"Basic dXNlcjE6MQ==" -v` - запрос с передачей заголовка "Authorization" со значением "Basic <пара username:password, закодированная в base64>"