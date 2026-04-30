Returns the remaining time of an active event for a player by UID in seconds.

```pawn
native SE_GetPlayerLeftTimeUID(uid, SE:eventid);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `uid` | `int` | Player's unique database ID |
| `eventid` | `SE` | Event ID obtained from `SE_AddEvent` |

## Returns

| Value | Description |
|-------|-------------|
| `>= 0` | Remaining time in seconds |
| `0` | Event is not active or invalid arguments |

## Example

```pawn
CMD:viptime(playerid, params[])
{
    // Your code to get player UID from DB if offline
    if (!SE_IsPlayerEventActiveUID(uid, gVip))
    {
        SendClientMessage(playerid, -1, "Player does not have VIP");
        return 1;
    }

    new seconds = SE_GetPlayerLeftTimeUID(uid, gVip);
    new string[64];
    SE_GetRemainingTimeString(seconds, string);
    format(string, sizeof(string), "VIP time remaining: %s", string);
    SendClientMessage(playerid, -1, string);
    return 1;
}
```