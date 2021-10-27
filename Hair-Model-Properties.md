Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`StartingPosition` | `true` | Used to determine where the starting point is (top-left most pixel for the `HairModel`) | `N/A`
`HeadPosition` | `true` | Used to tell the framework where the player's head would be in relation to the hairstyle | `N/A`
`HairSize` | `true` | Specifies how width and long the hairstyle sprite is | `N/A`
`Flipped` | `false` | Flips the hairstyle sprite if `true`, which is useful for `LeftHair` / `RightHair` | `false`
`RequireAnimationToFinish` | `false` | Forces the movement animation to finish, even if the player has stopped moving  | `false`
`DisableGrayscale` | `false` | Disables the player's hair color choice and uses the sprite's native color instead | `false`
`IdleAnimation` | `false` | Animation to play while the player is standing still.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Animation-Properties) | `null`
`MovementAnimation` | `false` | Animation to play while the player is moving.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Animation-Properties) | `null`