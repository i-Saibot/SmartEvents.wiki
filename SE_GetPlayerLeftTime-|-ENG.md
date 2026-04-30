Returns the remaining time of an active event for a connected player in seconds.

```pawn
native SE_GetPlayerLeftTime(playerid, SE:eventid);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `playerid` | `int` | In-game player ID |
| `eventid` | `SE` | Event ID obtained from `SE_AddEvent` |

## Returns

| Value | Description |
|-------|-------------|
| `>= 0` | Remaining time in seconds |
| `0` | Event is not active or invalid arguments |

## Example

```pawn
CMD:mutetime(playerid, params[])
{
    if (!SE_IsPlayerEventActive(targetid, gPlayerMute))
    {
        SendClientMessage(playerid, -1, "Player is not muted");
        return 1;
    }

    new seconds = SE_GetPlayerLeftTime(targetid, gPlayerMute);
    new string[64];
    SE_GetRemainingTimeString(seconds, string);
    format(string, sizeof(string), "Mute time remaining: %s", string);
    SendClientMessage(playerid, -1, string);
    return 1;
}
```