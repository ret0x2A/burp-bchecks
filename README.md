# Примеры скриптов BChecks для Burp Suite

В репозитории примеры скриптов к статье [«Чекеры Burp. Делаем шаблоны BChecks для быстрой разведки»](https://xakep.ru/2025/09/23/burp-bchecks/). 

**Важно!** Скрипты приведены в целях обучения пентестеров (белых хакеров), не используйте скрипты в незаконных целых.

[x-powered-by.bcheck](https://github.com/ret0x2A/burp-bchecks/blob/main/x-powered-by.bcheck) — пример чекера, который ищет интересные заголовки. В данном случае, `X-Powered-By`. Интересен исключительно как пример простейшего скрита.

[gitignore.bcheck](https://github.com/ret0x2A/burp-bchecks/blob/main/gitignore.bcheck) — скрипт ищет забытые файлы `.gitignore`. Внутри файла можно найти то, что разработчик хотел спрятать от посторонних глаз. Чекер умеет перепроверять ответ, отбрасывая ложный статус 200. 

[backup-files.bcheck](https://github.com/ret0x2A/burp-bchecks/blob/main/backup-files.bcheck) — чекер ищет забытые бэкапы. Бэкапы это рай для пентестеров. По бэкапам можно разобрать логику приложения или вовсе найти в них кредсы, секретные токены и прочие «вкусняшки». Появляться бэкапы могут по разному: не удалился файл «.php~» после редактирования. Или, выкатывая обновления, разработчик создал копию «.php.old» и забыл про нее; скрипт бэкапера глюкнул и файл «.php.bak» остался. 

[oob-sql-injection.bcheck](https://github.com/ret0x2A/burp-bchecks/blob/main/oob-sql-injection.bcheck) — чекер заточен по решение лабы [«Blind XXE with out-of-band interaction via XML parameter entities»](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction-using-parameter-entities) из академии PortSwigger. Сделан, как пример работы с SQL Injection.

# Другие ресурсы автора

🔥 Telegram: [Хакинг с ret0x2a](https://t.me/ret0x2A)

🎥 [Youtube-канал](https://www.youtube.com/@ret0x2A) автора

📝 Статьи в [журнале Хакер](https://xakep.ru/author/ret42/)




