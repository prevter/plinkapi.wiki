# Получение токена авторизации
Для получения токена нет простых способов. Два варианта получить его это либо перехватить трафик приложения и найти в хэдэрах строку:  
`Authorization: Token [ТОКЕН]`,  
либо воспользоватся python скриптом (не факт что он у вас сработает):
```python
import requests,json
#SMS
api = "https://plink.tech/"
headers = {
    "Accept": "application/json",
    "User-Agent": "Prevter Token Auth Tool",
    "Content-Type": "application/json; charset=UTF-8",
    "Host": "plink.tech",
}
phone = input("Введите ваш телефон >> ")
#r1 = requests.post(api+"register/","{\"phone\" : "+phone+"}",headers=headers)
code = input("Введите код из смс >> ")
r2 = requests.post(api+"activate/","{\"phone\" : "+phone+",\"token\" : "+code+"}",headers=headers)
print(r2.text)
print("Токен:",json.loads(r2.text)["token"])
```

***
Дальше этот токен нужно ввести в файл config.php (в папке wrappers лежит файл config.php.example). 
Готово! Теперь можно использовать все инструменты библиотеки.