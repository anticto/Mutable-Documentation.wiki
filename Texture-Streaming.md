Since version Unreal Engine 5.2 Mutable instances can generate their textures progressively. This has the following impact:
- Objects are ready to render much faster, but at a lower quality.
- Objects use less memory because larger texture mipmaps that are not needed won't be generated and won't use CPU or GPU memory.
- Total object generation time is larger, because some work is repeated for every mipmap update.
- There is a visible transition when texture mipmaps are updated, exactly like with the standard Unreal Engine texture streaming.
- The Mutable runtime is busier more often, which may delay the updates of other objects.

The general recommendation and also the default behaviour is: **Enable texture straming** when in-game. **Disable texture streaming** when the player is customizing an object, to prevent texture popping on updates.