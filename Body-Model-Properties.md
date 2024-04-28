Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`StartingPosition` | `true` | Used to determine where the starting point is (top-left most pixel for the `BodyModel`) | `N/A`
`EyeBackgroundPosition` | `true` | Where the player's face / eye background (for blinking) would be in relation to the body in `body.png` | `N/A`
`EyePosition` | `true` | Where the player's eyes (for blinking) would be in relation to the body in `body.png` | `N/A`
`BodySize` | `true` | Specifies how width and long the hats sprite is in pixels | `N/A`
`HideEyes` | `false` | Disables drawing the player's eyes animation | `false`
`Flipped` | `false` | Flips the hats sprite if `true`, which is useful for `LeftBody` / `RightBody` | `false`
`Scale` | `false` | Determines how the hat's size is scaled when drawn | `4.0`
`DrawOrderOverride` | `false` | Overrides the default draw order for this appearance. <br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/DrawOrderOverride-Property) | `false`
`AccessoryOffset` | `false` | The offset to apply to all equipped accessories | `0`
`HeadOffset` | `false` | The offset to apply to all equipped hairs and hats | `0`
`LegOffset` | `false` | The offset to apply to all equipped pants and shoes | `0`
`BodyOffset` | `false` | The offset to apply to all equipped shirts | `0`
`ArmsOffset` | `false` | The offset to apply to all equipped sleeves | `0`
`HideWhileSwimming` | `false` | If `true` and the player is swimming, hides the hat sprite | `false`
`HideWhileWearingBathingSuit` | `false` | If `true` and the player is wearing a bathing suit, hides the hat sprite | `false`
`HideWaterLine` | `false` | If `true` and the player is swimming, hides water line sprite that appears while swimming | `false`
`HideSleeves` | `false` | If `true`, hides the player's sleeves / arms | `false`
`HideHair` | `false` | Hides the player's hair | `false`
`RequireAnimationToFinish` | `false` | Prevents the movement animation from finishing early, even if the player has stopped moving  | `false`
`DisableGrayscale` | `false` | Disables the player's hat color choice and uses the sprite's native color instead | `false`
`DisableSkinGrayscale` | `false` | If `true`, prevents the hat's `SkinToneMasks` from being affected by the player's color choice | `false`
`IsPrismatic` | `false` | Causes the sprite to change colors, similar to the [prismatic slime](https://stardewvalleywiki.com/Slimes#Prismatic_Slime) | `false`
`PrismaticAnimationSpeedMultiplier` | `false` | Determines how quickly the prismatic colors change | `1.0`
`ColorMasks` | `false` | List of RGB colors to use as a color mask.<br/>Any color given will be replaced by the player's color choice or by a prismatic color (if `IsPrismatic` is set to true).<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Color-Masks-Property) | `null`
`ColorMaskLayers` | `false` | List of color mask layers, which can be used to create multiple colorable sections.<br/>Any color given will be replaced by the player's color choice, unless `IgnoreUserColorChoice` is set to true).<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Color-Mask-Layers-Property) | `null`
`SkinToneMasks` | `false` | Three RGB colors to use as a color mask for the player's skin.<br/> The colors given will be replaced by the player's skin tone which consists of three shades (darkest, medium and lightest).<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Skin-Tone-Masks-Property) | `null`
`UniformAnimation` | `false` | Animation to always play, regardless of player movement.<br/>This is ignored if `IdleAnimation` or `MovementAnimation` are given.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Animation-Properties) | `null`
`IdleAnimation` | `false` | Animation to play while the player is standing still.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Animation-Properties) | `null`
`MovementAnimation` | `false` | Animation to play while the player is moving.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Animation-Properties) | `null`
`Tags` | `false` | A list of keywords that can be searched against in the appearance search menu | `[]`

