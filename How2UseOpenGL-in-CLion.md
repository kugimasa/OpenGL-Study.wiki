# Step1
Open CLion and create **C++ Executable** project

From [File/New Project] ➡️  [C++ Executable]

For CLion Help [here](https://pleiades.io/help/clion/installation-guide.html)

---
Or **clone** a remote repository and open it from CLion.
 
# Step2

Edit the CMakeList.txt

```
find_package(GLUT)
find_package(OpenGL)
add_executable([binary-name] [file-name])
target_link_libraries([binary-name] ${GLUT_LIBRARY})
target_link_libraries([binary-name] ${OPENGL_LIBRARY})
```
or 

```
add_executable([binary-name] [file-name])
target_link_libraries([binary-name] -lOpenGL32 -lfreeGLUT)
```

---
If you've started with a cloned repository, first set up **CMake**.

# Step3

Edit code

Import GL/glut.h

`#include<GL/glut.h> `

If you get
`GL/glut.h file not found`,
there might be something wrong with the `CMakeList.txt`