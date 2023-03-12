# TODOs
- ~~Instanced geometry (for enemies, trees, & props in general)~~
- Show fps in an ImGui popup instead of window title bar (not visible on Gnome!).
- Don't render (i.e. cull) objects outside frustum (brute-force or with an Octree).
- Improve collision detection with wall (upper parts of wall can be penetrated) => use an Octree
- Mouse picking using raycasting (current one is buggy: camera ray intersects target even if camera is looking in the opposite direction)
- Skeletal animation with Assimp for targets
- Transparent windows/doors from the inside or the outside (disable face culling or use cubes?).
- Smarter collision detection between camera & walls/doors (we shouldn't go through walls!).
- Joystick support in glfw.