# Документация проекта

Материалы по лабораторным разложены по папкам `lr1`…`lr5` в корне проекта;
здесь остались общие для всех лабораторных документы.

| Вопрос | Папка | Что внутри |
|---|---|---|
| Что система должна делать? | [`requirements/`](../lr1/requirements/README.md) | SRS (4 BR, 5 UC, 16 FR, 6 NFR), две схемы состояний, реестр из 18 дефектов |
| Как мы это проверяем? | [`test-design/`](../lr3/test-design/README.md) | план тестирования, чек-лист по всем FR, 52 тест-кейса |
| Что получилось на прогоне? | [`test-results/`](../lr3/test-results/README.md) | результаты и метрики, отчёты о дефектах, покрытие, 14 скриншотов, лог прогона |
| Как проверены HTTP-слой и права? | [`api-security/`](../lr4/api-security/README.md) | описание API и Postman, коллекция, отчёт newman, 14 проверок безопасности |
| Как выглядит и работает в браузерах? | [`ui-compatibility/`](../lr4/ui-compatibility/README.md) | матрица «проверка × браузер»: Chromium, Firefox, WebKit, мобильная эмуляция |
| Сколько выдерживает? | [`performance/`](../lr5/performance/README.md) | план нагрузки, 10 точек прогона, график, точка деградации и узкое место |
| Какое качество кода и связей? | [`engineering/`](../lr5/engineering/README.md) | линтер (что нашёл и что исправил), матрица трассируемости требований |
| Служебное | [`internal/`](internal/README.md) | журнал изменений, разведка, первоначальный план, стартовый промпт |

Разборы лабораторных (не для сдачи, а для памяти) — в [`../archive/`](../archive/README.md).

Отдельно: [`ВОПРОСЫ_И_ОТВЕТЫ.md`](ВОПРОСЫ_И_ОТВЕТЫ.md) — все вопросы к защите с ответами.

## Как читать по порядку

1. [`requirements/`](../lr1/requirements/README.md) — что строим.
2. [`test-design/`](../lr3/test-design/README.md) — как проверяем.
3. [`test-results/`](../lr3/test-results/README.md) — что получили и что нашли.
4. [`api-security/`](../lr4/api-security/README.md), [`ui-compatibility/`](../lr4/ui-compatibility/README.md),
   [`performance/`](../lr5/performance/README.md) — нефункциональная часть.
5. [`engineering/`](../lr5/engineering/README.md) — качество кода и связи требований с тестами.
