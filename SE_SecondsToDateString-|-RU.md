Преобразует секунды в строку с датой истечения относительно текущего времени.

```pawn
native SE_SecondsToDateString(seconds, output[], const size = sizeof(output));
```

## Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `seconds` | `int` | Время в секундах |
| `output` | `string` | Буфер для результата |
| `size` | `int` | Размер буфера (по умолчанию: `sizeof(output)`) |

## Пример вывода

| Входное значение | Результат |
|-----------------|-----------|
| `SE_DaysToSeconds(30)` | `"15.06.2026 14:30"` |
| `SE_HoursToSeconds(2)` | `"30.04.2026 16:30"` |

## Пример

```pawn
CMD:vipinfo(playerid, params[])
{
    // Ваш код получения ID из бд игрока если он оффлайн
    if (!SE_IsPlayerEventActiveUID(uid, gVip))
    {
        SendClientMessage(playerid, -1, "У игрока нет VIP");
        return 1;
    }

    new seconds = SE_GetPlayerLeftTimeUID(uid, gVip);
    new string[64];
    SE_SecondsToDateString(seconds, string);
    format(string, sizeof(string), "VIP истекает: %s", string);
    SendClientMessage(playerid, -1, string);
    return 1;
}
```