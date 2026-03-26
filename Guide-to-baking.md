
!! The baker is currently out of order.

CompositeMaterial comes with its own baking tool. Here's a guide and some tips on how to use it.

# Points that require attention

## 1. Meshes may only have 1 CompositeMaterial on them.

The baking tool only accounts for a single surface with CompositeMaterial per mesh. If you have more than that on a single mesh, every other CompositeMaterial other than the first one on the mesh will just be kept as-is. Visually, it looks as if nothing wrong on your baked model, because the CompositeMaterials that haven't been baked stay, but the texture will miss (large) portions where you'd expect something to appear.

## 2. CompositeMaterials always should be the first material on a mesh in order for them to be baked.

For example, in Blender, this means the material which will be replaced with your CompositeMaterial must be the highest element in the list of materials for an object.