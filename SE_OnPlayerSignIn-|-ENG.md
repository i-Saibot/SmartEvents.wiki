Must be called after a player registers. Links `playerid` to `uid` and creates a record for them in the database.

```pawn
native bool:SE_OnPlayerSignIn(playerid, uid);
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
// Player has registered
public OnPlayerSignIn(playerid)
{
    PlayerInfo[playerid][pID] = cache_insert_id();
    SE_OnPlayerSignIn(playerid,  PlayerInfo[playerid][pID]);
}
```