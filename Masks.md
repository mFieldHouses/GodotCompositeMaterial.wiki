### Masks are textures or generated values that determine how much the corresponding layer will show per pixel. You can create textures for use as masking, or generate masks per layer with noise or based on object position, orientation and more.

There are a few types of mask:

* Texture Mask
* Directional Mask
* Positional Mask
* Vertex Color Mask
* UV Mask
* Normal Map Slope Mask


***


### Texture Mask
Texture masks are masks applied to the object based on an image and UV coordinates. You can either create them manually or generate them using noise or other procedural generation methods. 
Per layer, you have 2 texture masks. These are labeled mask A and mask B. There is no difference between the two.

Parameters:

* **texture_masks_mix_operation:**
  * Determines by what operation the two masks will be combined. There are a few options:
    * Add: Adds the values of the two masks together.
    * Subtract: Subtracts the value of the two masks from each other. The value of **texture_masks_subtraction_order** determines which mask is the left hand side of the operation and which is the right hand side.
    * Multiply: Multiplies the values of the two masks with each other.

* **texture_masks_mixing_step:**
  * Determines in which mixing step the resulting mask will be processed.



### Directional Mask
The directional mask's value is based on what way the surface normal is facing. This mask can be used in either global or local space.

Parameters:

* **directional_mask_mode:**
  * Determines what value the directional mask will take on, or whether it will do that at all. Can either be set to **Disabled** or any direction of your choice. 
* **directional_mask_space:**
  * Determines whether the surface normals will be processed as if in local space or global space. The difference between the two that in local space, the normals will always point in their default directions to the shader, regardless of object orientation. In global space, the shader will look at the surface normals' orientation relative to the global space.
* **directional_mask_color_ramp:**
  * When set to a GradientTexture1D, it will use the mask's value as an x-coordinate (ranging from 0 to 1) to look up the color-ramp's value, which is then used as the mask's resulting value. Can be used to create more sharp mask borders, or miscellaneous patterns.
* **directional_mask_mixing_step:**
  * Determines in which mixing step the resulting mask will be processed.



### Positional Mask
The positional mask's value is based on where the pixel rendered is located in 3D space. This mask can be used in either global or local space.

Parameters:

* **positional_mask_mode:**
  * Determines in which space the positional mask will take effect, or whether it will at all. Can be set to the following values:
    * Disabled: The mask will take on a value of 0 everywhere.
    * Global: The mask's value will be determined based on the vertex's location in global 3D space. Can be used to make materials that are partially submerged in a liquid.
    * Local: The mask's value will be determined based on the vertex's location in local 3D space. This means that regardless of the position of the mesh, the mask will always look at the default position of the vertex.

* **positional_mask_color_ramp:**
  * When set to a GradientTexture1D, it will use the mask's value as an x-coordinate (ranging from 0 to 1) to look up the color-ramp's value, which is then used as the mask's resulting value. Can be used to create more sharp mask borders, or miscellaneous patterns.

* **positional_mask_axis:**
  * Determines based on what axis the positional mask will take on its value.

* **positional_mask_max & positional_mask_min:**
  * These two values are used to determine starting from what position on the chose axis the positional mask will return absolute 0 (positional_mask_mix) and absolute 1 (positional_mask_max). Inbetween these values, the mask's value will be linearly interpolated.

* **positional_mask_mixing_step:**
  * Determines in which mixing step the resulting mask will be processed.