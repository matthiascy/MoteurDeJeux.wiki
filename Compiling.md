## Compiling

Qt5.10 is required to build this project. The dependent project [Assimp](https://github.com/assimp/assimp) and [Bullet3](https://github.com/bulletphysics/bullet3) have been included inside the source files (`src/Engine/Thirdparty`).

Clone the project by navigating to the path you would like the project folder to be in and run:

`git clone https://github.com/matthiascy/MoteurDeJeux`

To build EphemeralEngine, we recommend build the project outside the source tree. Create a folder inside project folder:

`mkdir your-building-directory`

Execute `cmake ..`  will start a process ending with a line saying

> -- Build files have been written to: ...

If this is not the case, read the error messages, they may give you the required information to fix. Often the cmake can't find the Qt components packages. You could fix it either by add Qt installation path to system PATH variable or specify the *CMAKE_PREFIX_PATH* to tell CMake where to search the Qt cmake files.

`cmake -DCMAKE_PREFIX_PATH=/path/to/Qt/installation ..`

After the project been compiled, you can run the *Homeland* samples under `Build/Debug/Binary/` or `Build/Release/Binary/`