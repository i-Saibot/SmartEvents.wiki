Переводит минуты в секунды.

```pawn
native SE_MinutesToSeconds(minutes);
```

## Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `minutes` | `int` | Количество минут |

## Возвращает

Количество секунд.

## Пример вывода

| Входное значение | Результат |
|-----------------|-----------|
| `1` | `60` |
| `30` | `1800` |
| `60` | `3600` |

## Пример

```pawn
CMD:mute(playerid, params[])
{
    // Ваш код
    SE_SetPlayerEvent(targetid, gPlayerMute, SE_MinutesToSeconds(30));
    SendClientMessage(targetid, -1, "Вам выдан мут на 30 минут");
}
```