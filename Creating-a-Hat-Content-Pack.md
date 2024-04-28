###### Requires FS v2.2+
###### Requires FS v6.3+


A content pack for **Fashion Sense** (FS) allows mod authors to create hats with the following benefits:
A content pack for **Fashion Sense** (FS) allows mod authors to create Bodies with the following benefits:
* Can be larger than 16x32 pixels
* Can be larger than 16x32 pixels
* Can be animated
* Can be animated
* Can override the player's hat color
* Can override the player's default color


Fashion Sense content packs are compatible with other FS packs, meaning you can have as many Fashion Sense hats as you'd like!
Fashion Sense content packs are compatible with other FS packs, meaning you can have as many Fashion Sense Bodies as you'd like!




### TL;DR Edition
### TL;DR Edition
1. Create a parent folder with the content pack's name.
1. Create a parent folder with the content pack's name.
2. Create and fill in `manifest.json` as a [content pack](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest).
2. Create and fill in `manifest.json` as a [content pack](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest).
3. Create a `Hats` folder, add it under the content pack's main folder.
3. Create a `Bodies` folder, add it under the content pack's main folder.
4. Create a sub-folder under `Hats` with the name of the hat
4. Create a sub-folder under `Bodies` with the name of the body


    a. The name of the folder(s) under `Hats` do not matter.
    a. The name of the folder(s) under `Bodies` do not matter.
