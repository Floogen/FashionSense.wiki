Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`TextureID` | `true` | Determines which texture the light will use.<br/>[See here for a list of light textures](https://github.com/Floogen/FashionSense/wiki/Light-Properties/#light-textures). | `4`
`Color` | `false` | The RGBA color to use for the light. | `[ 255, 255, 255, 255 ]`
`Radius` | `true` | Determines how wide the light appears.<br/>This can utilize the [random function](https://github.com/Floogen/FashionSense/wiki/Conditions-Properties/#random-function). | `0.0`
`Position` | `true` | Where the light appears relative to the player. | `null`

&nbsp;
## Light Textures
* 1: Lantern
* 2: Window
* 3: Not used by Stardew Valley, using this value will cause the light to use the window texture (2).
* 4: Sconce
* 5: Cauldron
* 6: Indoor Window
* 7: Projector
* 8: Fish Tank

&nbsp;
## Example Accessory Using a Light
```json
{
  "Name": "Light That Only Appears When Dark Outside",
  "FrontAccessory": {
    "DrawAfterPlayer": true,
    "StartingPosition": {
      "X": 0,
      "Y": 30
    },
    "HeadPosition": {
      "X": 7,
      "Y": -5
    },
    "AccessorySize": {
      "Width": 32,
      "Length": 20
    },
    "UniformAnimation": [
      {
        "Frame": 0,
        "Duration": 100,
        "Conditions": [
          {
            "Name": "IsDarkOut",
            "Value": false
          }
        ]
      },
      {
        "Frame": 1,
        "Duration": 100,
        "Light": {
          "Color": [ 255, 255, 255 ],
          "Radius": {
            "RandomValue": [ 0.4, 0.42, 0.43, 0.44]
          },
          "Position": {
            "X": 0,
            "Y": 8
          }
        },
        "Conditions": [
          {
            "Name": "IsDarkOut",
            "Value": true
          }
        ]
      }
    ]
  }
}
```