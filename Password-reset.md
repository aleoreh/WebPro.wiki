Для работы требуется установка Djoser:

`$ pip install -U djoser`

# API
1. Запрос на восстановление пароля

Метод: POST

url: /api/auth2/password/reset/

json: {"email": "some email"}

По этому запросу на предоставленный адрес электронной почты будет отправлено письмо со ссылкой вида /api/auth2/password/reset/confirm/{uid}/{token}

Адрес настраивается в settings.py в константе DJOSER


2. Подтверждение нового пароля

Метод: POST

url: /api/auth2/password/reset/confirm/

json: {
  "uid": "some string",
  "token": "some string",
  "new_password": "some password"
}

Если с распоряжении имеются *uid* и *token*, полученные на первом шаге, то с помощью этого запроса можно отправить подтверждение нового пароля.