5. Create a `hat.json` under the created sub-folder, using the required fields [found here](https://github.com/Floogen/FashionSense/wiki/Hat-Model-Properties).
5. Create a `body.json` under the created sub-folder, using the required fields [found here](https://github.com/Floogen/FashionSense/wiki/Body-Model-Properties).
6. Create a `hat.png` under the same sub-folder. 
6. Create a `body.png` under the same sub-folder. 


    a. The image size doesn't matter, so long as it is under 16384x16384 pixels (though smaller files are preferred to reduce memory usage).
    a. The image size doesn't matter, so long as it is under 16384x16384 pixels (though smaller files are preferred to reduce memory usage).
6. Create a `eye.png` under the same sub-folder. 

    a. The image size should match the game's, which is 6x10 px.




***
***
@@ -28,18 +31,16 @@ A **Fashion Sense** content pack consists of the following structure:
[FS] Example Pack
[FS] Example Pack
├── manifest.json
├── manifest.json
│
│
└── Hats
└── Bodies
    ├── AnimatedPumpkinHead
    ├── Default Short
    │   ├── hat.json
    │   ├── body.json
    │   └── hat.png
    │   ├── body.png
    │
    │   └── eyes.png
    ├── ColorableMouseEars
    │   ├── hat.json
    │   └── hat.png
    │
    │
    └── PrismaticDinoHead
    └── Default Tall
        ├── hat.json
        ├── body.json
        └── hat.png
        ├── body.png
        └── eyes.png
```
```


If this is your first time creating a content pack, it may be useful to read the [Stardew Valley Wiki for creating a content pack](https://stardewvalleywiki.com/Modding:Content_packs).
If this is your first time creating a content pack, it may be useful to read the [Stardew Valley Wiki for creating a content pack](https://stardewvalleywiki.com/Modding:Content_packs).
@@ -67,193 +68,150 @@ It is important to note that the `manifest.json` file must contain the following
**Note:** Replace `"MinimumVersion": "USE.LATEST.VERSION"` with the latest version number of Fashion Sense [found here](https://github.com/Floogen/FashionSense/blob/development/FashionSense/FashionSense.csproj#L3).
**Note:** Replace `"MinimumVersion": "USE.LATEST.VERSION"` with the latest version number of Fashion Sense [found here](https://github.com/Floogen/FashionSense/blob/development/FashionSense/FashionSense.csproj#L3).


&nbsp;
&nbsp;
# Creating Hats
# Creating Bodies


### The folder structure
### The folder structure
You will first need to create a `Hats` folder underneath your main content pack folder.
You will first need to create a `Bodies` folder underneath your main content pack folder.


After creating the `Hats` folder you'll want to create a sub-folder **for every hat** you want to add, like so:
After creating the `Bodies` folder you'll want to create a sub-folder **for every body** you want to add, like so:
```
```
.
.
└── Hats
└── Bodies
    ├── AnimatedPumpkinHead
    ├── Default Short
    │
    ├── ColorableMouseEars
    │
    │
    └── PrismaticDinoHead
    └── Default Tall
```
```


You can also have sub-folders under the `Hats` folder for organizing, like so:
You can also have sub-folders under the `Bodies` folder for organizing, like so:
```
```
.
.
└── Hats
└── Bodies
    ├── Animated or Colorable
    ├── Defaults
    │   ├── AnimatedPumpkinHead
    │   ├── Default Short
    │   └── ColorableMouseEars
    │   └── Default Tall
    │
    │
    └── Prismatic
    └── Etc
        └── PrismaticDinoHead
        └── Other Body Type
```
```


&nbsp;
&nbsp;
## Adding the hat
## Adding the body
To add a hat to your content pack, the framework requires a `hat.json` under each sub-folder of `Hats`.
To add a body to your content pack, the framework requires a `body.json` under each sub-folder of `Bodies`.


For example: 
For example: 
```
```
.
.
└── Hats
└── Bodies
    ├── AnimatedPumpkinHead
    ├── Default Short
    │   ├── hat.json
    │   ├── body.json
    │   └── hat.png
    │   ├── body.png
    │   └── eyes.png
    │
    │
    ├── ColorableMouseEars
    └── Default Tall
    │   ├── hat.json
        ├── body.json
    │   └── hat.png
        ├── body.png
    │
        └── eyes.png
    └── PrismaticDinoHead
        ├── hat.json
        └── hat.png
```
```


The file `hat.json` determines how the hat is to be applied and allows the usage of certain conditions for animation.
The file `body.json` determines how the body is to be applied and allows the usage of certain conditions for animation.


An overview of the required properties for `hat.json`:
An overview of the required properties for `body.json`:


Property |  | Description | Default
Property |  | Description | Default
------------ | ------------- | ------------- | -------------
------------ | ------------- | ------------- | -------------
`Name` | **Required** | Name of the hat, which **can** contain spaces. | `N/A`
`Name` | **Required** | Name of the body, which **can** contain spaces. | `N/A`
`Format` | **Recommended** | The format version to use, which should be set to Fashion Sense's [current version](https://github.com/Floogen/FashionSense/blob/development/FashionSense/FashionSense.csproj#L3). | `"1.0.0"`
`Format` | **Recommended** | The format version to use, which should be set to Fashion Sense's [current version](https://github.com/Floogen/FashionSense/blob/development/FashionSense/FashionSense.csproj#L3). | `"1.0.0"`
`BackHat` | **Optional** <sup>[1](#hatmodel)</sup> | Specifies how the hat will look while the player is facing backwards.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Hat-Model-Properties) | `null`
`BackBody` | **Optional** <sup>[1](#bodymodel)</sup> | Specifies how the body will look while the player is facing backwards.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Body-Model-Properties) | `null`
`RightHat` | **Optional** <sup>[1](#hatmodel)</sup> | Specifies how the hat will look while the player is facing right.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Hat-Model-Properties) | `null`
`RightBody` | **Optional** <sup>[1](#bodymodel)</sup> | Specifies how the body will look while the player is facing right.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Body-Model-Properties) | `null`
`FrontHat` | **Optional** <sup>[1](#hatmodel)</sup> | Specifies how the hat will look while the player is facing forward.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Hat-Model-Properties) | `null`
`FrontBody` | **Optional** <sup>[1](#bodymodel)</sup> | Specifies how the body will look while the player is facing forward.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Body-Model-Properties) | `null`
`LeftHat` | **Optional** <sup>[1](#hatmodel)</sup> | Specifies how the hat will look while the player is facing left.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Hat-Model-Properties) | `null`
`LeftBody` | **Optional** <sup>[1](#bodymodel)</sup> | Specifies how the body will look while the player is facing left.<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Body-Model-Properties) | `null`


1. <a name="hatmodel"> At least one `HatModel`(FrontHat, BackHat, etc.) must be given for the hat to be valid.
1. <a name="bodymodel"> At least one `BodyModel`(FrontBody, BackBody, etc.) must be given for the body to be valid.


    a. Note that `HatModel` have their own required properties, [as can be seen here](https://github.com/Floogen/FashionSense/wiki/Hat-Model-Properties).<br/>
    a. Note that `BodyModel` have their own required properties, [as can be seen here](https://github.com/Floogen/FashionSense/wiki/Body-Model-Properties).<br/>




### Basic JSON example
### Basic JSON example
This is a simple `hat.json`, which adds a static (non-animated) hat that only applies while the player is facing forward.
This is a simple `body.json`, which adds a static (non-animated) body that only applies while the player is facing forward.


```jsonc
```jsonc
{
{
  "Name": "Colorable Mouse Ears",
  // See the wiki for all body properties: https://github.com/Floogen/FashionSense/wiki/Body-Model-Properties
  "FrontHat": {
  "Name": "Default Short",
    "ColorMasks": [
  "Format": "6.3.0",
      [ 191, 183, 181 ]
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
    ],
    "StartingPosition": {
    "StartingPosition": {
      "X": 0,
      "X": 0,
      "Y": 0
      "Y": 0
    },
    },
    "HeadPosition": {
    "EyeBackgroundPosition": 40,
      "X": -2,
    "EyePosition": 44,
      "Y": 0
    "AccessoryOffset": 4,
    },
    "LegOffset": 0,
    "HatSize": {
    "HeadOffset": 0,
    "ArmsOffset": 0,
    "BodyOffset": 4,
    "BodySize": {
      "Width": 16,
      "Width": 16,
      "Length": 16
      "Length": 32
    }
    },
    // Animation data here
  }
  }
}
}
```
```


The `StartingPosition` property is used to determine where the starting point is (top-left most pixel for the `HatModel`).
The `StartingPosition` property is used to determine where the starting point is (top-left most pixel for the `BodyModel`).


The `HeadPosition` property is used to tell the framework where the player's head would be in relation to the hat. See the [Short Hat With Fleas](https://github.com/Floogen/FashionSense/tree/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Hats/ShortHatWithFleas) for another example.
The `EyePosition` property is used to tell the framework where the player's head would be in relation to the body. See the [Short Body With Fleas](https://github.com/Floogen/FashionSense/tree/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Bodies/ShortBodyWithFleas) for another example.




**Note:** It is important to know that each [HatModel](https://github.com/Floogen/FashionSense/wiki/Hat-Model-Properties) added (FrontHat, BackHat, etc.) must have a `StartingPosition`, `HeadPosition` and `HatSize`, as the framework uses those properties to display the hat.
**Note:** It is important to know that each [BodyModel](https://github.com/Floogen/FashionSense/wiki/Body-Model-Properties) added (FrontBody, BackBody, etc.) must have a `StartingPosition`, `EyePosition` and `BodySize`, as the framework uses those properties to display the body.


### Basic hat example
### Basic body example
The corresponding `hat.png`
The corresponding `body.png`


![](https://github.com/Floogen/FashionSense/blob/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Hats/ColorableMouseEars/hat.png)
![](https://github.com/Floogen/FashionSense/blob/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Bodies/BodyTemplate/body.png)
![](https://github.com/Floogen/FashionSense/blob/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Bodies/BodyTemplate/eyes.png)


The layout requirements for `hat.png` is fairly relaxed, as the framework utilizes `StartingPosition`, `HeadPosition` and `HatSize` to determine where the hat sprites are located.
The layout requirements for `body.png` is fairly relaxed, as the framework utilizes `StartingPosition`, `EyePosition` and `BodySize` to determine where the body sprites are located.


See the [example pack](https://github.com/Floogen/FashionSense/tree/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Hats) for references on how to create your hats.
See the [example pack](https://github.com/Floogen/FashionSense/tree/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Bodies) for references on how to create your Bodies.




***
***



### Animated JSON example
This is an animated `hat.json`, which adds a hat with an idle animation and only applies while the player is facing forward.

```jsonc
{
  "Name": "Animated Pumpkin Head",
  "FrontHat": {
    "HideHair": true,
    "DisableGrayscale": true,
    "StartingPosition": {
      "X": 0,
      "Y": 0
    },
    "HeadPosition": {
      "X": -2,
      "Y": -2
    },
    "HatSize": {
      "Width": 16,
      "Length": 16
    },
    "UniformAnimation": [
      {
        "Frame": 0,
        "Duration": 200
      },
      {
        "Frame": 1,
        "Duration": 200
      },
      {
        "Frame": 0,
        "Duration": 167
      },
      {
        "Frame": 2,
        "Duration": 200
      },
      {
        "Frame": 0,
        "Duration": 2000
      },
      {
        "Frame": 3,
        "Duration": 167
      },
      {
        "Frame": 4,
        "Duration": 167
      },
      {
        "Frame": 0,
        "Duration": 2000
      }
    ]
  }
}
```

You can see `IdleAnimation` was specified with 4 frames. As the name implies, `IdleAnimation` only play while the player is not moving.
You can see `IdleAnimation` was specified with 4 frames. As the name implies, `IdleAnimation` only play while the player is not moving.


To play an animation only while the player is moving, you would instead utilize `MovementAnimation`. [For more details see the animations page.](https://github.com/Floogen/FashionSense/wiki/Animation-Properties)
To play an animation only while the player is moving, you would instead utilize `MovementAnimation`. [For more details see the animations page.](https://github.com/Floogen/FashionSense/wiki/Animation-Properties)


`Conditions` can also be used to determine which frames are played. [See the conditions page for more details.](https://github.com/Floogen/FashionSense/wiki/Conditions-Properties)
`Conditions` can also be used to determine which frames are played. [See the conditions page for more details.](https://github.com/Floogen/FashionSense/wiki/Conditions-Properties)


### Animated hat example
See the [example pack](https://github.com/Floogen/FashionSense/tree/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Bodies) for references on how to create your Bodies.
The corresponding `hat.png`

![](https://github.com/Floogen/FashionSense/blob/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Hats/AnimatedPumpkinHead/hat.png)

The layout requirements for animated `hat.png` is fairly relaxed, as it only requires the following condition(s):
* For [HatModel](https://github.com/Floogen/FashionSense/wiki/Hat-Model-Properties) with animation, each frame of the hat should be placed next to each other horizontally (as seen in the example above).

See the [example pack](https://github.com/Floogen/FashionSense/tree/development/FashionSense/Examples/%5BFS%5D%20Example%20Pack/Hats) for references on how to create your hats.


# Next Step
# Next Step
If you're looking for examples, see the [examples page](https://github.com/Floogen/FashionSense/wiki/Examples-&-Gallery).