Cancels an active event for a player by UID.

```pawn
native bool:SE_RemovePlayerEventUID(uid, SE:eventid);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `uid` | `int` | Player's unique database ID |
| `eventid` | `SE` | Event ID obtained from `SE_AddEvent` |

## Returns

| Value | Description |
|-------|-------------|
| `true` | Event cancelled successfully |
| `false` | Failure (invalid UID, event not active) |

## Example

```pawn
CMD:takevip(playerid, params[])
{
    // Your code to get player UID from DB if offline
    SE_RemovePlayerEventUID(uid, gVip);
    SendClientMessage(playerid, -1, "You removed VIP from the player");
}
```