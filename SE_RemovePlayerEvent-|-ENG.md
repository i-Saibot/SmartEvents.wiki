Cancels an active event for a connected player.

```pawn
native bool:SE_RemovePlayerEvent(playerid, SE:eventid);
```

## Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `playerid` | `int` | In-game player ID |
| `eventid` | `SE` | Event ID obtained from `SE_AddEvent` |

## Returns

| Value | Description |
|-------|-------------|
| `true` | Event cancelled successfully |
| `false` | Failure (invalid player, event not active) |

## Example

```pawn
CMD:unmute(playerid, params[])
{
    // Your code
    SE_RemovePlayerEvent(targetid, gPlayerMute);
    SendClientMessage(targetid, -1, "Your mute has been removed");
}
```