Formats seconds into a human-readable time string.

```pawn
native SE_GetRemainingTimeString(seconds, output[], const size = sizeof(output));
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `seconds` | `int` | Time in seconds |
| `output` | `string` | Output buffer |
| `size` | `int` | Buffer size (default: `sizeof(output)`) |

## Output example

| Input value | Result |
|-------------|--------|
| `90` | `"1 minute 30 seconds"` |
| `3661` | `"1 hour 1 minute 1 second"` |
| `90061` | `"1 day 1 hour 1 minute 1 second"` |
| `2678400` | `"1 month"` |
| `31536000` | `"1 year"` |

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