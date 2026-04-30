Отменяет активное событие для игрока по UID.

```pawn
native bool:SE_RemovePlayerEventUID(uid, SE:eventid);
```

## Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `uid` | `int` | Уникальный ID игрока в базе данных |
| `eventid` | `SE` | ID события, полученный из `SE_AddEvent` |

## Возвращает

| Значение | Описание |
|----------|----------|
| `true` | Событие успешно отменено |
| `false` | Ошибка (неверный UID, событие не активно) |

## Пример

```pawn
CMD:takevip(playerid, params[])
{
    // Ваш код получения ID из бд игрока если он оффлайн
    SE_RemovePlayerEventUID(uid, gVip);
    SendClientMessage(playerid, -1, "Вы сняли VIP у игрока");
}
```