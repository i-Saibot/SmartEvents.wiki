Registers a new event type in the plugin. Returns an event ID used in all other functions.

```pawn
native SE:SE_AddEvent(const name[], const callback[], bool:online);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | Unique event name |
| `callback` | `string` | Name of the callback that is called when the event expires |
| `online` | `bool` | `true` — counts only time in game; `false` — counts real time |

## Returns

| Value | Description |
|-------|-------------|
| `SE:id` | Event ID |
| `INVALID_SMART_EVENT` | Registration failed (duplicate name, etc.) |

## Note

To declare a callback, use the SE_Event macro:
```pawn
SE_Event:OnMuteExpired(playerid)
```

## Example

```pawn
new SE:gVip;
new SE:gMute;
new SE:gJail;

public OnGameModeInit()
{
    SE_SetLanguage("en"); // Declare only once in the gamemode
    gVip  = SE_AddEvent("vip",  "OnVipExpired",  false); // offline — real time
    gMute = SE_AddEvent("mute", "OnMuteExpired", true);  // online — time in game only
    gJail = SE_AddEvent("jail", "OnJailExpired", true);  // online — time in game only

    if (gVip == INVALID_SMART_EVENT || gMute == INVALID_SMART_EVENT || gJail == INVALID_SMART_EVENT)
    {
        print("[SmartEvents] Failed to register events!");
    }
}

SE_Event:OnVipExpired(playerid)
{
    // playerid of the player whose VIP expired
}

SE_Event:OnMuteExpired(playerid)
{
    // playerid of the player whose mute expired
}

SE_Event:OnJailExpired(playerid)
{
    // playerid of the player whose jail expired
}
```