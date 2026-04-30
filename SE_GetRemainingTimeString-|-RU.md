Форматирует секунды в читаемую строку времени.

```pawn
native SE_GetRemainingTimeString(seconds, output[], const size = sizeof(output));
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
| `90` | `"1 минута 30 секунд"` |
| `3661` | `"1 час 1 минута 1 секунда"` |
| `90061` | `"1 день 1 час 1 минута 1 секунда"` |
| `2678400` | `"1 месяц 0 дней"` |
| `31536000` | `"1 год"` |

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
    format(string, sizeof(string), "Осталось времени мута: %s", string);
    SendClientMessage(playerid, -1, string);
    return 1;
}
```