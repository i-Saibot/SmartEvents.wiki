Вызвать после того как игрок авторизовался. Привязывает `playerid` к `uid` и загружает его события из базы данных если они там есть.

```pawn
native bool:SE_OnPlayerLogin(playerid, uid);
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
| `false` | Ошибка (неверный ID игрока, ошибка БД) |

## Пример

```pawn
// Игрок авторизовался
public OnPlayerLogin(playerid)
{
    //Ваша загрузка аккаунта
    cache_get_value_name_int(0, "ID", PlayerInfo[playerid][pID]);

    SE_OnPlayerLogin(playerid, PlayerInfo[playerid][pID]);
}
```