&nbsp;
## All Four Body Example
![](https://github.com/Floogen/FashionSense/blob/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Bodies/BodyTemplate/body.png)

```json
{
  // See the wiki for all body properties: https://github.com/Floogen/FashionSense/wiki/Body-Model-Properties
  "Name": "Default (Short)",
  "Format": "6.3.0",
  "FrontBody": {
    "ColorMaskLayers": [
      {
        "Name": "Skin Color",
        "Values": [
          [ 107, 0, 58 ],
          [ 224, 107, 101 ],
          [ 249, 174, 137 ]
        ]
      },
      {
        "Name": "Eye Color",
        "DefaultColor": [ 104, 43, 15 ],
        "Values": [
          [ 196, 196, 196 ],
          [ 102, 102, 102 ]
        ]
      },
      {
        "Name": "Eyebrow Color",
        "DefaultColor": [ 0, 0, 0 ],
        "Values": [
          [ 230, 230, 230 ]
        ]
      }
    ],
    "StartingPosition": {
      "X": 0,
      "Y": 0
    },
    "EyeBackgroundPosition": 40,
    "EyePosition": 44,
    "AccessoryOffset": 4,
    "LegOffset": 0,
    "HeadOffset": 0,
    "ArmsOffset": 0,
    "BodyOffset": 4,
    "BodySize": {
      "Width": 16,
      "Length": 32
    },
    "UniformAnimation": [
      {
        "Frame": 0,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 0
          }
        ]
      },
      {
        "Frame": 1,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 1
          }
        ]
      },
      {
        "Frame": 2,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 2
          }
        ]
      },
      {
        "Frame": 3,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 3
          }
        ]
      },
      {
        "Frame": 4,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 4
          }
        ]
      },
      {
        "Frame": 5,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 5
          }
        ]
      },
      {
        "Frame": 6,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 6
          }
        ]
      },
      {
        "Frame": 7,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 7
          }
        ]
      },
      {
        "Frame": 8,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 8
          }
        ]
      },
      {
        "Frame": 9,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 9
          }
        ]
      },
      {
        "Frame": 10,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 10
          }
        ]
      },
      {
        "Frame": 11,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 11
          }
        ]
      },
      {
        "Frame": 12,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 12
          }
        ]
      },
      {
        "Frame": 13,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 13
          }
        ]
      },
      {
        "Frame": 14,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 14
          }
        ]
      },
      {
        "Frame": 15,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 15
          }
        ]
      },
      {
        "Frame": 16,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 16
          }
        ]
      },
      {
        "Frame": 17,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 17
          }
        ]
      },
      {
        "Frame": 18,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 18
          }
        ]
      },
      {
        "Frame": 19,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 19
          }
        ]
      },
      {
        "Frame": 20,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 20
          }
        ]
      },
      {
        "Frame": 21,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 21
          }
        ]
      },
      {
        "Frame": 22,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 22
          }
        ]
      },
      {
        "Frame": 23,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 23
          }
        ]
      },
      {
        "Frame": 24,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 24
          }
        ]
      },
      {
        "Frame": 25,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 25
          }
        ]
      },
      {
        "Frame": 26,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 26
          }
        ]
      },
      {
        "Frame": 27,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 27
          }
        ]
      },
      {
        "Frame": 28,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 28
          }
        ]
      },
      {
        "Frame": 29,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 29
          }
        ]
      },
      {
        "Frame": 30,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 30
          }
        ]
      },
      {
        "Frame": 31,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 31
          }
        ]
      },
      {
        "Frame": 32,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 32
          }
        ]
      },
      {
        "Frame": 33,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 33
          }
        ]
      },
      {
        "Frame": 34,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 34
          }
        ]
      },
      {
        "Frame": 35,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 35
          }
        ]
      },
      {
        "Frame": 36,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 36
          }
        ]
      },
      {
        "Frame": 37,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 37
          }
        ]
      },
      {
        "Frame": 38,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 38
          }
        ]
      },
      {
        "Frame": 39,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 39
          }
        ]
      },
      {
        "Frame": 40,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 40
          }
        ]
      },
      {
        "Frame": 41,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 41
          }
        ]
      },
      {
        "Frame": 42,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 42
          }
        ]
      },
      {
        "Frame": 43,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 43
          }
        ]
      },
      {
        "Frame": 44,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 44
          }
        ]
      },
      {
        "Frame": 45,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 45
          }
        ]
      },
      {
        "Frame": 46,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 46
          }
        ]
      },
      {
        "Frame": 47,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 47
          }
        ]
      },
      {
        "Frame": 48,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 48
          }
        ]
      },
      {
        "Frame": 49,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 49
          }
        ]
      },
      {
        "Frame": 50,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 50
          }
        ]
      },
      {
        "Frame": 51,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 51
          }
        ]
      },
      {
        "Frame": 52,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 52
          }
        ]
      },
      {
        "Frame": 53,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 53
          }
        ]
      },
      {
        "Frame": 54,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 54
          }
        ]
      },
      {
        "Frame": 55,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 55
          }
        ]
      },
      {
        "Frame": 56,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 56
          }
        ]
      },
      {
        "Frame": 57,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 57
          }
        ]
      },
      {
        "Frame": 58,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 58
          }
        ]
      },
      {
        "Frame": 59,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 59
          }
        ]
      },
      {
        "Frame": 60,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 60
          }
        ]
      },
      {
        "Frame": 61,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 61
          }
        ]
      },
      {
        "Frame": 62,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 62
          }
        ]
      },
      {
        "Frame": 63,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 63
          }
        ]
      },
      {
        "Frame": 64,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 64
          }
        ]
      },
      {
        "Frame": 65,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 65
          }
        ]
      },
      {
        "Frame": 66,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 66
          }
        ]
      },
      {
        "Frame": 67,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 67
          }
        ]
      },
      {
        "Frame": 68,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 68
          }
        ]
      },
      {
        "Frame": 69,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 69
          }
        ]
      },
      {
        "Frame": 70,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 70
          }
        ]
      },
      {
        "Frame": 71,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 71
          }
        ]
      },
      {
        "Frame": 72,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 72
          }
        ]
      },
      {
        "Frame": 73,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 73
          }
        ]
      },
      {
        "Frame": 74,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 74
          }
        ]
      },
      {
        "Frame": 75,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 75
          }
        ]
      },
      {
        "Frame": 76,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 76
          }
        ]
      },
      {
        "Frame": 77,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 77
          }
        ]
      },
      {
        "Frame": 78,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 78
          }
        ]
      },
      {
        "Frame": 79,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 79
          }
        ]
      },
      {
        "Frame": 80,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 80
          }
        ]
      },
      {
        "Frame": 81,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 81
          }
        ]
      },
      {
        "Frame": 82,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 82
          }
        ]
      },
      {
        "Frame": 83,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 83
          }
        ]
      },
      {
        "Frame": 84,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 84
          }
        ]
      },
      {
        "Frame": 85,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 85
          }
        ]
      },
      {
        "Frame": 86,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 86
          }
        ]
      },
      {
        "Frame": 87,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 87
          }
        ]
      },
      {
        "Frame": 88,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 88
          }
        ]
      },
      {
        "Frame": 89,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 89
          }
        ]
      },
      {
        "Frame": 90,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 90
          }
        ]
      },
      {
        "Frame": 91,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 91
          }
        ]
      },
      {
        "Frame": 92,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 92
          }
        ]
      },
      {
        "Frame": 93,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 93
          }
        ]
      },
      {
        "Frame": 94,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 94
          }
        ]
      },
      {
        "Frame": 95,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 95
          }
        ]
      },
      {
        "Frame": 96,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 96
          }
        ]
      },
      {
        "Frame": 97,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 97
          }
        ]
      },
      {
        "Frame": 98,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 98
          }
        ]
      },
      {
        "Frame": 99,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 99
          }
        ]
      },
      {
        "Frame": 100,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 100
          }
        ]
      },
      {
        "Frame": 101,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 101
          }
        ]
      },
      {
        "Frame": 102,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 102
          }
        ]
      },
      {
        "Frame": 103,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 103
          }
        ]
      },
      {
        "Frame": 104,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 104
          }
        ]
      },
      {
        "Frame": 105,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 105
          }
        ]
      },
      {
        "Frame": 106,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 106
          }
        ]
      },
      {
        "Frame": 107,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 107
          }
        ]
      },
      {
        "Frame": 108,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 108
          }
        ]
      },
      {
        "Frame": 109,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 109
          }
        ]
      },
      {
        "Frame": 110,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 110
          }
        ]
      },
      {
        "Frame": 111,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 111
          }
        ]
      },
      {
        "Frame": 112,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 112
          }
        ]
      },
      {
        "Frame": 113,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 113
          }
        ]
      },
      {
        "Frame": 114,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 114
          }
        ]
      },
      {
        "Frame": 115,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 115
          }
        ]
      },
      {
        "Frame": 116,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 116
          }
        ]
      },
      {
        "Frame": 117,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 117
          }
        ]
      },
      {
        "Frame": 118,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 118
          }
        ]
      },
      {
        "Frame": 119,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 119
          }
        ]
      },
      {
        "Frame": 120,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 120
          }
        ]
      },
      {
        "Frame": 121,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 121
          }
        ]
      },
      {
        "Frame": 122,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 122
          }
        ]
      },
      {
        "Frame": 123,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 123
          }
        ]
      },
      {
        "Frame": 124,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 124
          }
        ]
      },
      {
        "Frame": 125,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 125
          }
        ]
      }
    ]
  },
  "RightBody": {
    "ColorMaskLayers": [
      {
        "Name": "Skin Color",
        "Values": [
          [ 107, 0, 58 ],
          [ 224, 107, 101 ],
          [ 249, 174, 137 ]
        ]
      },
      {
        "Name": "Eye Color",
        "DefaultColor": [ 104, 43, 15 ],
        "Values": [
          [ 196, 196, 196 ],
          [ 102, 102, 102 ]
        ]
      },
      {
        "Name": "Eyebrow Color",
        "DefaultColor": [ 0, 0, 0 ],
        "Values": [
          [ 230, 230, 230 ]
        ]
      }
    ],
    "StartingPosition": {
      "X": 0,
      "Y": 0
    },
    "EyeBackgroundPosition": 40,
    "EyePosition": 40,
    "AccessoryOffset": 4,
    "LegOffset": 0,
    "HeadOffset": 0,
    "ArmsOffset": 0,
    "BodyOffset": 4,
    "BodySize": {
      "Width": 16,
      "Length": 32
    },
    "UniformAnimation": [
      {
        "Frame": 0,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 0
          }
        ]
      },
      {
        "Frame": 1,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 1
          }
        ]
      },
      {
        "Frame": 2,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 2
          }
        ]
      },
      {
        "Frame": 3,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 3
          }
        ]
      },
      {
        "Frame": 4,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 4
          }
        ]
      },
      {
        "Frame": 5,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 5
          }
        ]
      },
      {
        "Frame": 6,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 6
          }
        ]
      },
      {
        "Frame": 7,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 7
          }
        ]
      },
      {
        "Frame": 8,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 8
          }
        ]
      },
      {
        "Frame": 9,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 9
          }
        ]
      },
      {
        "Frame": 10,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 10
          }
        ]
      },
      {
        "Frame": 11,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 11
          }
        ]
      },
      {
        "Frame": 12,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 12
          }
        ]
      },
      {
        "Frame": 13,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 13
          }
        ]
      },
      {
        "Frame": 14,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 14
          }
        ]
      },
      {
        "Frame": 15,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 15
          }
        ]
      },
      {
        "Frame": 16,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 16
          }
        ]
      },
      {
        "Frame": 17,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 17
          }
        ]
      },
      {
        "Frame": 18,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 18
          }
        ]
      },
      {
        "Frame": 19,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 19
          }
        ]
      },
      {
        "Frame": 20,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 20
          }
        ]
      },
      {
        "Frame": 21,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 21
          }
        ]
      },
      {
        "Frame": 22,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 22
          }
        ]
      },
      {
        "Frame": 23,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 23
          }
        ]
      },
      {
        "Frame": 24,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 24
          }
        ]
      },
      {
        "Frame": 25,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 25
          }
        ]
      },
      {
        "Frame": 26,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 26
          }
        ]
      },
      {
        "Frame": 27,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 27
          }
        ]
      },
      {
        "Frame": 28,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 28
          }
        ]
      },
      {
        "Frame": 29,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 29
          }
        ]
      },
      {
        "Frame": 30,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 30
          }
        ]
      },
      {
        "Frame": 31,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 31
          }
        ]
      },
      {
        "Frame": 32,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 32
          }
        ]
      },
      {
        "Frame": 33,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 33
          }
        ]
      },
      {
        "Frame": 34,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 34
          }
        ]
      },
      {
        "Frame": 35,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 35
          }
        ]
      },
      {
        "Frame": 36,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 36
          }
        ]
      },
      {
        "Frame": 37,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 37
          }
        ]
      },
      {
        "Frame": 38,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 38
          }
        ]
      },
      {
        "Frame": 39,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 39
          }
        ]
      },
      {
        "Frame": 40,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 40
          }
        ]
      },
      {
        "Frame": 41,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 41
          }
        ]
      },
      {
        "Frame": 42,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 42
          }
        ]
      },
      {
        "Frame": 43,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 43
          }
        ]
      },
      {
        "Frame": 44,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 44
          }
        ]
      },
      {
        "Frame": 45,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 45
          }
        ]
      },
      {
        "Frame": 46,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 46
          }
        ]
      },
      {
        "Frame": 47,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 47
          }
        ]
      },
      {
        "Frame": 48,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 48
          }
        ]
      },
      {
        "Frame": 49,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 49
          }
        ]
      },
      {
        "Frame": 50,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 50
          }
        ]
      },
      {
        "Frame": 51,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 51
          }
        ]
      },
      {
        "Frame": 52,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 52
          }
        ]
      },
      {
        "Frame": 53,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 53
          }
        ]
      },
      {
        "Frame": 54,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 54
          }
        ]
      },
      {
        "Frame": 55,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 55
          }
        ]
      },
      {
        "Frame": 56,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 56
          }
        ]
      },
      {
        "Frame": 57,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 57
          }
        ]
      },
      {
        "Frame": 58,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 58
          }
        ]
      },
      {
        "Frame": 59,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 59
          }
        ]
      },
      {
        "Frame": 60,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 60
          }
        ]
      },
      {
        "Frame": 61,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 61
          }
        ]
      },
      {
        "Frame": 62,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 62
          }
        ]
      },
      {
        "Frame": 63,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 63
          }
        ]
      },
      {
        "Frame": 64,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 64
          }
        ]
      },
      {
        "Frame": 65,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 65
          }
        ]
      },
      {
        "Frame": 66,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 66
          }
        ]
      },
      {
        "Frame": 67,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 67
          }
        ]
      },
      {
        "Frame": 68,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 68
          }
        ]
      },
      {
        "Frame": 69,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 69
          }
        ]
      },
      {
        "Frame": 70,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 70
          }
        ]
      },
      {
        "Frame": 71,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 71
          }
        ]
      },
      {
        "Frame": 72,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 72
          }
        ]
      },
      {
        "Frame": 73,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 73
          }
        ]
      },
      {
        "Frame": 74,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 74
          }
        ]
      },
      {
        "Frame": 75,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 75
          }
        ]
      },
      {
        "Frame": 76,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 76
          }
        ]
      },
      {
        "Frame": 77,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 77
          }
        ]
      },
      {
        "Frame": 78,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 78
          }
        ]
      },
      {
        "Frame": 79,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 79
          }
        ]
      },
      {
        "Frame": 80,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 80
          }
        ]
      },
      {
        "Frame": 81,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 81
          }
        ]
      },
      {
        "Frame": 82,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 82
          }
        ]
      },
      {
        "Frame": 83,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 83
          }
        ]
      },
      {
        "Frame": 84,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 84
          }
        ]
      },
      {
        "Frame": 85,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 85
          }
        ]
      },
      {
        "Frame": 86,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 86
          }
        ]
      },
      {
        "Frame": 87,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 87
          }
        ]
      },
      {
        "Frame": 88,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 88
          }
        ]
      },
      {
        "Frame": 89,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 89
          }
        ]
      },
      {
        "Frame": 90,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 90
          }
        ]
      },
      {
        "Frame": 91,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 91
          }
        ]
      },
      {
        "Frame": 92,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 92
          }
        ]
      },
      {
        "Frame": 93,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 93
          }
        ]
      },
      {
        "Frame": 94,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 94
          }
        ]
      },
      {
        "Frame": 95,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 95
          }
        ]
      },
      {
        "Frame": 96,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 96
          }
        ]
      },
      {
        "Frame": 97,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 97
          }
        ]
      },
      {
        "Frame": 98,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 98
          }
        ]
      },
      {
        "Frame": 99,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 99
          }
        ]
      },
      {
        "Frame": 100,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 100
          }
        ]
      },
      {
        "Frame": 101,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 101
          }
        ]
      },
      {
        "Frame": 102,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 102
          }
        ]
      },
      {
        "Frame": 103,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 103
          }
        ]
      },
      {
        "Frame": 104,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 104
          }
        ]
      },
      {
        "Frame": 105,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 105
          }
        ]
      },
      {
        "Frame": 106,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 106
          }
        ]
      },
      {
        "Frame": 107,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 107
          }
        ]
      },
      {
        "Frame": 108,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 108
          }
        ]
      },
      {
        "Frame": 109,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 109
          }
        ]
      },
      {
        "Frame": 110,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 110
          }
        ]
      },
      {
        "Frame": 111,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 111
          }
        ]
      },
      {
        "Frame": 112,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 112
          }
        ]
      },
      {
        "Frame": 113,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 113
          }
        ]
      },
      {
        "Frame": 114,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 114
          }
        ]
      },
      {
        "Frame": 115,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 115
          }
        ]
      },
      {
        "Frame": 116,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 116
          }
        ]
      },
      {
        "Frame": 117,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 117
          }
        ]
      },
      {
        "Frame": 118,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 118
          }
        ]
      },
      {
        "Frame": 119,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 119
          }
        ]
      },
      {
        "Frame": 120,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 120
          }
        ]
      },
      {
        "Frame": 121,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 121
          }
        ]
      },
      {
        "Frame": 122,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 122
          }
        ]
      },
      {
        "Frame": 123,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 123
          }
        ]
      },
      {
        "Frame": 124,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 124
          }
        ]
      },
      {
        "Frame": 125,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 125
          }
        ]
      }
    ]
  },
  "LeftBody": {
    "Flipped": true,
    "ColorMaskLayers": [
      {
        "Name": "Skin Color",
        "Values": [
          [ 107, 0, 58 ],
          [ 224, 107, 101 ],
          [ 249, 174, 137 ]
        ]
      },
      {
        "Name": "Eye Color",
        "DefaultColor": [ 104, 43, 15 ],
        "Values": [
          [ 196, 196, 196 ],
          [ 102, 102, 102 ]
        ]
      },
      {
        "Name": "Eyebrow Color",
        "DefaultColor": [ 0, 0, 0 ],
        "Values": [
          [ 230, 230, 230 ]
        ]
      }
    ],
    "StartingPosition": {
      "X": 0,
      "Y": 0
    },
    "EyeBackgroundPosition": 40,
    "EyePosition": 40,
    "AccessoryOffset": 4,
    "LegOffset": 0,
    "HeadOffset": 0,
    "ArmsOffset": 0,
    "BodyOffset": 4,
    "BodySize": {
      "Width": 16,
      "Length": 32
    },
    "UniformAnimation": [
      {
        "Frame": 0,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 0
          }
        ]
      },
      {
        "Frame": 1,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 1
          }
        ]
      },
      {
        "Frame": 2,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 2
          }
        ]
      },
      {
        "Frame": 3,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 3
          }
        ]
      },
      {
        "Frame": 4,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 4
          }
        ]
      },
      {
        "Frame": 5,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 5
          }
        ]
      },
      {
        "Frame": 6,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 6
          }
        ]
      },
      {
        "Frame": 7,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 7
          }
        ]
      },
      {
        "Frame": 8,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 8
          }
        ]
      },
      {
        "Frame": 9,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 9
          }
        ]
      },
      {
        "Frame": 10,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 10
          }
        ]
      },
      {
        "Frame": 11,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 11
          }
        ]
      },
      {
        "Frame": 12,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 12
          }
        ]
      },
      {
        "Frame": 13,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 13
          }
        ]
      },
      {
        "Frame": 14,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 14
          }
        ]
      },
      {
        "Frame": 15,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 15
          }
        ]
      },
      {
        "Frame": 16,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 16
          }
        ]
      },
      {
        "Frame": 17,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 17
          }
        ]
      },
      {
        "Frame": 18,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 18
          }
        ]
      },
      {
        "Frame": 19,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 19
          }
        ]
      },
      {
        "Frame": 20,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 20
          }
        ]
      },
      {
        "Frame": 21,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 21
          }
        ]
      },
      {
        "Frame": 22,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 22
          }
        ]
      },
      {
        "Frame": 23,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 23
          }
        ]
      },
      {
        "Frame": 24,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 24
          }
        ]
      },
      {
        "Frame": 25,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 25
          }
        ]
      },
      {
        "Frame": 26,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 26
          }
        ]
      },
      {
        "Frame": 27,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 27
          }
        ]
      },
      {
        "Frame": 28,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 28
          }
        ]
      },
      {
        "Frame": 29,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 29
          }
        ]
      },
      {
        "Frame": 30,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 30
          }
        ]
      },
      {
        "Frame": 31,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 31
          }
        ]
      },
      {
        "Frame": 32,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 32
          }
        ]
      },
      {
        "Frame": 33,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 33
          }
        ]
      },
      {
        "Frame": 34,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 34
          }
        ]
      },
      {
        "Frame": 35,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 35
          }
        ]
      },
      {
        "Frame": 36,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 36
          }
        ]
      },
      {
        "Frame": 37,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 37
          }
        ]
      },
      {
        "Frame": 38,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 38
          }
        ]
      },
      {
        "Frame": 39,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 39
          }
        ]
      },
      {
        "Frame": 40,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 40
          }
        ]
      },
      {
        "Frame": 41,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 41
          }
        ]
      },
      {
        "Frame": 42,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 42
          }
        ]
      },
      {
        "Frame": 43,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 43
          }
        ]
      },
      {
        "Frame": 44,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 44
          }
        ]
      },
      {
        "Frame": 45,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 45
          }
        ]
      },
      {
        "Frame": 46,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 46
          }
        ]
      },
      {
        "Frame": 47,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 47
          }
        ]
      },
      {
        "Frame": 48,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 48
          }
        ]
      },
      {
        "Frame": 49,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 49
          }
        ]
      },
      {
        "Frame": 50,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 50
          }
        ]
      },
      {
        "Frame": 51,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 51
          }
        ]
      },
      {
        "Frame": 52,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 52
          }
        ]
      },
      {
        "Frame": 53,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 53
          }
        ]
      },
      {
        "Frame": 54,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 54
          }
        ]
      },
      {
        "Frame": 55,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 55
          }
        ]
      },
      {
        "Frame": 56,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 56
          }
        ]
      },
      {
        "Frame": 57,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 57
          }
        ]
      },
      {
        "Frame": 58,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 58
          }
        ]
      },
      {
        "Frame": 59,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 59
          }
        ]
      },
      {
        "Frame": 60,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 60
          }
        ]
      },
      {
        "Frame": 61,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 61
          }
        ]
      },
      {
        "Frame": 62,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 62
          }
        ]
      },
      {
        "Frame": 63,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 63
          }
        ]
      },
      {
        "Frame": 64,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 64
          }
        ]
      },
      {
        "Frame": 65,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 65
          }
        ]
      },
      {
        "Frame": 66,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 66
          }
        ]
      },
      {
        "Frame": 67,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 67
          }
        ]
      },
      {
        "Frame": 68,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 68
          }
        ]
      },
      {
        "Frame": 69,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 69
          }
        ]
      },
      {
        "Frame": 70,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 70
          }
        ]
      },
      {
        "Frame": 71,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 71
          }
        ]
      },
      {
        "Frame": 72,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 72
          }
        ]
      },
      {
        "Frame": 73,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 73
          }
        ]
      },
      {
        "Frame": 74,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 74
          }
        ]
      },
      {
        "Frame": 75,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 75
          }
        ]
      },
      {
        "Frame": 76,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 76
          }
        ]
      },
      {
        "Frame": 77,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 77
          }
        ]
      },
      {
        "Frame": 78,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 78
          }
        ]
      },
      {
        "Frame": 79,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 79
          }
        ]
      },
      {
        "Frame": 80,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 80
          }
        ]
      },
      {
        "Frame": 81,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 81
          }
        ]
      },
      {
        "Frame": 82,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 82
          }
        ]
      },
      {
        "Frame": 83,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 83
          }
        ]
      },
      {
        "Frame": 84,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 84
          }
        ]
      },
      {
        "Frame": 85,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 85
          }
        ]
      },
      {
        "Frame": 86,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 86
          }
        ]
      },
      {
        "Frame": 87,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 87
          }
        ]
      },
      {
        "Frame": 88,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 88
          }
        ]
      },
      {
        "Frame": 89,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 89
          }
        ]
      },
      {
        "Frame": 90,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 90
          }
        ]
      },
      {
        "Frame": 91,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 91
          }
        ]
      },
      {
        "Frame": 92,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 92
          }
        ]
      },
      {
        "Frame": 93,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 93
          }
        ]
      },
      {
        "Frame": 94,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 94
          }
        ]
      },
      {
        "Frame": 95,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 95
          }
        ]
      },
      {
        "Frame": 96,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 96
          }
        ]
      },
      {
        "Frame": 97,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 97
          }
        ]
      },
      {
        "Frame": 98,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 98
          }
        ]
      },
      {
        "Frame": 99,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 99
          }
        ]
      },
      {
        "Frame": 100,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 100
          }
        ]
      },
      {
        "Frame": 101,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 101
          }
        ]
      },
      {
        "Frame": 102,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 102
          }
        ]
      },
      {
        "Frame": 103,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 103
          }
        ]
      },
      {
        "Frame": 104,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 104
          }
        ]
      },
      {
        "Frame": 105,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 105
          }
        ]
      },
      {
        "Frame": 106,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 106
          }
        ]
      },
      {
        "Frame": 107,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 107
          }
        ]
      },
      {
        "Frame": 108,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 108
          }
        ]
      },
      {
        "Frame": 109,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 109
          }
        ]
      },
      {
        "Frame": 110,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 110
          }
        ]
      },
      {
        "Frame": 111,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 111
          }
        ]
      },
      {
        "Frame": 112,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 112
          }
        ]
      },
      {
        "Frame": 113,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 113
          }
        ]
      },
      {
        "Frame": 114,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 114
          }
        ]
      },
      {
        "Frame": 115,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 115
          }
        ]
      },
      {
        "Frame": 116,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 116
          }
        ]
      },
      {
        "Frame": 117,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 117
          }
        ]
      },
      {
        "Frame": 118,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 118
          }
        ]
      },
      {
        "Frame": 119,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 119
          }
        ]
      },
      {
        "Frame": 120,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 120
          }
        ]
      },
      {
        "Frame": 121,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 121
          }
        ]
      },
      {
        "Frame": 122,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 122
          }
        ]
      },
      {
        "Frame": 123,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 123
          }
        ]
      },
      {
        "Frame": 124,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 124
          }
        ]
      },
      {
        "Frame": 125,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 125
          }
        ]
      }
    ]
  },
  "BackBody": {
    "ColorMaskLayers": [
      {
        "Name": "Skin Color",
        "Values": [
          [ 107, 0, 58 ],
          [ 224, 107, 101 ],
          [ 249, 174, 137 ]
        ]
      },
      {
        "Name": "Eye Color",
        "DefaultColor": [ 104, 43, 15 ],
        "Values": [
          [ 196, 196, 196 ],
          [ 102, 102, 102 ]
        ]
      },
      {
        "Name": "Eyebrow Color",
        "DefaultColor": [ 0, 0, 0 ],
        "Values": [
          [ 230, 230, 230 ]
        ]
      }
    ],
    "StartingPosition": {
      "X": 0,
      "Y": 0
    },
    "AccessoryOffset": 4,
    "LegOffset": 0,
    "HeadOffset": 0,
    "ArmsOffset": 0,
    "BodyOffset": 4,
    "BodySize": {
      "Width": 16,
      "Length": 32
    },
    "UniformAnimation": [
      {
        "Frame": 0,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 0
          }
        ]
      },
      {
        "Frame": 1,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 1
          }
        ]
      },
      {
        "Frame": 2,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 2
          }
        ]
      },
      {
        "Frame": 3,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 3
          }
        ]
      },
      {
        "Frame": 4,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 4
          }
        ]
      },
      {
        "Frame": 5,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 5
          }
        ]
      },
      {
        "Frame": 6,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 6
          }
        ]
      },
      {
        "Frame": 7,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 7
          }
        ]
      },
      {
        "Frame": 8,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 8
          }
        ]
      },
      {
        "Frame": 9,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 9
          }
        ]
      },
      {
        "Frame": 10,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 10
          }
        ]
      },
      {
        "Frame": 11,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 11
          }
        ]
      },
      {
        "Frame": 12,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 12
          }
        ]
      },
      {
        "Frame": 13,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 13
          }
        ]
      },
      {
        "Frame": 14,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 14
          }
        ]
      },
      {
        "Frame": 15,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 15
          }
        ]
      },
      {
        "Frame": 16,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 16
          }
        ]
      },
      {
        "Frame": 17,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 17
          }
        ]
      },
      {
        "Frame": 18,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 18
          }
        ]
      },
      {
        "Frame": 19,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 19
          }
        ]
      },
      {
        "Frame": 20,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 20
          }
        ]
      },
      {
        "Frame": 21,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 21
          }
        ]
      },
      {
        "Frame": 22,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 22
          }
        ]
      },
      {
        "Frame": 23,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 23
          }
        ]
      },
      {
        "Frame": 24,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 24
          }
        ]
      },
      {
        "Frame": 25,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 25
          }
        ]
      },
      {
        "Frame": 26,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 26
          }
        ]
      },
      {
        "Frame": 27,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 27
          }
        ]
      },
      {
        "Frame": 28,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 28
          }
        ]
      },
      {
        "Frame": 29,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 29
          }
        ]
      },
      {
        "Frame": 30,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 30
          }
        ]
      },
      {
        "Frame": 31,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 31
          }
        ]
      },
      {
        "Frame": 32,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 32
          }
        ]
      },
      {
        "Frame": 33,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 33
          }
        ]
      },
      {
        "Frame": 34,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 34
          }
        ]
      },
      {
        "Frame": 35,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 35
          }
        ]
      },
      {
        "Frame": 36,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 36
          }
        ]
      },
      {
        "Frame": 37,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 37
          }
        ]
      },
      {
        "Frame": 38,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 38
          }
        ]
      },
      {
        "Frame": 39,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 39
          }
        ]
      },
      {
        "Frame": 40,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 40
          }
        ]
      },
      {
        "Frame": 41,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 41
          }
        ]
      },
      {
        "Frame": 42,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 42
          }
        ]
      },
      {
        "Frame": 43,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 43
          }
        ]
      },
      {
        "Frame": 44,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 44
          }
        ]
      },
      {
        "Frame": 45,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 45
          }
        ]
      },
      {
        "Frame": 46,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 46
          }
        ]
      },
      {
        "Frame": 47,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 47
          }
        ]
      },
      {
        "Frame": 48,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 48
          }
        ]
      },
      {
        "Frame": 49,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 49
          }
        ]
      },
      {
        "Frame": 50,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 50
          }
        ]
      },
      {
        "Frame": 51,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 51
          }
        ]
      },
      {
        "Frame": 52,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 52
          }
        ]
      },
      {
        "Frame": 53,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 53
          }
        ]
      },
      {
        "Frame": 54,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 54
          }
        ]
      },
      {
        "Frame": 55,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 55
          }
        ]
      },
      {
        "Frame": 56,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 56
          }
        ]
      },
      {
        "Frame": 57,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 57
          }
        ]
      },
      {
        "Frame": 58,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 58
          }
        ]
      },
      {
        "Frame": 59,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 59
          }
        ]
      },
      {
        "Frame": 60,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 60
          }
        ]
      },
      {
        "Frame": 61,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 61
          }
        ]
      },
      {
        "Frame": 62,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 62
          }
        ]
      },
      {
        "Frame": 63,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 63
          }
        ]
      },
      {
        "Frame": 64,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 64
          }
        ]
      },
      {
        "Frame": 65,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 65
          }
        ]
      },
      {
        "Frame": 66,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 66
          }
        ]
      },
      {
        "Frame": 67,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 67
          }
        ]
      },
      {
        "Frame": 68,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 68
          }
        ]
      },
      {
        "Frame": 69,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 69
          }
        ]
      },
      {
        "Frame": 70,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 70
          }
        ]
      },
      {
        "Frame": 71,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 71
          }
        ]
      },
      {
        "Frame": 72,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 72
          }
        ]
      },
      {
        "Frame": 73,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 73
          }
        ]
      },
      {
        "Frame": 74,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 74
          }
        ]
      },
      {
        "Frame": 75,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 75
          }
        ]
      },
      {
        "Frame": 76,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 76
          }
        ]
      },
      {
        "Frame": 77,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 77
          }
        ]
      },
      {
        "Frame": 78,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 78
          }
        ]
      },
      {
        "Frame": 79,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 79
          }
        ]
      },
      {
        "Frame": 80,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 80
          }
        ]
      },
      {
        "Frame": 81,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 81
          }
        ]
      },
      {
        "Frame": 82,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 82
          }
        ]
      },
      {
        "Frame": 83,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 83
          }
        ]
      },
      {
        "Frame": 84,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 84
          }
        ]
      },
      {
        "Frame": 85,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 85
          }
        ]
      },
      {
        "Frame": 86,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 86
          }
        ]
      },
      {
        "Frame": 87,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 87
          }
        ]
      },
      {
        "Frame": 88,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 88
          }
        ]
      },
      {
        "Frame": 89,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 89
          }
        ]
      },
      {
        "Frame": 90,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 90
          }
        ]
      },
      {
        "Frame": 91,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 91
          }
        ]
      },
      {
        "Frame": 92,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 92
          }
        ]
      },
      {
        "Frame": 93,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 93
          }
        ]
      },
      {
        "Frame": 94,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 94
          }
        ]
      },
      {
        "Frame": 95,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 95
          }
        ]
      },
      {
        "Frame": 96,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 96
          }
        ]
      },
      {
        "Frame": 97,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 97
          }
        ]
      },
      {
        "Frame": 98,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 98
          }
        ]
      },
      {
        "Frame": 99,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 99
          }
        ]
      },
      {
        "Frame": 100,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 100
          }
        ]
      },
      {
        "Frame": 101,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 101
          }
        ]
      },
      {
        "Frame": 102,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 102
          }
        ]
      },
      {
        "Frame": 103,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 103
          }
        ]
      },
      {
        "Frame": 104,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 104
          }
        ]
      },
      {
        "Frame": 105,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 105
          }
        ]
      },
      {
        "Frame": 106,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 106
          }
        ]
      },
      {
        "Frame": 107,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 107
          }
        ]
      },
      {
        "Frame": 108,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 108
          }
        ]
      },
      {
        "Frame": 109,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 109
          }
        ]
      },
      {
        "Frame": 110,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 110
          }
        ]
      },
      {
        "Frame": 111,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 111
          }
        ]
      },
      {
        "Frame": 112,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 112
          }
        ]
      },
      {
        "Frame": 113,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 113
          }
        ]
      },
      {
        "Frame": 114,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 114
          }
        ]
      },
      {
        "Frame": 115,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 115
          }
        ]
      },
      {
        "Frame": 116,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 116
          }
        ]
      },
      {
        "Frame": 117,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 117
          }
        ]
      },
      {
        "Frame": 118,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 118
          }
        ]
      },
      {
        "Frame": 119,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 119
          }
        ]
      },
      {
        "Frame": 120,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 120
          }
        ]
      },
      {
        "Frame": 121,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 121
          }
        ]
      },
      {
        "Frame": 122,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 122
          }
        ]
      },
      {
        "Frame": 123,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 123
          }
        ]
      },
      {
        "Frame": 124,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 124
          }
        ]
      },
      {
        "Frame": 125,
        "EndWhenFarmerFrameUpdates": true,
        "Conditions": [
          {
            "Name": "CurrentFarmerFrame",
            "Value": 125
          }
        ]
      }
    ]
  }
}
```