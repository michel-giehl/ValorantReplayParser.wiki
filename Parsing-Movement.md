# Player Movement behaviour
Valorant doesn't rely on UE default ReplicatedMovement behaviour for player movement. Instead the replay emits a `ReplaysClientReceiveRemoteCharacterUpdatesSingleArrayNoAutonomous(TArray<RemoteCharacterUpdate>)` RPC every tick. The `RemoteCharacterUpdate` is a struct that contains movements for one player. Each `RemoteCharacterUpdate` contains a buffer of up to 16 moves in the past, the replay parser only emits the latest move and throws the other moves in the buffer away. `RemoteCharacterUpdate` is present even if the player is not moving or dead.

## Receiving player movement

```cs
class MovementReceiver : IReplayEventSink
{
    public void Emit(ReplayEvent replayEvent)
    {
        switch (replayEvent)
        {
            case RemoteCharacterMovementReceived movement:
                var playerId = movement.ShooterCharacterNetGuidValue;
                var move = movement.Move;
                var position = move.Position;
                var velocity = move.Velocity;
                var viewAngleHorizontal = move.Yaw;
                var viewAngleVertical = move.Pitch;
                break;
        }
    }
}
```


## Ability movement
Abilities rely on the standard UE `FRepMovement` for movement replication. Updates arrive as standard export group properties

```cs
class AbilityMovementReceiver : IReplayEventSink
{
    public void Emit(ReplayEvent replayEvent)
    {
        switch (replayEvent)
        {
            case ExportGroupReceived exportGroup:
                if (exportGroup.Payload is FlameWallDescriptor phoenixWallProjectile)
                {
                    var movement = phoenixWallProjectile.ReplicatedMovement;
                    var location = movement.Location;
                    var rotation = movement.Rotation;
                    var velocity = movement.LinearVelocity;
                }
                break;
        }
    }
}
```
