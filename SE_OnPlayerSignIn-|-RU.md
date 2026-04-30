Вызвать после того как игрок зарегистрировался. Привязывает `playerid` к `uid` и создаёт для него запись в базе данных.

```pawn
native bool:SE_OnPlayerSignIn(playerid, uid);
```

## Параметры

| Параметр | Тип | Описание |
|----------|-----|----------|
| `playerid` | `int` | Внутриигровой ID игрока |
| `uid` | `int` | Уникальный ID игрока в базе данных |

## Возвращает

| Значение | Описание |
|----------|----------|
| `true` | Успех |
| `false` | Ошибка (неверный игрок, ошибка БД) |

## Пример

```pawn
// Игрок зарегистрировался
public OnPlayerSignIn(playerid)
{
    PlayerInfo[playerid][pID] = cache_insert_id();
    SE_OnPlayerSignIn(playerid,  PlayerInfo[playerid][pID]);
}
```