Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Frame` <sup>[1](#frame)</sup> | `true` | Determines which sprite (horizontally) to use for the appearance.<br/>This property starts at 0, which would be the first sprite. | `N/A`
`Light` | `false` | If given, allows the appearance to give off a custom light.<br/> See [See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Light-Properties) | `false`
`EndWhenFarmerFrameUpdates` | `false` | When `true` this animation will immediately stop (and go to the next frame) when the player's farmer sprite updates.<br/> The farmer's sprite updates when performing animations such as walking (each frame change will trigger this property).<br/><br/>If the farmer's sprite doesn't update (such as when riding a horse), the frame will play indefinitely until the farmer's sprite updates again (such as when dismounting). | `false`
`OverrideStartingIndex` | `false` | When `true` the animation will start from this point onward.<br/> It will continue to do this until its `Conditions` are `false` or the player changes direction / movement state | `false`
`Duration` | `false` | Determines how long this section plays in milliseconds | `1000`
`Conditions` | `false` | If given, this section will only play if the required conditions evaluate `true`.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Conditions-Properties) | `null`

1. <a name="frame"> The sprite displayed is based off the following formula: `StartingPosition` + `SpriteSize` * `Frame`.

&nbsp;
## Example Hairstyle Animation
```json
{
  "Name": "Short Hair With Curl",
  "FrontHair": {
    "StartingPosition": {
      "X": 0,
      "Y": 0
    },
    "HeadPosition": {
      "X": 0,
      "Y": 0
    },
    "HairSize": {
      "Width": 16,
      "Length": 16
    },
    "IdleAnimation": [
      {
        "Frame": 0,
        "Duration": 5000
      },
      {
        "Frame": 1,
        "Duration": 250
      },
      {
        "Frame": 2,
        "Duration": 250
      },
      {
        "Frame": 3,
        "Duration": 250
      },
      {
        "Frame": 4,
        "Duration": 250
      }
    ]
  }
}
```