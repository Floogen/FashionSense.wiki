Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`StartingPosition` | `true` | Used to determine where the starting point is (top-left most pixel for the `AccessoryModel`) | `N/A`
`HeadPosition` | `true` | Where the player's head would be in relation to the accessories in `accessory.png` | `N/A`
`AccessorySize` | `true` | Specifies how width and long the accessories sprite is in pixels | `N/A`
`Flipped` | `false` | Flips the accessories sprite if `true`, which is useful for `LeftAccessory` / `RightAccessory` | `false`
`Scale` | `false` | Determines how the accessory's size is scaled when drawn | `4.0`
`HideWhileSwimming` | `false` | If `true` and the player is swimming, hides the accessories sprite | `false`
`HideWhileWearingBathingSuit ` | `false` | If `true` and the player is wearing a bathing suit, hides the accessories sprite | `false`
`HideWaterLine` | `false` | If `true` and the player is swimming, hides water line sprite that appears while swimming | `false`
`HideSleeves` | `false` | If `true`, hides the player's sleeves / arms | `false`
`DrawBeforeHair` <sup>[2](#drawBeforeHair)</sup> | `false` | Draws the accessory behind the player's hair | `false`
`DrawAfterPlayer` <sup>[1](#drawAfterPlayer)</sup> | `false` | Draws the accessory after the player's body | `false`
`DrawAfterSleeves` | `false` | Performs the draw after the player's sleeves are drawn.<br/>Note that this will automatically set `DrawAfterPlayer` to `true`. | `false`
`RequireAnimationToFinish` | `false` | Prevents the movement animation from finishing early, even if the player has stopped moving  | `false`
`DisableGrayscale` | `false` | Disables the player's accessory color choice and uses the sprite's native color instead | `false`
`DisableSkinGrayscale` | `false` | If `true`, prevents the accessory's `SkinToneMasks` from being affected by the player's color choice | `false`
`IsPrismatic` | `false` | Causes the sprite to change colors, similar to the [prismatic slime](https://stardewvalleywiki.com/Slimes#Prismatic_Slime) | `false`
`PrismaticAnimationSpeedMultiplier` | `false` | Determines how quickly the prismatic colors change | `1.0`
`ColorMasks` | `false` | List of RGB colors to use as a color mask.<br/>Any color given will be replaced by the player's color choice or by a prismatic color (if `IsPrismatic` is set to true).<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Color-Masks-Property) | `null`
`SkinToneMasks` | `false` | Three RGB colors to use as a color mask for the player's skin.<br/> The colors given will be replaced by the player's skin tone which consists of three shades (darkest, medium and lightest).<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Skin-Tone-Masks-Property) | `null`
`UniformAnimation` | `false` | Animation to always play, regardless of player movement.<br/>This is ignored if `IdleAnimation` or `MovementAnimation` are given.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Animation-Properties) | `null`
`IdleAnimation` | `false` | Animation to play while the player is standing still.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Animation-Properties) | `null`
`MovementAnimation` | `false` | Animation to play while the player is moving.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Animation-Properties) | `null`


1. <a name="drawAfterPlayer"> Starting in v2.6.2, in order to better represent its functionality, `DrawBeforePlayer` was renamed to `DrawAfterPlayer`.
2. <a name="drawBeforeHair"> Starting in v5.0.0, and in order to better represent its functionality, `DrawBeforeHair` was renamed to `DrawBehindHead`.

&nbsp;
## All Four Accessory Models Example
![](https://github.com/Floogen/FashionSense/blob/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Accessories/FlowingScarf/accessory.png)

```json
{
  "Name": "Flowing Scarf",
  "FrontAccessory": {
    "DisableGrayscale": true,
    "StartingPosition": {
      "X": 0,
      "Y": 0
    },
    "HeadPosition": {
      "X": 0,
      "Y": 0
    },
    "AccessorySize": {
      "Width": 16,
      "Length": 32
    },
    "IdleAnimation": [
      {
        "Frame": 0
      }
    ]
  },
  "BackAccessory": {
    "DisableGrayscale": true,
    "StartingPosition": {
      "X": 16,
      "Y": 0
    },
    "HeadPosition": {
      "X": 0,
      "Y": 0
    },
    "AccessorySize": {
      "Width": 16,
      "Length": 32
    },
    "MovementAnimation": [
      {
        "Frame": 0,
        "Duration": 100
      },
      {
        "Frame": 1,
        "Duration": 100,
        "OverrideStartingIndex": true
      },
      {
        "Frame": 2,
        "Duration": 100
      },
      {
        "Frame": 3,
        "Duration": 100
      }
    ]
  },
  "RightAccessory": {
    "DisableGrayscale": true,
    "StartingPosition": {
      "X": 0,
      "Y": 32
    },
    "HeadPosition": {
      "X": 16,
      "Y": 0
    },
    "AccessorySize": {
      "Width": 32,
      "Length": 32
    },
    "MovementAnimation": [
      {
        "Frame": 0,
        "Duration": 125
      },
      {
        "Frame": 1,
        "Duration": 125,
        "OverrideStartingIndex": true
      },
      {
        "Frame": 2,
        "Duration": 125
      },
      {
        "Frame": 3,
        "Duration": 125
      }
    ]
  },
  "LeftAccessory": {
    "DisableGrayscale": true,
    "Flipped": true,
    "StartingPosition": {
      "X": 0,
      "Y": 32
    },
    "HeadPosition": {
      "X": 0,
      "Y": 0
    },
    "AccessorySize": {
      "Width": 32,
      "Length": 32
    },
    "MovementAnimation": [
      {
        "Frame": 0,
        "Duration": 125
      },
      {
        "Frame": 1,
        "Duration": 125,
        "OverrideStartingIndex": true
      },
      {
        "Frame": 2,
        "Duration": 125
      },
      {
        "Frame": 3,
        "Duration": 125
      }
    ]
  }
}
```
