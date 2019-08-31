## Настройка

Для работы ремапнутых через `audio_mods.xml` событий переименуйте Ваш `audio_mods.xml` в имя, совпадающее с именем Вашего звукового банка (например, если банк имеет имя `voiceover.bnk` - новым именем будет `voiceover.xml`). Все блоки из таких файлов, кроме `<loadBanks>`, будут скопированы в общий `audio_mods.xml` автоматически.
Если вы хотите, чтобы Ваш банк находился в секции `engine_config.xml`, отличной от `SFX_soundbanks_loadonce`, например - в `voice_soundbanks` - милости просим. Просто перенесите его туда вручную, никакого редактирования JSON не требуется. Но в этом случае приложите свой `engine_config.xml` к моду, чтобы BanksLoader знал, что банк должен находиться в этой секции, а не в стандартной.


<details>
  <summary>mods/configs/PYmods/BanksLoader/BanksLoader.json</summary><p>

```javascript
{
//  соответствующие поля в engine_config.xml
    "defaultPool": 36,
    "lowEnginePool": 10,
    "memoryLimit": 300,
    "streamingPool": 8,
    "IOPoolSize": 8,
    "max_voices": 110,
//  подробное сообщение при запросе перезагрузки
    "debug": false
}
```
</p></details>
