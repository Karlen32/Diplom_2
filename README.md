# Diplom_2 — API-автотесты «Stellar Burgers»

Вторая часть дипломного проекта Яндекс Практикума: автотесты REST API сервиса [Stellar Burgers](https://stellarburgers.education-services.ru).

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![requests](https://img.shields.io/badge/requests-555555?style=flat-square)
![Allure](https://img.shields.io/badge/Allure-FF6B00?style=flat-square)

## Что покрыто

- **Регистрация:** уникальный пользователь, повторная регистрация, отсутствие обязательного поля (параметризация)
- **Логин:** существующий пользователь, неверные логин и пароль
- **Профиль:** изменение данных с авторизацией и без
- **Заказы:** создание с авторизацией и без, без ингредиентов, с неверным хешем ингредиента; получение заказов пользователя

Проверяются код ответа и тело. Созданные пользователи удаляются фикстурой после теста.

## Структура

```
helpers/api_client.py    обёртка над requests
helpers/user_helper.py   регистрация, авторизация, удаление пользователя
data/                    тестовые данные
tests/                   тесты по ручкам API
conftest.py              фикстуры
```

## Запуск

```bash
pip install -r requirements.txt
pytest                                  # результаты Allure пишутся в allure-results/
allure serve allure-results
```
