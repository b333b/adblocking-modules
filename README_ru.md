[🇬🇧](README.md)

# adblocking-modules

Модули Shadowrocket, которые убирают рекламу и промоматериалы и блокируют отслеживание в российских приложениях для iOS.

## Установка

В Shadowrocket откройте Config → Modules, нажмите **+** и вставьте ссылку на модуль.
Включите расшифровку HTTPS и разрешите доверие к корневому сертификату Shadowrocket в iOS (Настройки → Основные → Об этом устройстве → Доверие сертификатам).

| Приложение | Модуль |
|---|---|
| Авито | [https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Avito/avito.sgmodule](https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Avito/avito.sgmodule) |
| МегаФон | [https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Megafon/megafon.sgmodule](https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Megafon/megafon.sgmodule) |
| Ozon Банк | [https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Ozon/ozon-bank.sgmodule](https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Ozon/ozon-bank.sgmodule) |
| Маркетплейс Ozon | [https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Ozon/ozon-marketplace.sgmodule](https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Ozon/ozon-marketplace.sgmodule) |
| Исключения MITM для Ozon | [https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Ozon/ozon-mitm-exclude.sgmodule](https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Ozon/ozon-mitm-exclude.sgmodule) |
| Яндекс Карты | [https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Yandex/yandex-maps.sgmodule](https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Yandex/yandex-maps.sgmodule) |
| Яндекс Еда | [https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Yandex/yandex-eats.sgmodule](https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Yandex/yandex-eats.sgmodule) |
| Яндекс Маркет | [https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Yandex/yandex-market.sgmodule](https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Yandex/yandex-market.sgmodule) |
| Яндекс Go | [https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Yandex/yandex-go.sgmodule](https://raw.githubusercontent.com/b333b/adblocking-modules/refs/heads/main/Yandex/yandex-go.sgmodule) |

После выхода новой версии модуля обновите его в Shadowrocket, затем принудительно закройте приложение и откройте его снова.

## Примечания

- У модулей для МегаФона, Ozon Банка, маркетплейса Ozon, Яндекс Еды и Яндекс Маркета есть переключатели в настройках. В МегаФоне изменения могут стать видны только со второго запуска.
- Пока модуль включён, его правила действуют на весь трафик, в том числе на трафик других приложений.
- Модуль для маркетплейса Ozon отключает проверку серверных сертификатов в Shadowrocket, потому что `api.ozon.ru` её не проходит. Пока модуль включён, проверка отключена для всех хостов, чей трафик расшифровывается, включая хосты из других модулей и вашей конфигурации.
- Модуль исключений MITM для Ozon отключает расшифровку HTTPS для двух хостов Ozon Банка. Установите его, если другая конфигурация расшифровывает трафик всех хостов `*.ozon.ru`.
- Модуль для Яндекс Go оставляет рекламу в Лавке, потому что Shadowrocket не может расшифровать её трафик.
- Скрипт `Ozon/Script/ozon-bank-debug.js` предназначен для диагностики и не подключён ни к одному модулю. При включении он показывает перехваченные персональные данные (имя, адрес электронной почты, номер телефона, идентификаторы карт) на страницах `finance.ozon.ru/__dump` без аутентификации. Отключите скрипт после диагностики.

Техническая документация — [AGENTS.md](AGENTS.md).
