# TODOs
- Show fps in an ImGui popup instead of window title bar (not visible on Gnome!).
- Improve collision detection with wall/doors (both can be penetrated) => use an Octree (brute force is too slow)
- ~Fix bug: camera ray intersects target even if camera is looking in the opposite direction~
- Bug: Ray-target intersection operates in sequential order not from fg to bg.
- Skeletal animation with Assimp for targets
- Joystick support in glfw.
- ~~Don't render objects outside frustum (i.e. frustum culling)~~
- ~~Instanced geometry (for enemies, trees, & props in general)~~
- ~~Transparent windows/doors from the inside or the outside (disable face culling).~~