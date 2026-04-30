Converts days to seconds.

```pawn
native SE_DaysToSeconds(days);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `days` | `int` | Number of days |

## Returns

Number of seconds.

## Output example

| Input value | Result |
|-------------|--------|
| `1` | `86400` |
| `7` | `604800` |
| `30` | `2592000` |

## Example

```pawn
CMD:givevip(playerid, params[])
{
    // Your code to get player UID from DB if offline
    SE_SetPlayerEventUID(uid, gVip, SE_DaysToSeconds(30));
    SendClientMessage(playerid, -1, "You gave VIP for 30 days to an offline player");
}
```