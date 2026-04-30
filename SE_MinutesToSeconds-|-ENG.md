Converts minutes to seconds.

```pawn
native SE_MinutesToSeconds(minutes);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `minutes` | `int` | Number of minutes |

## Returns

Number of seconds.

## Output example

| Input value | Result |
|-------------|--------|
| `1` | `60` |
| `30` | `1800` |
| `60` | `3600` |

## Example

```pawn
CMD:mute(playerid, params[])
{
    // Your code
    SE_SetPlayerEvent(targetid, gPlayerMute, SE_MinutesToSeconds(30));
    SendClientMessage(targetid, -1, "You have been muted for 30 minutes");
}
```