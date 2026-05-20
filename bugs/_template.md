# Шаблон баг-репорта

```markdown
# BUG-XXX: <короткое summary одной строкой>

| Поле | Значение |
|---|---|
| **Severity** | Blocker / Critical / Major / Minor / Trivial |
| **Priority** | P1 / P2 / P3 / P4 |
| **Found by** | Tester name |
| **Date** | YYYY-MM-DD |
| **Environment** | Browser / OS / build / app version |
| **Component** | UI / API / Mobile / Backend / Infra |
| **Related TC** | TC-XXX (если из чеклиста) |
| **Status** | New / Open / In progress / Fixed / Closed |

## Шаги воспроизведения
1. ...
2. ...
3. ...

## Фактический результат
...

## Ожидаемый результат
...

## Артефакты
- Screenshot: `bugs/attachments/bug-XXX-screen.png`
- Video: link / file
- Logs: `bugs/attachments/bug-XXX.log`

## Дополнительно
- Стабильно воспроизводится? (5/5 / 1/5)
- Регрессия от какого билда?
- Workaround есть?
```

## Severity vs Priority

- Severity — насколько баг повреждает функциональность (технический уровень).
- Priority — как срочно его чинить (бизнес-уровень).

Не всегда совпадают. Сломавшийся логотип на лендинге — severity Trivial, но priority P2, если маркетинг запускает кампанию.
