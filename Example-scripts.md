Example scripts are located in `PixelHeroes/Common/Scripts/ExampleScripts`. Please note that each game is unique, and you may use these scripts as is or modify them to fit your needs. Anyway, **we don't provide support for example scripts**. You'll find documentation on these scripts on this page.

### Basics
At first, you need to learn about `Collider2D` and `Rigidbody2D`. `Collider2D` represents object bounds and shape, while `Rigidbody2D` represents physical features like mass and gravity. Considering you're making a 2D game, it's better to use 2D colliders and rigidbodies. But you can also use regular 3D `Collider` and `Rigidbody` if needed. Please refer to Unity website for documentation.

### User input
To handle user input, you should use `Input` class that contains a lot of methods like `GetKey` or `GetAxis`. You should handle user input in `Update`. Our examples include `CharacterControls` script to handle user input.

### Character controller
`CharacterController2D` is our example script responsible for character movement, jumping, gravity and other physics related features. It's driven by `CharacterControls`.

### Animations
`CharacterAnimation` is our example script responsible for playing animations. It's also driven by `CharacterControls`. `CharacterAnimation` uses animation parameters to play different animations. Please refer to Unity website to learn more about animation, animation clips, parameters and transitions.