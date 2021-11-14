# What are Color Masks?
Color masks allow mod authors to specify a list of RGB colors to target for color overlays.

If the `ColorMasks` property is excluded or left blank, then the whole sprite will be targeted by the player's color choice.

**Note:** Color masks are ignored if `DisableGrayscale` is set to `true`.

## Multiple Color Targets
Multiple RGB colors can be targeted via `ColorMasks`, allowing mod authors to create different regions within the sprite that change color according to the player's color choice.

**Note:** The RGB colors listed in `ColorMasks` **do not have** to be grayscale, as they can be any possible RGB color.

**Additional note:** If the color given is not grayscale, then the color overlay will be treated as additive. This means the resulting color will be a different hue compared to any grayscale counterpart.

# Example Usage
Below is the [Colorable Mouse Ears](https://github.com/Floogen/FashionSense/blob/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Hats/ColorableMouseEars), found in the example pack.

Notice that only one color is given (`191, 183, 181`), which outlines the ears of the sprite.

This means the player's color choice will only be applied to the outline color (`191, 183, 181`), while the rest of the sprite's color will remain the same.

```jsonc
{
  "Name": "Colorable Mouse Ears",
  "FrontHat": {
    "ColorMasks": [
      [ 191, 183, 181 ]
    ],
    "StartingPosition": {
      "X": 0,
      "Y": 0
    },
    "HeadPosition": {
      "X": -2,
      "Y": 0
    },
    "HatSize": {
      "Width": 16,
      "Length": 16
    }
  }
}
```

Example sprite:

![](https://github.com/Floogen/FashionSense/blob/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Hats/ColorableMouseEars/hat.png)