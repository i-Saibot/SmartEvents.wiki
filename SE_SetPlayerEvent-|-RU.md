Запускает событие для подключённого игрока. По истечении времени вызывает коллбек, указанный при регистрации события в `SE_AddEvent`.

```pawn
native bool:SE_SetPlayerEvent(playerid, SE:eventid, seconds);
```

## Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `playerid` | `int` | Внутриигровой ID игрока |
| `eventid` | `SE` | ID события, полученный из `SE_AddEvent` |
| `seconds` | `int` | Длительность в секундах |

## Возвращает

| Значение | Описание |
|----------|----------|
| `true` | Событие успешно запущено |
| `false` | Ошибка (неверный игрок, неверный ID события) |

## Пример

```pawn
new SE:gPlayerMute;

public OnGameModeInit()
{
    SE_SetLanguage("ru"); // Объявляем только один раз в моде
    gPlayerMute = SE_AddEvent("mute", "OnMuteExpired", true);
}

CMD:mute(playerid, params[])
{
    // Ваш код
    new seconds = SE_MinutesToSeconds(30); // 30 минут
    SE_SetPlayerEvent(targetid, gPlayerMute, seconds);
}

public OnPlayerText(playerid, text[])
{
    if (SE_IsPlayerEventActive(playerid, gPlayerMute))
    {
        SendClientMessage(playerid, -1, "У вас мут");
        return 0;
    }
}

SE_Event:OnMuteExpired(playerid)
{
    SendClientMessage(playerid, -1, "Время мута истекло");
}
```