# Настройка

[[/images/ru/Horns/MSAPI.jpg]]

<details>
  <summary>mods/configs/PYmods/Horns/Horns.json</summary><p>

```javascript
{
//  Кнопка гудка
    "hotKey": ["KEY_G"],
//  Номер гудка
    "event": 4,
//  Включить модуль чата
    "chatEnable": true,
//  Время цикла воспроизведения звука (в секундах)
    "playTime": 2.6
}
```
</p></details>

А фразы, отправляемые в чат, лежат в `mods/configs/PYmods/Horns/i18n/ru.json`.  
Хочу заметить, что {name} возвращает ник цели только при её наличии, иначе подставляется Ваш ник!
