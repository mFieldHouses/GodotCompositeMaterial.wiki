There a few things to keep in mind when making a 3D model if you're intending on using CompositeMaterial.

## 1. Add a small margin to your UV islands.

Doing this will prevent certain islands from overriding other islands (mainly happens with very thin islands), and creating texture bleeding.
You can add such a margin in Blender in the menu that pops up when you select Smart UV Project. A standard margin I used while testing was 0.005 - 0.002.