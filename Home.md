Welcome to the PixelHeroesHub wiki! Are you looking for [FAQ](https://github.com/hippogamesunity/PixelHeroesHub/wiki/FAQ)? More detailed documentation will appear soon.

### How to use
To start using our asset, download and import it with `Package Manager`, then open `CharacterEditor` scene and press `Play`.
You can build customized characters and then save them as PNG sprite sheets. You can use sprite sheets with Unity or other game engines.

### Animation
We use `SpriteLibrary` and `SpriteResolver` from Unity's `2D Animation` package to swap sprites, you can refer to Unity website to learn more. You will find animation clips inside `Animation\Character` folder.

### Building character controls system
You can use Unity's built-in component `CharacterController` (refer to Unity website for documentation). If you want to use `CharacterController`, you should use 3D colliders in your game (there is no CharacterController2D alternative). Refer to `CharacterControls.cs` example script to learn how to control characters. Alternatively, you can write your own CharacterController2D or use [this](https://github.com/Brackeys/2D-Character-Controller).

### Building characters at runtime (on the fly)
Our asset can generate temporary runtime sprite sheets and `Sprite Library Asset`. All you need to do is:
* Navigate to `CharacterBuilder` component attached to a character
* Set string equipment names for each layer (pattern is "NAME" or "NAME#FFFFFF:0:0:0" with color and HSV adjustment)
* Press Rebuild on the component

You can do this both from Inspector or from code.

### Sprite effects (dust, fire muzzle and other)
When character runs on jumps, you can play dust effects based on sprite sheets. You will find animation clips for effects inside `Animation\SpriteEffect` folder. Refer to `CreateSpriteEffect` method inside CharacterControls.cs to learn how to create sprite effects. When creating fire muzzles, you can use `Character.FireMuzzlePosition` to get the offset.

### Firearms
When making a game with Unity, you may want to additionaly rotate a firearm, or implement shooting/recoil animation from any animation state (for example when jumping or crouching). This is possible with `Detached` firearm, when it has a separate `Sprite Renderer` that you can fully control (it's not baked to the main sprite sheet). If you want to use sprite sheets only, or if you use another game engine, you should use `Attached` firearms that are merged with the main sprite sheet. To switch firearm modes use `Detached Firearm` toogle on the main `Character` script.