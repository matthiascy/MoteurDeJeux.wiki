## Modules

We have organized all header files into `/Public/` folder, all source files into `/Private/` folder inside each module directory like this:

- `Engine/module_name/Public/...`

- `Engine/module_name/Private/...`

### Engine related

[Engine/GameFramework/Public/Engine.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Engine.hpp)

### GameApp

`GameApp` creates an engine instance while creation.

[Engine/GameFramework/Public/Engine.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Engine.hpp)


### Entity-Component-System

- [Engine/GameFramework/Public/ECS/GameObject.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/ECS/GameObject.hpp)

- [Engine/GameFramework/Public/ECS/Component.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/ECS/Component.hpp)

- [Engine/GameFramework/Public/ECS/System.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/ECS/System.hpp)

- [Engine/GameFramework/Public/ECS/Family.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/ECS/Family.hpp)

### Asset Management
### Graphics Related

- Offscreen Surface
[Engine/Graphics/Public/OpenGL/OglOffscreenSurface.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/OpenGL/OglOffscreenSurface.hpp)

- Render System
[Engine/Graphics/Public/RenderSystem.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/RenderSystem.hpp)

### Physics System
### Animation System
### Behavior System