## Modules

We have organized all header files into `/Public/` folder, all source files into `/Private/` folder inside each module directory like this:

- `Engine/module_name/Public/...`

- `Engine/module_name/Private/...`

### Game Framework

#### Engine

- Engine: [Engine/GameFramework/Public/Engine.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Engine.hpp)
- EngineWindow: [Engine/GameFramework/Public/EngineWindow.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/EngineWindow.hpp)
- Managers
  - AssetManager: [Engine/GameFramework/Public/Managers/AssetManager.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Managers/AssetManager.hpp)
  - ComponentManager: [Engine/GameFramework/Public/Managers/ComponentManager.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Managers/ComponentManager.hpp)
  - SceneManager: [Engine/GameFramework/Public/Managers/SceneManager.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Managers/SceneManager.hpp)
- Scene: [Engine/GameFramework/Public/Managers/AssetManager.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Scene.hpp)

##### Entity-Component-System

- [Engine/GameFramework/Public/ECS/GameObject.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/ECS/GameObject.hpp)

- [Engine/GameFramework/Public/ECS/Component.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/ECS/Component.hpp)

- [Engine/GameFramework/Public/ECS/System.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/ECS/System.hpp)

- [Engine/GameFramework/Public/ECS/Family.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/ECS/Family.hpp)

- Systems
  - Audio System: [Engine/GameFramework/Public/Systems/AudioSystem.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Systems/AudioSystem.hpp)
  - Behavior System: [Engine/GameFramework/Public/Systems/BehaviorSystem.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Systems/BhaviorSystem.hpp)
  - Input System: [Engine/GameFramework/Public/Systems/InputSystem.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Systems/InputSystem.hpp)
  - Physics System: [Engine/GameFramework/Public/Systems/PhysicsSystem.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Systems/PhysicsSystem.hpp)
  - Animation System: [Engine/Graphics/Public/AnimationSystem.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/AnimationSystem.hpp)
  - Render System: [Engine/Graphics/Public/RenderSystem.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/RenderSystem.hpp)

- Components
  - Cameras
    - Camera: [Engine/GameFramework/Public/Components/Camera.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Components/Camera.hpp)
    - Orthogonal Camera: [Engine/GameFramework/Public/Components/OrthogonalCamera.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Components/OrthogonalCamera.hpp)
    - Perspective Camera: [Engine/GameFramework/Public/Components/PerspectiveCamera.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Components/PerspectiveCamera.hpp)
    - Transform: [Engine/GameFramework/Public/Components/Transform.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Components/Transform.hpp)
    - Behavior: [Engine/GameFramework/Public/Components/Behavior.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Components/Behavior.hpp)

#### GameApp

`GameApp` creates an engine instance while creation.

[Engine/GameFramework/Public/Engine.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Engine.hpp)


### Graphics Related

- Mesh: [Engine/Graphics/Public/Mesh.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/Mesh.hpp)

- Model: [Engine/Graphics/Public/Model.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/Model.hpp)

- Texture: [Engine/Graphics/Public/Texture.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/Texture.hpp)

- Material: [Engine/Graphics/Public/Material.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/Material.hpp)

- Animated Model: [Engine/Graphics/Public/AnimatedModel.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/AnimatedModel.hpp)

- Offscreen Surface: [Engine/Graphics/Public/OpenGL/OglOffscreenSurface.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/OpenGL/OglOffscreenSurface.hpp)

- Systems
  - Render System: [Engine/Graphics/Public/RenderSystem.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/RenderSystem.hpp)
  - Animation System: [Engine/Graphics/Public/AnimationSystem.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/AnimationSystem.hpp)

- Components
  - Renderers
    - Renderer: [Engine/Graphics/Public/Renderer.hpp (base class)](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/Renderer.hpp)
    - Mesh Renderer: [Engine/Graphics/Public/MeshRenderer.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/MeshRenderer.hpp)
    - Animated Mesh Renderer: [Engine/Graphics/Public/AnimatedMeshRenderer.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/AnimatedMeshRenderer.hpp)
    - Animator: [Engine/Graphics/Public/Animator.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/Animator.hpp)
  - Lights
    - [Engine/Graphics/Public/Light.hpp (base class)](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/Light.hpp)
    - [Engine/Graphics/Public/DirectionalLight.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/DirectionalLight.hpp)
    - [Engine/Graphics/Public/SpotLight.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/SpotLight.hpp)
    - [Engine/Graphics/Public/PointLight.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Graphics/Public/PointLight.hpp)

### Physics Related

- PhysicsWorld: [Engine/Physics/Public/PhysicsWorld.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Physics/Public/PhysicsWorld.hpp)

- PhysicsDebugDraw: [Engine/Physics/Public/PhysicsDebugDraw.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Physics/Public/PhysicsDebugDraw.hpp)

- CollisionShape: [Engine/Physics/Public/CollisionShape.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Physics/Public/CollisionShape.hpp)

- Constraint: [Engine/Physics/Public/Constraint.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Physics/Public/Constraint.hpp)

- Systems
  - [Engine/GameFramework/Public/Systems/PhysicsSystem.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/GameFramework/Public/Systems/PhysicsSystem.hpp)

- Components
    - RigidBody: [Engine/Physics/Public/RigidBody.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Physics/Public/RigidBody.hpp)
    - Colliders
      - Collider: [Engine/Physics/Public/Collider.hpp (base collider class)](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Physics/Public/Collider.hpp)
      - BoxCollider: [Engine/Physics/Public/Colliders/BoxCollider.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Physics/Public/Colliders/BoxCollider.hpp)
      - CapsuleCollider: [Engine/Physics/Public/Colliders/CapsuleCollider.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Physics/Public/Colliders/CapsuleCollider.hpp)
      - ConeCollider: [Engine/Physics/Public/Colliders/ConeCollider.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Physics/Public/Colliders/ConeCollider.hpp)
      - CylinderCollider: [Engine/Physics/Public/Colliders/CylinderCollider.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Physics/Public/Colliders/CylinderCollider.hpp)
      - SphereCollider: [Engine/Physics/Public/Colliders/SphereCollider.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Physics/Public/Colliders/SphereCollider.hpp)
      - StaticMeshCollider: [Engine/Physics/Public/Colliders/StaticMeshCollider.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Physics/Public/Colliders/StaticMeshCollider.hpp)
      - StaticPlaneCollider: [Engine/Physics/Public/Colliders/StaticPlaneCollider.hpp](https://github.com/matthiascy/MoteurDeJeux/blob/master/src/Engine/Physics/Public/Colliders/StaticPlaneCollider.hpp)