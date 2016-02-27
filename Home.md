Welcome to the jatumba-backend wiki!

Базовый url /api

Регистрация(/sign_up):

Точка для регистрации нового пользователя и получения для него access token 

POST:
* username
* first_name
* last_name
* password

Ответ:

OK(200):

	`{`
	    `"access_token": "03377553167d20a4o021",`
	    `"refresh_token": "eeb3c5a3316114640f75",`
	    `"user": {`
	        `"username": "SignUpUser27",`
	        `"first_name": "Sign",`
	        `"last_name": "Up",`
	        `"phone": "+79261234567"`
	    `}`
	`}`

Такой пользователь уже зарегистрирован(400):

    `{`
        `"error": "already registered"`
    `}`