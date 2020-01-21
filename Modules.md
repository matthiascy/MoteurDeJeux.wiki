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

- Systems
  - Render System: [Engine/Graphics/Public/RenderSystem.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/RenderSystem.hpp)
  - Animation System: [Engine/Graphics/Public/AnimationSystem.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/AnimationSystem.hpp)

- Components
  - Renderers
    - Renderer: [Engine/Graphics/Public/Renderer.hpp (base class)](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/Renderer.hpp)
    - Mesh Renderer: [Engine/Graphics/Public/MeshRenderer.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/MeshRenderer.hpp)
    - Animated Mesh Renderer: [Engine/Graphics/Public/AnimatedMeshRenderer.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/AnimatedMeshRenderer.hpp)
    - Animator: [Engine/Graphics/Public/Animator.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/Animator.hpp)
  - Lights:
    - [Engine/Graphics/Public/Light.hpp (base class)](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/Light.hpp)
    - [Engine/Graphics/Public/DirectionalLight.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/DirectionalLight.hpp)
    - [Engine/Graphics/Public/SpotLight.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/SpotLight.hpp)
    - [Engine/Graphics/Public/PointLight.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/PointLight.hpp)

### Physics Related

- Systems
  - [Engine/GameFramework/Public/Systems/PhysicsSystem.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Systems/PhysicsSystem.hpp)

### Behavior System