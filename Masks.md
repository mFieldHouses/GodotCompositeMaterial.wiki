### Masks are textures or generated values that determine how much the corresponding layer will show per pixel. You can create textures for use as masking, or generate masks per layer with noise or based on object position, orientation and more.

There are a few types of mask:

* Texture Mask
* Directional Mask
* Positional Mask
* Vertex Color Mask
* UV Mask
* Normal Slope Mask

### Texture Mask
Texture masks are masks applied to the object based on an image and UV coordinates. You can either create them manually or generate them using noise or other procedural generation methods. 
Per layer, you have 2 texture masks. These are labeled mask A and mask B. There is no difference between the two.
Here are the different values for the texture masks and what they do:
* **texture_masks_mix_operation:**
  * Determines by what operation the two masks will be combined. There are a few suboptions:
    * Add: Adds the values of the two masks together.
    * Subtract: Subtracts the value of the two masks from each other. The value of **texture_masks_subtraction_order** determines which mask is the left hand side of the operation and which is the right hand side.
    * Multiplu: Multiplies the values of the two masks with each other.