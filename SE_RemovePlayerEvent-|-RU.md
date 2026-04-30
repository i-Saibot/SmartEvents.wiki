Отменяет активное событие для подключённого игрока.

```pawn
native bool:SE_RemovePlayerEvent(playerid, SE:eventid);
```

## Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `playerid` | `int` | Внутриигровой ID игрока |
| `eventid` | `SE` | ID события, полученный из `SE_AddEvent` |

## Возвращает

| Значение | Описание |
|----------|----------|
| `true` | Событие успешно отменено |
| `false` | Ошибка (неверный игрок, событие не активно) |

## Пример

```pawn
CMD:unmute(playerid, params[])
{
    // Ваш код
    SE_RemovePlayerEvent(targetid, gPlayerMute);
    SendClientMessage(targetid, -1, "Ваш мут был снят");
}
```