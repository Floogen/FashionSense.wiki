# What is IsLocked?
`IsLocked` is a property available to all appearances which, when enabled, hides the respective model from the Hand Mirror tool.

This property can easily be changed by using [Content Patcher](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide.md#what-is-content-patcher) to modify `Data/PeacefulEnd/FashionSense/AppearanceData`.

An example of utilizing Content Patcher to lock the hat [Animated Pumpkin Head](https://github.com/Floogen/FashionSense/tree/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Hats/AnimatedPumpkinHead) until 9PM in the game.
```jsonc
{
  "Format": "1.26.0",
  "Changes": [
    {
      "Action": "EditData",
      "Target": "Data/PeacefulEnd/FashionSense/AppearanceData",
      "Fields": {
        "ExampleAuthor.ExampleFashionSensePack/Hat/Animated Pumpkin Head": {
          "IsLocked": true
        }
      },
      "When": {
        "Time": "{{Range: 0600, 1800}}"
      },
      "Update": "OnTimeChange"
    },
    {
      "Action": "EditData",
      "Target": "Data/PeacefulEnd/FashionSense/AppearanceData",
      "Fields": {
        "ExampleAuthor.ExampleFashionSensePack/Hat/Animated Pumpkin Head": {
          "IsLocked": false
        }
      },
      "When": {
        "Time": "{{Range: 1900, 2600}}"
      },
      "Update": "OnTimeChange"
    }
  ]
}
```


For more information on utilizing Content Patcher for Fashion Sense, see this [page for details](https://github.com/Floogen/FashionSense/wiki/Content-Patcher-Integration).

**Note:** `IsLocked` is set to false by default.