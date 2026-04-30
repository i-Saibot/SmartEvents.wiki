Возвращает остаток времени активного события у подключённого игрока в секундах.

```pawn
native SE_GetPlayerLeftTime(playerid, SE:eventid);
```

## Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `playerid` | `int` | Внутриигровой ID игрока |
| `eventid` | `SE` | ID события, полученный из `SE_AddEvent` |

## Возвращает

| Значение | Описание |
|----------|----------|
| `>= 0` | Остаток времени в секундах |
| `0` | Событие не активно или неверные аргументы |

## Пример

```pawn
CMD:mutetime(playerid, params[])
{
    if (!SE_IsPlayerEventActive(targetid, gPlayerMute))
    {
        SendClientMessage(playerid, -1, "У игрока нет мута");
        return 1;
    }
    new seconds = SE_GetPlayerLeftTime(targetid, gPlayerMute);
    new string[64];

    SE_GetRemainingTimeString(seconds, string);
    format(string, sizeof(string), "Осталось времени мута: %s", string); //(30 минут)
    SendClientMessage(playerid, -1, string);
    return 1;
}
```