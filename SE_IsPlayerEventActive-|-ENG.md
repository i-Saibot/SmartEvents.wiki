Checks whether an event is active for a connected player.

```pawn
native bool:SE_IsPlayerEventActive(playerid, SE:eventid);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `playerid` | `int` | In-game player ID |
| `eventid` | `SE` | Event ID obtained from `SE_AddEvent` |

## Returns

| Value | Description |
|-------|-------------|
| `true` | Event is active |
| `false` | Event is not active or invalid arguments |

## Example

```pawn
public OnPlayerText(playerid, text[])
{
    if (SE_IsPlayerEventActive(playerid, gPlayerMute))
    {
        SendClientMessage(playerid, -1, "You are muted");
        return 0;
    }
    return 1;
}

CMD:jailcheck(playerid, params[])
{
    if (SE_IsPlayerEventActive(targetid, gJail))
    {
        SendClientMessage(playerid, -1, "Player is in jail");
    }
    else
    {
        SendClientMessage(playerid, -1, "Player is not in jail");
    }
}
```