Converts seconds into an expiration date string relative to the current time.

```pawn
native SE_SecondsToDateString(seconds, output[], const size = sizeof(output));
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
| `SE_DaysToSeconds(30)` | `"15.06.2026 14:30"` |
| `SE_HoursToSeconds(2)` | `"30.04.2026 16:30"` |

## Example

```pawn
CMD:vipinfo(playerid, params[])
{
    // Your code to get player UID from DB if offline
    if (!SE_IsPlayerEventActiveUID(uid, gVip))
    {
        SendClientMessage(playerid, -1, "Player does not have VIP");
        return 1;
    }

    new seconds = SE_GetPlayerLeftTimeUID(uid, gVip);
    new string[64];
    SE_SecondsToDateString(seconds, string);
    format(string, sizeof(string), "VIP expires: %s", string);
    SendClientMessage(playerid, -1, string);
    return 1;
}
```