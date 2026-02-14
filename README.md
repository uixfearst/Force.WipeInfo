# WipeInfoMain — плагин RocketMod для Unturned

**Версия:** 1.0  
**Совместимость:** RocketMod 3.26.1.1, Unturned 3.0+  

---

## Описание

Плагин **WipeInfoMain** показывает игрокам информацию о последнем и следующем вайпе через команду `/wipe`.  
Администраторы могут изменять даты вайпов прямо в игре через команду `/setwipe`.  

Все сообщения и цвета настраиваются через XML-конфигурацию, поддерживается безопасный **Rich Text**.

---

## Возможности

- Команда `/wipe` для игроков:
  - Показывает дату последнего вайпа.
  - Показывает дату следующего вайпа.
  - Поддержка кастомного префикса и цветов.
  - Кулдаун между использованием команды, отображающий оставшееся время (по умолчанию 30 секунд).

- Команда `/setwipe` для администраторов:
  - Изменяет даты последнего и следующего вайпа через чат.
  - Выводит подтверждение об успешном изменении с использованием текста и цветов из конфигурации.
  - Проверяет правильность формата даты (`dd.MM.yyyy`).

- Полностью настраиваемые сообщения в **XML**:
  - Титул, префикс, сообщения, даты, ошибки и кулдаун.
  - Сообщения и цвета можно менять без редактирования кода.

- Безопасный Rich Text:
  - Все теги `<color=#HEX>` закрыты.
  - Нет вложенных тегов, чтобы чат Unturned отображал сообщения корректно.

- Глобальный словарь кулдаунов для игроков, чтобы предотвратить повторное использование команды слишком часто.

---
## Конфигурация

Пример **WipeInfoMain.xml**:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Configuration>
  <Prefix>[WIPE]</Prefix>
  <PrefixColor>#FF8C00</PrefixColor>
  <Title>Информация о вайпе:</Title>
  <TitleColor>#00FFFF</TitleColor>
  <LastWipeMessage>Последний вайп был:</LastWipeMessage>
  <NextWipeMessage>Следующий вайп будет:</NextWipeMessage>
  <LastWipeMessageColor>#FFD700</LastWipeMessageColor>
  <NextWipeMessageColor>#FFFF00</NextWipeMessageColor>
  <LastWipeDate>14.02.2026</LastWipeDate>
  <NextWipeDate>14.03.2026</NextWipeDate>
  <DateColor>#F0FFFF</DateColor>
  <CooldownSeconds>30</CooldownSeconds>
  <CooldownMessage>Подождите {time} секунд перед повторным использованием команды</CooldownMessage>
  <CooldownMessageColor>#FF0000</CooldownMessageColor>
  <SetWipeMessage>Даты вайпов были успешно обновлены!</SetWipeMessage>
  <SetWipeMessageColor>#00FF00</SetWipeMessageColor>
  <InvalidSyntaxMessage>Неверный формат даты! Используйте dd.MM.yyyy</InvalidSyntaxMessage>
  <InvalidSyntaxMessageColor>#FF0000</InvalidSyntaxMessageColor>
  <InvalidDateFormatMessage>Неверный формат даты! Используйте dd.MM.yyyy</InvalidDateFormatMessage>
  <InvalidDateFormatMessageColor>#FF0000</InvalidDateFormatMessageColor>
</Configuration>
```

Описание полей XML

| Поле                            | Описание                                                          |
| ------------------------------- | ----------------------------------------------------------------- |
| `Prefix`                        | Префикс для всех сообщений в чате                                 |
| `PrefixColor`                   | Цвет префикса (HEX)                                               |
| `Title`                         | Заголовок для сообщения `/wipe`                                   |
| `TitleColor`                    | Цвет заголовка (HEX)                                              |
| `LastWipeMessage`               | Текст перед датой последнего вайпа                                |
| `NextWipeMessage`               | Текст перед датой следующего вайпа                                |
| `LastWipeMessageColor`          | Цвет текста "Последний вайп"                                      |
| `NextWipeMessageColor`          | Цвет текста "Следующий вайп"                                      |
| `LastWipeDate`                  | Дата последнего вайпа (`dd.MM.yyyy`)                              |
| `NextWipeDate`                  | Дата следующего вайпа (`dd.MM.yyyy`)                              |
| `DateColor`                     | Цвет даты вайпов                                                  |
| `CooldownSeconds`               | Время кулдауна команды `/wipe` (секунды)                          |
| `CooldownMessage`               | Сообщение при кулдауне, `{time}` заменяется на оставшиеся секунды |
| `CooldownMessageColor`          | Цвет сообщения о кулдауне                                         |
| `SetWipeMessage`                | Сообщение при успешном изменении дат вайпов                       |
| `SetWipeMessageColor`           | Цвет сообщения о успешном изменении                               |
| `InvalidSyntaxMessage`          | Сообщение при неверном синтаксисе команды `/setwipe`              |
| `InvalidSyntaxMessageColor`     | Цвет сообщения о синтаксисе                                       |
| `InvalidDateFormatMessage`      | Сообщение при неверном формате даты                               |
| `InvalidDateFormatMessageColor` | Цвет сообщения о формате даты                                     |

Команды
```/wipe``` — для игроков

- Показывает последнюю и следующую дату вайпа.

- Префикс и цвета берутся из XML-конфигурации.

- Учитывает кулдаун, заданный в ```<CooldownSeconds>.```

Пример вывода:

[WIPE] Последний вайп был: 14.02.2026

[WIPE] Следующий вайп будет: 14.03.2026

```/setwipe <dd.MM.yyyy> <dd.MM.yyyy>``` — для администраторов

- Первый аргумент: дата последнего вайпа.

- Второй аргумент: дата следующего вайпа.

- Проверяет синтаксис и формат даты.

- Сообщение о результате использует цвета из конфигурации.

Пример:

/setwipe 01.03.2026 08.03.2026

Ошибки:

- Неверный синтаксис:

[WIPE] Неверный формат даты! Используйте dd.MM.yyyy

- Неверный формат даты:

[WIPE] Неверный формат даты! Используйте dd.MM.yyyy

Разрешения

| Разрешение            | Описание            |
| --------------------- | ------------------- |
| `force.wipe.force`    | Доступ к `/wipe`    |
| `force.setwipe.force` | Доступ к `/setwipe` |

Особенности

- Безопасный Rich Text для всех сообщений.
- Кулдаун показывает реальные оставшиеся секунды.
- Все тексты и цвета настраиваются через XML.
- Даты вайпов сохраняются после перезагрузки сервера, если они настроены в конфиге.

Лицензия
- MIT License — свободное использование и модификация.
