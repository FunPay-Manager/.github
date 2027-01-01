# Безопасность

Не создавайте публичный issue об уязвимости. Отправьте приватный отчёт:

- в репозитории, к которому она относится: **Security → Report a vulnerability**;
- если такой кнопки там нет — [в репозитории core](https://github.com/FunPay-Manager/core/security/advisories/new).

Опишите затронутую версию, шаги воспроизведения и возможные последствия. Не прикладывайте настоящие SECRET_KEY, `golden_key`,
токены, `.env` и `vault.dat`.

Модель угроз панели и ноды описана в [SECURITY.md репозитория core](https://github.com/FunPay-Manager/core/blob/main/SECURITY.md).
