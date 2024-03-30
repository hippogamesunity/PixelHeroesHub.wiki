### What is Pixel Heroes?
Our asset can create sprite sheets and save them to PNG for further use.

### How does animation work?
We just swap sprites with SpriteLibrary and SpriteResolver. You can read more about these features on Unity [website](https://docs.unity3d.com/Packages/com.unity.2d.animation@3.0/api/UnityEngine.Experimental.U2D.Animation.html). All animation transitions are controlled by animation parameters, you can refer to `Animation/Controller` for more details.

### How can I slice textures to sprite sheets?
Use our tool `Window/Pixel Heroes/Sprite Sheet Slicer`.

### How can I create Sprite Library Asset?
Create Sprite Library Asset (navigate to `Project` window > right mouse click > `Create/2D/Sprite Library Asset`). Then use our tool `Window/Pixel Heroes/Sprite Library Setup`.

### Can I change equipment on fly, at runtime?
Sure, our asset can generate temporary runtime sprite sheets and Sprite Library Assets. All you need to do is:
* Navigate to `CharacterBuilder` component attached to a character

* Set string equipment names for each layer (pattern is "NAME" or "NAME#FFFFFF:0:0:0" with color and HSV adjustment)
* Press `Rebuild` on the component
* You can do this both from Inspector or from code

### Can I add my own arts?
Yes, you can create sprite sheets and save PNG to `Sprites` folder. Then select `Resources\SpriteCollection` and press `Refresh` on it.

### Can I use saved sprite sheets with other game engines?
Yes, you can. Move files to your project and configure slicing. If you need an example of slicing, please refer to `Sprites/Example.png`.

### Can Pixel Heroes Editor work with other (custom) sprite sheet formats?
Unfortunately, no. There are many specific code parts that depend on current slicing.

### What is a detached firearm?
When making a game with Unity, you may want to additionaly rotate a firearm, or implement shooting/recoil animation from any animation state (for example when jumping or crouching). This is possible with a `detached` firearm when it has a separate Sprite Renderer that you can fully control (it's not baked to the charater's sprite sheet). If you want to use sprite sheets only, or if you use another game engine, you should use `attached` firearms that are merged with the main sprite sheet. To switch firearm modes use `Detached Firearm` toogle on the main `Character` script.