Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Frame` <sup>[1](#frame)</sup> | `true` | Determines which sprite (horizontally) to use for the hairstyle.<br/>This property starts at 0, which would be the first sprite. | `N/A`
`OverrideStartingIndex` | `false` | When `true` the animation will start from this point onward.<br/> It will continue to do this until its `Conditions` are `false` or the player changes direction / movement state | `false`
`Duration` | `false` | Determines how long this section of the animation plays in milliseconds | `1000`
`Conditions` | `false` | Flips the hairstyle sprite if `true`, which is useful for `LeftHair` / `RightHair` | `false`

1. <a name="frame"> The sprite displayed is based off the following formula: `StartingPosition` + `HairSize` * `Frame`.