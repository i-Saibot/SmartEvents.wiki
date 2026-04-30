Checks whether an event is active for a player by UID.

```pawn
native bool:SE_IsPlayerEventActiveUID(uid, SE:eventid);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `uid` | `int` | Player's unique database ID |
| `eventid` | `SE` | Event ID obtained from `SE_AddEvent` |

## Returns

| Value | Description |
|-------|-------------|
| `true` | Event is active |
| `false` | Event is not active or invalid arguments |

## Example

```pawn
CMD:vipcheck(playerid, params[])
{
    // Your code to get player UID from DB if offline
    if (SE_IsPlayerEventActiveUID(uid, gVip))
    {
        SendClientMessage(playerid, -1, "Player has VIP");
    }
    else
    {
        SendClientMessage(playerid, -1, "Player does not have VIP");
    }
    return 1;
}
```