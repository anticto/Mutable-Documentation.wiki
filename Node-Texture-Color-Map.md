<img width="100%" alt="image" src="https://github.com/anticto/Mutable-Documentation/assets/7405808/e3ebca55-39d1-4147-9e07-25147bf55527" />

Creates a new texture based on the Mutable texture provided on pin "Base" and the gradient texture provided on the input pin "Map". The result of the operation of this node is a texture based on the "base" texture but where each of the pixels have seen their color value updated based on the X position that the value of the pixel maps onto the "Map" gradient texture.

In more simple terms, the dark areas of the base texture will be swapped in color to make use of the colors found on the left side of the "Map" input texture, the mid tones will see a similar effect just that the new values will be mapped to the middle range of the input gradient and, at least, the higher value pixels will be updated to use the color found on the right side of the input gradient map.

An optional **Mask** input restricts which areas are affected: values below 0.5 (gray) are left unprocessed.


