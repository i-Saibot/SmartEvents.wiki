Converts hours to seconds.

```pawn
native SE_HoursToSeconds(hours);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `hours` | `int` | Number of hours |

## Returns

Number of seconds.

## Output example

| Input value | Result |
|-------------|--------|
| `1` | `3600` |
| `12` | `43200` |
| `24` | `86400` |

## Example

```pawn
CMD:jail(playerid, params[])
{
    // Your code
    SE_SetPlayerEvent(targetid, gJail, SE_HoursToSeconds(1));
    SendClientMessage(targetid, -1, "You have been jailed for 1 hour");
}
```