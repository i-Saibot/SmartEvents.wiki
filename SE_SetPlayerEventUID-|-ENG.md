Starts an event for a player by UID. When the time expires, calls the callback specified in `SE_AddEvent`. The way time is counted depends on the `online` parameter specified in `SE_AddEvent` — `true` counts only time in game, `false` counts real time.

```pawn
native bool:SE_SetPlayerEventUID(uid, SE:eventid, seconds);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `uid` | `int` | Player's unique database ID |
| `eventid` | `SE` | Event ID obtained from `SE_AddEvent` |
| `seconds` | `int` | Duration in seconds |

## Returns

| Value | Description |
|-------|-------------|
| `true` | Event started successfully |
| `false` | Failure (invalid UID, invalid event ID) |

## Example

```pawn
new SE:gVip;

public OnGameModeInit()
{
    SE_SetLanguage("en"); // Declare only once in the gamemode
    gVip = SE_AddEvent("vip", "OnVipExpired", false);
}

CMD:givevip(playerid, params[])
{
    // Your code to get player UID from DB if offline
    new seconds = SE_DaysToSeconds(30); // 30 days
    SE_SetPlayerEventUID(uid, gVip, seconds);
    SendClientMessage(playerid, -1, "You gave VIP for 30 days to an offline player");
}

SE_Event:OnVipExpired(playerid)
{
    printf("[SmartEvents] VIP expired for player with playerid %d", playerid);
}
```