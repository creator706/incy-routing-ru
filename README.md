# Ru-Direct

![Platform](https://img.shields.io/badge/Platform-INCY-blue)
![Format](https://img.shields.io/badge/Format-JSON-orange)
![Autorouting](https://img.shields.io/badge/Autorouting-Supported-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

Автоматически обновляемый профиль раздельной
маршрутизации для клиента INCY.

Проект основан на IT-Club Routing Profile
и дополнен собственными правилами маршрутизации.

## Возможности

- Прямое подключение к российским ресурсам.
- Раздельная маршрутизация трафика.
- Поддержка локальных сетей IPv4 и IPv6.
- Использование DNS over HTTPS (DoH).
- Блокировка отдельных аналитических доменов.
- Использование баз GeoIP и GeoSite.
- Поддержка автоматического обновления Autorouting.
- Интеграция с подписками 3x-ui.

## Принцип работы

| Категория трафика | Маршрут |
| --- | --- |
| Российские домены | DIRECT |
| Российские IP-адреса | DIRECT |
| Локальные сети | DIRECT |
| Заблокированные правилами домены | BLOCK |
| Остальные ресурсы | PROXY |

## Установка

### Через 3x-ui

1. Открыть настройки подписки INCY.
2. Включить маршрутизацию.
3. Указать Raw-ссылку на файл routing.json.
4. Сохранить настройки.
5. Обновить подписку в клиенте INCY.

### Файл конфигурации

[Routing Profile — routing.json](./routing.json)

## Обновление

Профиль поддерживает механизм INCY Autorouting.
При соответствующей настройке изменения
загружаются клиентом автоматически.

## Используемые проекты

- [INCY](https://github.com/INCY-DEV)
- [3x-ui](https://github.com/MHSanaei/3x-ui)
- [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat)
- IT-Club Routing Profile

## Обратная связь

Предложения, замечания и сообщения об ошибках
можно оставлять в разделе Issues.

## Примечание

Проект распространяет только правила маршрутизации.
VPN-серверы и персональные данные подключения
в репозитории не размещаются.
