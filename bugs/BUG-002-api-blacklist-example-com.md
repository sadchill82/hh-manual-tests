# BUG-002: api.hh.ru блокирует `User-Agent` с `example.com` без диагностируемого сообщения

| Поле | Значение |
|---|---|
| **Severity** | Major |
| **Priority** | P3 |
| **Found by** | sadchill82 |
| **Date** | 2026-05-15 |
| **Environment** | api.hh.ru (production) · curl 8.7 / Java REST-assured 5.5 |
| **Component** | API · Anti-bot |
| **Related TC** | (наблюдение в ходе разработки `hh-api-tests`) |
| **Status** | New |

## Шаги воспроизведения
1. Отправить запрос:
   ```bash
   curl -i "https://api.hh.ru/vacancies?text=Java&per_page=1" \
        -H "HH-User-Agent: hh-tests/1.0 (diploma-student@example.com)"
   ```
2. Посмотреть ответ.

## Фактический результат
```
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8

{"description":"Bad User-Agent header",
 "errors":[{"value":"blacklisted","type":"bad_user_agent"}],
 "request_id":"…"}
```

- Запрос отклоняется с **400**, а не **403**, что нетипично для anti-bot
  политик и сбивает разработчиков клиентов.
- В сообщении нет указания, **почему** UA «blacklisted» (формат? домен?
  фраза?).
- При замене `@example.com` на любой реальный домен (`@yandex.ru`,
  `@gmail.com`) запрос проходит проверку UA (хотя дальше может упасть в 403
  из-за отсутствия OAuth-токена — другая история).

## Ожидаемый результат
Один из двух подходов:
- **A.** Документировать в [API docs](https://api.hh.ru/openapi/) явный список
  запрещённых паттернов в UA (`example.com`, `localhost`, `test.test`, …).
- **B.** Изменить сообщение об ошибке на конкретное:
  `{"value":"contact_email_in_known_dummy_domains_list", "type":"bad_user_agent"}`,
  с примером корректного формата.

## Артефакты
- Полный лог попыток с разными UA — см. диалог разработки `hh-api-tests`
  (раздел «эксперименты с User-Agent»).

## Дополнительно
- Стабильно: 5/5.
- Workaround: использовать UA с реальным e-mail-доменом.
- Бизнес-импакт: внешние разработчики, ставящие плейсхолдер `example.com` в первой итерации, упираются в 400 и тратят время на диагностику.
