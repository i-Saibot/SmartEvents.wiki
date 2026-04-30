Проверяет, активно ли событие у игрока по UID.

```pawn
native bool:SE_IsPlayerEventActiveUID(uid, SE:eventid);
```

## Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `uid` | `int` | Уникальный ID игрока в базе данных |
| `eventid` | `SE` | ID события, полученный из `SE_AddEvent` |

## Возвращает

| Значение | Описание |
|----------|----------|
| `true` | Событие активно |
| `false` | Событие не активно или неверные аргументы |

## Пример

```pawn
CMD:vipcheck(playerid, params[])
{
    // Ваш код получения ID из бд игрока если он оффлайн
    if (SE_IsPlayerEventActiveUID(uid, gVip))
    {
        SendClientMessage(playerid, -1, "У игрока есть VIP");
    }
    else
    {
        SendClientMessage(playerid, -1, "У игрока нет VIP");
    }
    return 1;
}
```