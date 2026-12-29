# Stellar Burgers · UI

Проверяю оформление заказа и работу личного кабинета в Chrome и Firefox. Действия пользователя вынесены в Page Object, локаторы хранятся отдельно.

## Что внутри

- [Лента заказов](tests/test_order_list_page.py) — оформляю заказ, проверяю наличие заказов из истории в общей ленте и изменение счётчиков.
- [Конструктор](tests/test_constructor_page.py) — карточка ингредиента, добавление в корзину, оформление заказа.
- [Вход](tests/test_login_page.py) и [профиль](tests/test_profile_page.py) — восстановление пароля, переходы и выход.

[Фикстуры](conftest.py) создают пользователей через API и запрашивают их удаление после теста. [BasePage](pages/base_page.py) содержит явные ожидания Selenium. На общем стенде параллельные заказы могут повлиять на проверки счётчиков.

## Запуск

Python 3.12. Выполняй команды из корня этого репозитория в отдельном виртуальном окружении.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest --collect-only -q tests
```

В Linux или macOS для активации используй `source .venv/bin/activate`. Ожидается 17 кейсов.

Для запуска нужен установленный Chrome или Firefox и совместимый драйвер либо доступ к Selenium Manager. Выбери одну команду для нужного браузера. Каждый запуск очищает локальную папку allure-results.

Полный запуск обращается к учебному стенду из [urls.py](urls.py), создаёт данные и требует разрешённого доступа. Для просмотра отчёта после запуска используй `allure serve allure-results` с установленным Allure CLI. Не публикуй необработанные результаты с данными пользователей.

```sh
python -m pytest -q tests --browser=chrome --alluredir=allure-results --clean-alluredir
python -m pytest -q tests --browser=firefox --alluredir=allure-results --clean-alluredir
```

[GitHub Actions](.github/workflows/checks.yml) проверяет сбор тестов без обращения к стенду. Полный прогон запускается отдельно.
