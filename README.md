# 📋 hh.ru — Manual Test Cases

Ручные тест-кейсы, smoke-чеклист и баг-репорты для hh.ru. 25 кейсов по 6 функциональным областям, traceability к автотестам, 2 реальные находки из дипломной работы.

Часть дипломного проекта **QA.Guru** (Java Base): [UI](https://github.com/sadchill82/hh-ui-tests) / [API](https://github.com/sadchill82/hh-api-tests) / [Mobile](https://github.com/sadchill82/hh-mobile-tests) / Manual.

---

## 📁 Структура

- `hh-manual-tests/`
  ├─ `README.md`
  ├─ `checklist.md` — smoke-чеклист на ~15 минут
  ├─ `cases/` — 25 подробных тест-кейсов
  │&nbsp;&nbsp;├─ `01-vacancy-search.md` (5 кейсов)
  │&nbsp;&nbsp;├─ `02-search-filters.md` (5)
  │&nbsp;&nbsp;├─ `03-vacancy-detail.md` (4)
  │&nbsp;&nbsp;├─ `04-auth-registration.md` (5)
  │&nbsp;&nbsp;├─ `05-resume.md` (3)
  │&nbsp;&nbsp;└─ `06-mobile-app.md` (3)
  └─ `bugs/`
  &nbsp;&nbsp;&nbsp;&nbsp;├─ `_template.md`
  &nbsp;&nbsp;&nbsp;&nbsp;├─ `BUG-001-yoshkar-ola-geo-redirect.md`
  &nbsp;&nbsp;&nbsp;&nbsp;└─ `BUG-002-api-blacklist-example-com.md`

---

## 📋 Тест-кейсы

| ID | Название | Приоритет | Авто |
|---|---|---|---|
| **🔍 Поиск** ([01-vacancy-search.md](cases/01-vacancy-search.md)) ||||
| TC-001 | Поиск по ключевому слову возвращает релевантную выдачу | Critical | ✅ UI |
| TC-002 | Поиск без ключевого слова выдаёт все вакансии | Major | — |
| TC-003 | Поиск по длинному запросу > 250 символов | Minor | — |
| TC-004 | Поиск с XSS-payload не выполняет код | Critical | — |
| TC-005 | Подсказки поиска появляются при вводе | Major | — |
| **🎛 Фильтры** ([02-search-filters.md](cases/02-search-filters.md)) ||||
| TC-006 | Фильтр по региону сужает выдачу | Critical | ⚠️ частично |
| TC-007 | Фильтр по форме занятости «Полная» | Critical | ✅ UI |
| TC-008 | Фильтр «Указан доход» оставляет только вакансии с salary | Major | ✅ API |
| TC-009 | Фильтр по зарплате — отрицательное значение | Minor | — |
| TC-010 | Снятие фильтра возвращает исходную выдачу | Major | — |
| **📄 Карточка вакансии** ([03-vacancy-detail.md](cases/03-vacancy-detail.md)) ||||
| TC-011 | Открытие карточки из выдачи | Critical | ✅ API |
| TC-012 | Открытие карточки в новой вкладке (Ctrl+Click) | Major | — |
| TC-013 | GET несуществующей вакансии возвращает 404 | Major | ✅ API |
| TC-014 | «Откликнуться» неавторизованному предлагает войти | Critical | — |
| **🔐 Авторизация** ([04-auth-registration.md](cases/04-auth-registration.md)) ||||
| TC-015 | Открытие формы входа с главной | Critical | — |
| TC-016 | Регистрация с уже существующим e-mail | Critical | — |
| TC-017 | Логин с неверным паролем | Critical | — |
| TC-018 | Логаут очищает сессию | Major | — |
| TC-019 | Восстановление пароля по e-mail | Major | — |
| **👤 Резюме** ([05-resume.md](cases/05-resume.md)) ||||
| TC-020 | Создание нового резюме | Critical | — |
| TC-021 | Резюме без обязательных полей не сохраняется | Critical | — |
| TC-022 | Удаление резюме требует подтверждения | Major | — |
| **📱 Mobile** ([06-mobile-app.md](cases/06-mobile-app.md)) ||||
| TC-023 | Первый запуск показывает диалог выбора языка | Major | ✅ Mobile |
| TC-024 | Переключение языка сохраняется между запусками | Major | — |
| TC-025 | Запрет на доступ к контенту без авторизации | Critical | ⚠️ частично |

**Итого:** 25 кейсов, 9 покрыто автотестами полностью или частично.

---

## ✅ Smoke-чеклист

[checklist.md](checklist.md) — компактный список для прогона перед релизом, ~15 минут. Покрывает web и mobile + cross-cutting проверки (консоль без ошибок, XSS).

---

## 🐞 Баг-репорты

Шаблон: [bugs/_template.md](bugs/_template.md).

| ID | Severity | Summary |
|---|---|---|
| [BUG-001](bugs/BUG-001-yoshkar-ola-geo-redirect.md) | Minor | Главная hh.ru редиректит на региональный поддомен по IP без согласия |
| [BUG-002](bugs/BUG-002-api-blacklist-example-com.md) | Major | api.hh.ru блокирует UA с `example.com` без диагностируемого сообщения |

Оба бага найдены в ходе разработки автотестов и помешали мне как разработчику клиента — отсюда они и появились в репорте.

---

## 📐 Формат кейса

```
### TC-XXX: Название

| Поле | Значение |
|---|---|
| Приоритет | Critical / Major / Minor / Trivial |
| Тип | Functional / UI / Security / Negative / ... |
| Компонент | UI / API / Mobile |
| Автоматизирован | ссылка на TestClass#method или — |

Предусловия: что подготовить.
Шаги: атомарные действия.
Ожидаемый результат: что должно произойти.
```

---

## 📃 Лицензия

Проект создан в рамках курса **QA.Guru** (Java Base) и предназначен для обучения.
