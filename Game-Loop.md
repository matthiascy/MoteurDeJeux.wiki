```lua
while game is running
    current_time = currentTime
    delta_time = current_time - last_time

    update inputs
    update game world with delta_time
      update game object controlled by player
      update physics
    update graphics
    update audio

    last_time = current_time
end
```