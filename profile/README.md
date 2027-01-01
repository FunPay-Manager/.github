<img src="https://raw.githubusercontent.com/FunPay-Manager/.github/main/profile/banner.svg" alt="FunPay Manager" width="100%">

<h1 align="center">Все аккаунты FunPay в одном окне</h1>

<p align="center">Бесплатная программа для продавцов <a href="https://funpay.com">FunPay</a>: чаты, лоты и автоответы.<br>Аккаунты работают на вашем сервере круглосуточно, компьютер можно выключать.</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FunPay-Manager/.github/main/profile/img/btn-soon-dark.png"><img src="https://raw.githubusercontent.com/FunPay-Manager/.github/main/profile/img/btn-soon-light.png" alt="Скоро для Windows" height="48"></picture>
  &nbsp;
  <a href="https://github.com/FunPay-Manager/Panel/blob/main/docs/deployment.md"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FunPay-Manager/.github/main/profile/img/btn-install-dark.png"><img src="https://raw.githubusercontent.com/FunPay-Manager/.github/main/profile/img/btn-install-light.png" alt="Как установить" height="48"></picture></a>
</p>

<p align="center"><sub>Бета-версия для Windows 10 и 11. Понадобится свой сервер на Linux. Проект не связан с FunPay.</sub></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FunPay-Manager/.github/main/profile/img/panel-dark.png">
  <img src="https://raw.githubusercontent.com/FunPay-Manager/.github/main/profile/img/panel-light.png" alt="Окно программы: слева разделы и список чатов, справа переписка с покупателем и его отзыв на 5 звёзд" width="100%">
</picture>

## Чаты

Переписка с покупателями по каждому аккаунту: история, новые сообщения, отзывы. На частые вопросы можно отвечать готовыми шаблонами. О сообщениях и заказах программа сообщит в Windows, а если создать в Telegram своего бота и подключить его, то и туда, даже когда компьютер выключен.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FunPay-Manager/.github/main/profile/img/chats-dark.png">
  <img src="https://raw.githubusercontent.com/FunPay-Manager/.github/main/profile/img/chats-light.png" alt="Раздел «Чаты»: список покупателей и ответ, готовый к отправке" width="100%">
</picture>

## Лоты

Создавайте, меняйте и удаляйте лоты, не открывая сайт. Включите автоподнятие, и активные лоты будут подниматься сами, как только FunPay это разрешит. Лоты с игровой валютой оно не трогает.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FunPay-Manager/.github/main/profile/img/lots-dark.png">
  <img src="https://raw.githubusercontent.com/FunPay-Manager/.github/main/profile/img/lots-light.png" alt="Раздел «Лоты»: включённое автоподнятие и таблица лотов с ценами и статусами" width="100%">
</picture>

## Автоответчик

Здоровается с новыми покупателями, отвечает на частые вопросы и отзывы, благодарит за оплату. Тексты вы задаёте сами и можете заранее проверить, что он ответит. Если вы написали покупателю сами, автоответчик молчит в этом чате 30 минут, время можно изменить. Скачивать его отдельно не нужно, достаточно включить в разделе «Плагины».

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FunPay-Manager/.github/main/profile/img/autoresponder-dark.png">
  <img src="https://raw.githubusercontent.com/FunPay-Manager/.github/main/profile/img/autoresponder-light.png" alt="Проверка автоответчика: на вопрос о цене и сроках он подобрал приветствие и два ответа" width="100%">
</picture>

## Как начать

Нужны компьютер с Windows 10 или 11 и сервер на Linux: Ubuntu 22.04 или новее, публичный IP, от 1 ГБ памяти. Такой сервер (VPS) арендуют у любого хостинга, одного хватит на несколько аккаунтов. Платите вы только за него, программа бесплатная.

1. [Скачайте панель](https://github.com/FunPay-Manager/Panel/releases) — это программа для компьютера. При первом запуске задайте мастер-пароль, он защищает доступ к вашим серверам. Запишите его: восстановить его нельзя.
2. Добавьте в панели свой сервер и [установите на него ноду](https://github.com/FunPay-Manager/Panel/blob/main/docs/deployment.md). Нода — это часть программы, которая держит аккаунты в сети. Если сервер уже есть, установка займёт около 10 минут: откройте в Windows «Терминал» или PowerShell, подключитесь командой `ssh root@IP-сервера` (IP и пароль выдаёт хостинг), вставьте команду и настройки из панели, затем откройте порт 7443 на сайте хостинга. Что и куда вставлять, расписано в инструкции.
3. Добавьте аккаунт FunPay по его ключу `golden_key`. Чтобы найти ключ в Chrome или Edge, войдите на funpay.com, нажмите F12 и откройте «Приложение» (Application) → Cookies → funpay.com. Скопируйте значение из строки `golden_key`.

## Безопасно ли вводить golden_key

`golden_key` — это cookie, по которой FunPay узнаёт, что вы вошли в аккаунт. С этим ключом можно войти без пароля, поэтому никому его не показывайте. Что с ним делает программа:

- Ключ хранится только на вашем сервере, в зашифрованном виде. Панель передаёт его туда по защищённому соединению и у себя не сохраняет.
- С вашего сервера ключ уходит только на funpay.com. Своего сервера у проекта нет, нам ключ не попадает.
- Плагины (дополнения вроде автоответчика) ключ не видят.

Шифрование не поможет, если посторонний получит полный доступ к серверу, поэтому никому не давайте пароль от него. Подробнее — в [описании безопасности](https://github.com/FunPay-Manager/Panel/blob/main/SECURITY.md).

## Помощь и разработка

- Что-то не работает или есть идея — [напишите нам на GitHub](https://github.com/FunPay-Manager/Panel/issues/new/choose), понадобится бесплатный аккаунт.
- Не хватает функции — [напишите свой плагин](https://github.com/FunPay-Manager/Node/blob/main/plugins/README.md) на JavaScript.
- Исходный код: [панель](https://github.com/FunPay-Manager/Panel) и [нода](https://github.com/FunPay-Manager/Node), лицензия MIT.

Программа в бете, возможны ошибки. Автоматизация может противоречить правилам площадки: используйте на свой риск.
