```lua
while game is running
    realDeltaTime = time since last frame
    gameDeltaTime = realDeltaTime * gameTimeFactor

    update inputs

    -- update game world
    foreach updateable object in GameWorld.updateableObjects
      update object with gameDeltaTime
    end

    -- update graphics
    foreach visible object in GameWorld.visibleObjects
      draw object
    end

    update audio
end
```