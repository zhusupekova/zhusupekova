<p align="center">
  <a href="https://sezim-zhusupekova.ai.studio/"><img src="assets/profile-banner.gif" width="100%" alt="Сезим Жусупекова — Full-stack разработчик · React, TypeScript, Node.js, PostgreSQL"></a>
</p>

**Full Stack разработчик · Бишкек, Кыргызстан**<br>
Ищу удалённую работу на позиции Junior Full Stack Developer или стажировку Software Engineer Intern.

[Портфолио](https://sezim-zhusupekova.ai.studio/) · [Резюме (PDF)](https://zhusupekova.github.io/cv/Sezim-Zhusupekova-CV-RU.pdf) · [LinkedIn](https://www.linkedin.com/in/sezim-zhusupekova-18330a457/) · [Instagram](https://www.instagram.com/astreavellee/) · [English](README.md)

Разрабатываю веб-приложения на React, TypeScript, Node.js и PostgreSQL. Мне интересно, как разные пользователи работают с одними и теми же данными и как сохранить согласованность данных при сбоях.

## Три проекта с примерами кода

Архитектура проектов · [Vektor](https://github.com/zhusupekova/vektor-crm/blob/main/docs/engineering.md#implementation-guide) · [SyncFlow Hub](https://github.com/zhusupekova/syncflow-integrations/blob/main/docs/engineering.md#implementation-guide) · [Fetchy](https://github.com/zhusupekova/fetchy-delivery/blob/main/docs/engineering.md#implementation-guide)

### [Vektor](https://github.com/zhusupekova/vektor-crm) · CRM для команды

Объединила изменение задачи и запись в журнал действий в одну транзакцию PostgreSQL. Если запись в журнал не проходит, изменение задачи отменяется. В тестах проверяю откат и права исполнителя.

[Демо](https://zhusupekova.github.io/Vektor/) · [Документация API](https://zhusupekova.github.io/Vektor/api-docs/) · [Код](https://github.com/zhusupekova/vektor-crm/blob/main/src/db/taskWrites.ts) · [Тесты](https://github.com/zhusupekova/vektor-crm/blob/main/tests/tasks.test.mjs) · [CI и покрытие](https://github.com/zhusupekova/vektor-crm/actions)

### [SyncFlow Hub](https://github.com/zhusupekova/syncflow-integrations) · Тестовый сервис платежей

Платёжная система может прислать одно событие несколько раз. Сохраняю идентификаторы событий в SQLite, чтобы перезапуск сервера не приводил к повторной обработке заказа. Для фоновых задач реализовала очередь с повторными попытками.

[Демо](https://zhusupekova.github.io/SyncFlow-Hub/) · [Очередь](https://github.com/zhusupekova/syncflow-integrations/blob/main/server/queue.ts) · [Тесты восстановления](https://github.com/zhusupekova/syncflow-integrations/blob/main/tests/payments.test.mjs) · [CI и покрытие](https://github.com/zhusupekova/syncflow-integrations/actions)

### [Fetchy](https://github.com/zhusupekova/fetchy-delivery) · Прототип сервиса доставки

Связала интерфейсы клиента и курьера через общее состояние в браузере. Откройте демо в двух вкладках одного браузера и завершите доставку в первой. Во второй изменится счётчик заказов.

[Демо](https://zhusupekova.github.io/Fetchy/) · [Код](https://github.com/zhusupekova/fetchy-delivery/blob/main/src/App.tsx) · [Тест с двумя вкладками](https://github.com/zhusupekova/fetchy-delivery/blob/main/tests/preview.test.mjs)

<details>
<summary>Локальный запуск и ограничения демо</summary>

Публичные демо работают в браузере. Для API Vektor с PostgreSQL и воркера с хранилищем SQLite в SyncFlow следуйте инструкциям локального запуска в репозиториях. SyncFlow имитирует оплату без списания средств с карты. В публичном демо SyncFlow серверные операции, включая сквозной сценарий, отключены.

</details>

## Интерфейсы

- [AK-TISH](https://zhusupekova.github.io/AK-TISH/) — двуязычный сайт стоматологии с 3D-моделью зуба и формой записи. [Код](https://github.com/zhusupekova/ak-tish-dental)
- [Sezim’s Ramen](https://zhusupekova.github.io/Sezim-s-ramen/) — интерактивная раменная с управлением камерой. [Код](https://github.com/zhusupekova/ramen-3d)
- [Atelier](https://zhusupekova.github.io/Atelier/) — магазин одежды с фильтрами и корзиной. [Код](https://github.com/zhusupekova/atelier-storefront)

## Ещё проекты с исходным кодом

| Проект | Что посмотреть |
| --- | --- |
| [Turner](https://github.com/zhusupekova/turner-construction) | Фильтры по отраслям и проверка формы заявки |
| [NovaDom](https://github.com/zhusupekova/novadom-estimator) | Расчёт стоимости ремонта в сомах |
| [RelayBoard](https://github.com/zhusupekova/relayboard-realtime) | Обновление канбан-доски через WebSocket |
| [Ornament](https://github.com/zhusupekova/ornament-interiors) | Каталог услуг и форма консультации |
| [JYLMAY](https://github.com/zhusupekova/jylmay-dental) | Интерактивная 3D-модель зуба и запись на приём |
| [AutoDeutsche](https://github.com/zhusupekova/autodeutsche-service) | Поля записи в сервис с учётом автомобиля |
| [Yukie Natori Bishkek](https://github.com/zhusupekova/yukie-natori-salon) | Многоязычный каталог, корзина и запись |

---

Изучаю программную инженерию в КГТУ им. И. Раззакова. Планирую завершить бакалавриат в 2027 году. Кыргызский — родной, русский — свободно, английский — B2.
