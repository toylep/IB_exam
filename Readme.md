# Экзамен по ИБ 
## SQLi
В форму логина вводим стандартную sql иньекцию 
```
Username: ' OR 1=1 LIMIT 1--
Password: lol (Можно вообще любой)
```
![alt text](user_login.png)

## Подмена JWT
На jwt.io меняем role у токена
![alt text](jwtio.png)
Нужный токен вставлявляем в Cookie auth 

Отправляем запрос на /admin

Получаем результат
![alt text](final.png)