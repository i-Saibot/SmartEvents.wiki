Запускает событие для игрока по UID. По истечении времени вызывает коллбек, указанный при регистрации события в `SE_AddEvent`. Способ подсчёта времени зависит от параметра `online` указанного в `SE_AddEvent` — `true` считает только время в сети, `false` считает реальное время.

```pawn
native bool:SE_SetPlayerEventUID(uid, SE:eventid, seconds);
```

## Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `uid` | `int` | Уникальный ID игрока в базе данных |
| `eventid` | `SE` | ID события, полученный из `SE_AddEvent` |
| `seconds` | `int` | Длительность в секундах |

## Возвращает

| Значение | Описание |
|----------|----------|
| `true` | Событие успешно запущено |
| `false` | Ошибка (неверный UID, неверный ID события) |

## Пример

```pawn
new SE:gVip;

public OnGameModeInit()
{
    SE_SetLanguage("ru"); // Объявляем только один раз в моде
    gVip = SE_AddEvent("vip", "OnVipExpired", false);
}

CMD:givevip(playerid, params[])
{
    // Ваш код получения ID из бд игрока если он оффлайн

    new seconds = SE_DaysToSeconds(30); // 30 дней
    SE_SetPlayerEventUID(uid, gVip, seconds);
    SendClientMessage(playerid, -1, "Вы выдали VIP на 30 дней игроку оффлайн");
}

SE_Event:OnVipExpired(playerid)
{
    // playerid игрока у которого истёк VIP
    printf("[SmartEvents] VIP истёк у игрока с playerid %d", playerid);
}
```