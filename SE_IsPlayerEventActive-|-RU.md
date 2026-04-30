Проверяет, активно ли событие у подключённого игрока.

```pawn
native bool:SE_IsPlayerEventActive(playerid, SE:eventid);
```

## Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `playerid` | `int` | Внутриигровой ID игрока |
| `eventid` | `SE` | ID события, полученный из `SE_AddEvent` |

## Возвращает

| Значение | Описание |
|----------|----------|
| `true` | Событие активно |
| `false` | Событие не активно или неверные аргументы |

## Пример

```pawn
public OnPlayerText(playerid, text[])
{
    if (SE_IsPlayerEventActive(playerid, gPlayerMute))
    {
        SendClientMessage(playerid, -1, "У вас мут");
        return 0;
    }
    return 1;
}

CMD:jailcheck(playerid, params[])
{
    if (SE_IsPlayerEventActive(targetid, gJail))
    {
        SendClientMessage(playerid, -1, "Игрок находится в jail");
    }
    else
    {
        SendClientMessage(playerid, -1, "Игрок не в jail");
    }
}
```