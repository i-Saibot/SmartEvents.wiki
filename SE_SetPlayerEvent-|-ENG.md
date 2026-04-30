Starts an event for a connected player. When the time expires, calls the callback specified in `SE_AddEvent`.

```pawn
native bool:SE_SetPlayerEvent(playerid, SE:eventid, seconds);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `playerid` | `int` | In-game player ID |
| `eventid` | `SE` | Event ID obtained from `SE_AddEvent` |
| `seconds` | `int` | Duration in seconds |

## Returns

| Value | Description |
|-------|-------------|
| `true` | Event started successfully |
| `false` | Failure (invalid player, invalid event ID) |

## Example

```pawn
new SE:gPlayerMute;

public OnGameModeInit()
{
    SE_SetLanguage("en"); // Declare only once in the gamemode
    gPlayerMute = SE_AddEvent("mute", "OnMuteExpired", true);
}

CMD:mute(playerid, params[])
{
    // Your code
    new seconds = SE_MinutesToSeconds(30); // 30 minutes
    SE_SetPlayerEvent(targetid, gPlayerMute, seconds);
}

public OnPlayerText(playerid, text[])
{
    if (SE_IsPlayerEventActive(playerid, gPlayerMute))
    {
        SendClientMessage(playerid, -1, "You are muted");
        return 0;
    }
    return 1;
}

SE_Event:OnMuteExpired(playerid)
{
    SendClientMessage(playerid, -1, "Your mute has expired");
}
```