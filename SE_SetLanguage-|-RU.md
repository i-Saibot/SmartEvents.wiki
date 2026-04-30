---
#### Language: [English](SE_AddEvent-%7C-ENG) | **Русский**
---

Регистрирует новый тип события в плагине. Возвращает ID события, который используется во всех остальных функциях.

```pawn
native SE:SE_AddEvent(const name[], const callback[], bool:online);
```

## Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `name` | `string` | Уникальное имя события |
| `callback` | `string` | Имя коллбека, который вызывается по истечении события |
| `online` | `bool` | `true` — считает только время в игре; `false` — считает реальное время |

## Возвращает

| Значение | Описание |
|----------|----------|
| `SE:id` | ID события |
| `INVALID_SMART_EVENT` | Ошибка регистрации (дубликат имени и т.п.) |

## Примечание

Для объявления коллбека используйте макрос `SE_Event:`:
```pawn
SE_Event:OnVipExpired(uid) { }     // offline — принимает uid
SE_Event:OnMuteExpired(playerid) { } // online — принимает playerid
```

## Пример

```pawn
new SE:gVip;
new SE:gMute;
new SE:gJail;

public OnGameModeInit()
{
    SE_SetLanguage("ru");

    gVip  = SE_AddEvent("vip",  "OnVipExpired",  false); // оффлайн — реальное время
    gMute = SE_AddEvent("mute", "OnMuteExpired", true);  // онлайн — только время в игре
    gJail = SE_AddEvent("jail", "OnJailExpired", true);  // онлайн — только время в игре

    if(gVip == INVALID_SMART_EVENT || gMute == INVALID_SMART_EVENT || gJail == INVALID_SMART_EVENT)
    {
        print("[SmartEvents] Ошибка регистрации событий!");
    }
}

SE_Event:OnVipExpired(uid)
{
    // uid игрока у которого истёк VIP
}

SE_Event:OnMuteExpired(playerid)
{
    // playerid игрока у которого истёк мут
}

SE_Event:OnJailExpired(playerid)
{
    // playerid игрока у которого истёк jail
}
```