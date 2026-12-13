# Ru-Direct

![INCY](https://img.shields.io/badge/INCY-Supported-blue)
![Throne](https://img.shields.io/badge/Throne-Supported-purple)
![Format](https://img.shields.io/badge/Format-JSON-orange)
![Autorouting](https://img.shields.io/badge/Autorouting-Supported-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

Ru-Direct — набор автоматически обновляемых профилей
раздельной маршрутизации для клиентов INCY и Throne.

Проект основан на IT-Club Routing Profile и Bypass Russia
с дополнительными правилами маршрутизации.

## Возможности

- Прямое подключение к российским ресурсам.
- Маршрутизация на основе GeoIP и GeoSite.
- Прямое подключение к доменным зонам .ru, .su и .рф.
- Дополнительные правила для российских сервисов.
- Поддержка локальных сетей IPv4 и IPv6.
- Блокировка аналитических доменов AppsFlyer.
- Поддержка DNS over HTTPS (DoH).
- Централизованное обновление правил.
- Интеграция с подписками 3x-ui для INCY.
- Поддержка Xray-core и sing-box.

## Поддерживаемые клиенты

| Клиент | Ядро | Профиль |
| --- | --- | --- |
| INCY | Xray-core | [routing-ru.json](./routing-ru.json) |
| Throne | sing-box | [routing-ru-throne.json](./routing-ru-throne.json) |

## Принцип маршрутизации

| Категория трафика | Маршрут |
| --- | --- |
| Российские домены | DIRECT |
| Российские IP-адреса | DIRECT |
| Локальные сети IPv4 и IPv6 | DIRECT |
| Дополнительные российские сервисы | DIRECT |
| Аналитические домены AppsFlyer | BLOCK |
| Остальные ресурсы | PROXY |

## Установка

### INCY

Профиль поддерживает механизм Autorouting
и интеграцию с подписками 3x-ui.

1. Открыть настройки подписки в 3x-ui.
2. Перейти во вкладку INCY.
3. Включить маршрутизацию.
4. Указать Raw-ссылку на профиль.
5. Сохранить настройки.
6. Обновить подписку в INCY.

Ссылка на профиль:

```text
https://raw.githubusercontent.com/creator706/incy-routing-ru/main/routing-ru.json
```

### Throne

Профиль использует нативный формат маршрутизации Throne.

1. Скачать файл routing-ru-throne.json.
2. Открыть настройки маршрутизации Throne.
3. Импортировать профиль.
4. Активировать Ru-Direct.

Ссылка на профиль:

```text
https://raw.githubusercontent.com/creator706/incy-routing-ru/main/routing-ru-throne.json
```

Интеграция маршрутизации Throne с подписками 3x-ui
находится на этапе тестирования.

## Автоматическое обновление

Профили размещаются в едином репозитории GitHub.

INCY поддерживает автоматическое получение изменений
через механизм Autorouting.

Для Throne автоматическое обновление требует настройки
удалённого профиля маршрутизации.

## Используемые проекты

- [INCY](https://github.com/INCY-DEV)
- [Throne](https://github.com/throneproj/Throne)
- [3x-ui](https://github.com/MHSanaei/3x-ui)
- [Xray-core](https://github.com/XTLS/Xray-core)
- [sing-box](https://github.com/SagerNet/sing-box)
- [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat)
- [RunetFreedom](https://github.com/runetfreedom/russia-v2ray-rules-dat)
- IT-Club Routing Profile

## Планы развития

- [x] Подготовка профиля INCY.
- [x] Интеграция INCY с подписками 3x-ui.
- [x] Подготовка профиля Throne.
- [ ] Тестирование профиля Throne.
- [ ] Интеграция Throne с подписками 3x-ui.
- [ ] Расширение списков маршрутизации.
- [ ] Автоматическая проверка синтаксиса JSON.
- [ ] Поддержка дополнительных клиентов.

## Обратная связь

Предложения, замечания и сообщения об ошибках
можно оставлять в разделе Issues.

## Примечание

Репозиторий распространяет исключительно профили
маршрутизации и не содержит персональных данных,
ключей доступа или конфигураций VPN-серверов.
