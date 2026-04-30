Must be called after a player logs in. Links `playerid` to `uid` and loads their events from the database.

```pawn
native bool:SE_OnPlayerLogin(playerid, uid);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `playerid` | `int` | In-game player ID |
| `uid` | `int` | Player's unique database ID |

## Returns

| Value | Description |
|-------|-------------|
| `true` | Success |
| `false` | Failure (invalid player, DB error) |

## Example

```pawn
public OnPlayerLogin(playerid)
{
    //Your account loading
    cache_get_value_name_int(0, "ID", PlayerInfo[playerid][pID]);

    SE_OnPlayerLogin(playerid, PlayerInfo[playerid][pID]);
}
```