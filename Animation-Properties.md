Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Frame` <sup>[1](#frame)</sup> | `true` | Determines which sprite (horizontally) to use for the hairstyle.<br/>This property starts at 0, which would be the first sprite. | `N/A`
`OverrideStartingIndex` | `false` | Used to tell the framework where the player's head would be in relation to the hairstyle | `false`
`Duration` | `false` | Specifies how width and long the hairstyle sprite is | `1000`
`Conditions` | `false` | Flips the hairstyle sprite if `true`, which is useful for `LeftHair` / `RightHair` | `false`

1. <a name="frame"> The sprite displayed is based off the following formula: `StartingPosition` + `HairSize` * `Frame`.