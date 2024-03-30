Welcome to the PixelHeroesHub wiki!

### How to use
To start using our asset, download and import it with `Package Manager`, then open `CharacterEditor` scene and press `Play`.
You can build customized characters and then save them as PNG sprite sheets. You can use sprite sheets with Unity or other game engines.

### Animation
We use `SpriteLibrary` and `SpriteResolver` from Unity's `2D Animation` package to swap sprites, you can refer to Unity website to learn more. You will find animation clips inside `Animation\Character` folder.

### Buulding character controls system
You can use Unity's built-in component `CharacterController` (refer to Unity website for documentation). If you want to use `CharacterController`, you should use 3D colliders in your game (there is no CharacterController2D alternative). Refer to `CharacterControls.cs` example script to learn how to control characters.

### Dust particles
When character runs on jumps, you can play dust effects based on sprite sheets. You will find dust animation clips inside `Animation\Dust` folder. Refer to `PlayDust` method inside CharacterControls.cs to learn how to create dust effects.

Are you looking for [FAQ](https://github.com/hippogamesunity/PixelHeroesHub/wiki/FAQ)? More detailed documentation will appear soon.
