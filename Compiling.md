## Compiling

Qt5.10 is required to build this project. The dependent project [Assimp](https://github.com/assimp/assimp) and [Bullet3](https://github.com/bulletphysics/bullet3) have been included inside the source files (`src/Engine/Thirdparty`).

Clone the project by navigating to the path you would like the project folder to be in and run:

`git clone https://github.com/matthiascy/MoteurDeJeux`

To build EphemeralEngine, we recommend build the project outside the source tree. Create a folder inside project folder:

`mkdir your-building-directory`

`cmake ..`  will start a process ending with a line saying

