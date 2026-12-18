## Источник данных

источник: Victoria Metrics 


## Панели и метрики

Верхний блок построен по подходу RED (трафик, ошибки, задержка), нижний по подходу USE (использование и насыщение ресурсов).

| Панель | Метрика | Зачем |
|---|---|---|
| Реплики scrapper | `linktracker_links_added_total` (число серий) | Видно, сколько подов работает |
| Статус по пробе | `linktracker_probe_requests_total` | Быстрый ответ, доступен ли сервис пользователю |
| RPS, RPS по маршрутам | `linktracker_http_requests_total` | Трафик |
| Доля ошибок 5xx, ошибки 4xx и 5xx | `linktracker_http_requests_total` | Ошибки: серверные отличаем от клиентских |
| Задержка p95, перцентили p50/p95/p99 | `linktracker_http_request_duration_seconds` | Скорость ответа; перцентили показывают «хвост», который среднее скрывает |
| Проверки ссылок | `linktracker_link_checks_total` | Здоровье фоновой работы и внешних API |
| Бизнес-операции | `linktracker_links_added_total`, `_removed_total`, `linktracker_notifications_created_total` | Что делают пользователи |
| Горутины | `go_goroutines` | Насыщение: рост может означать утечку |
| Память | `process_resident_memory_bytes`, `go_memstats_alloc_bytes` | Использование памяти относительно лимита пода (256 МиБ) |
| CPU | `process_cpu_seconds_total` | Использование процессора |
| Пауза GC | `go_gc_duration_seconds` | Влияние сборщика мусора на работу |
| SLA пробера | `linktracker_probe_requests_total` | Доля успешных проб за период, цель 99% |
| Успешность проб | `linktracker_probe_requests_total` | Динамика по каждой пробе относительно линии 99% |


## Поведение при сбое

При включении ошибок (`FAULT_ERROR_RATE`) растёт доля 5xx, статус по пробе показывает сбой, SLA пробера падает ниже, чем был(90%).

## Комментарий к скринкасту

В скринкасте изначально показаны дашборды без ошибок, а затем(после паузы записи) с искусственными ошибками.

## PostgresSQL Expoter не импортировал