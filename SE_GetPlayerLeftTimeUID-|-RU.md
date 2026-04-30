Возвращает остаток времени активного события у игрока по UID в секундах.

```pawn
native SE_GetPlayerLeftTimeUID(uid, SE:eventid);
```

## Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `uid` | `int` | Уникальный ID игрока в базе данных |
| `eventid` | `SE` | ID события, полученный из `SE_AddEvent` |

## Возвращает

| Значение | Описание |
|----------|----------|
| `>= 0` | Остаток времени в секундах |
| `-1` | Событие не активно или неверные аргументы |

## Пример

```pawn
CMD:viptime(playerid, params[])
{
    // Ваш код получения ID из бд игрока если он оффлайн
    if (!SE_IsPlayerEventActiveUID(uid, gVip))
    {
        SendClientMessage(playerid, -1, "У игрока нет VIP");
        return 1;
    }

    new seconds = SE_GetPlayerLeftTimeUID(uid, gVip);
    new string[64];
    SE_GetRemainingTimeString(seconds, string);
    format(string, sizeof(string), "Осталось времени VIP: %s", string);
    SendClientMessage(playerid, -1, string);
    return 1;
}
```