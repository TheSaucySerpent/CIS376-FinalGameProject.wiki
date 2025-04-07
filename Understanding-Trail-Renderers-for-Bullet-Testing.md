Trail renderers can be placed on the bullet prefab in order to see the trail of the bullet over time. This can be used for testing or for cool effects on special bullets. 

## How to Use Trail Renderers
---
1. On the bullet prefab, add a trail renderer
* Settings Used: 
    * Time: 0.7
    * Color: Red
    * Width: 0, 0.10 --> 0.8, 0
2. Create a new material in your materials folder with the Particles/Standard Unlit Shader (Special Particles Shader)
* Settings Used:
    * Color: Red
    * Emitting: Yes (makes it glow, like it’s giving off light — even if there’s no actual light source nearby)
3. Add this material to the trail renderer

