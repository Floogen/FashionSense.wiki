# What are Conditions?
Conditions allow frames to be skipped or only played when certain criteria are met.

If a frame's condition(s) fails to pass, then the frame will be skipped.

# Parameters

Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | `true` | The logical condition to check against<br/>[See the section below for more details.](https://github.com/Floogen/FashionSense/wiki/Conditions-Properties#conditions-list) | `N/A`
`Value` | `true` | The value to check against, based on `Name`.<br/>This can utilize the [random function](https://github.com/Floogen/FashionSense/wiki/Conditions-Properties/#random-function). | `N/A`
`Independent` | `false` | If `false`, this condition will require all other conditions to be `true`.<br/><br/>If `true`, this condition will return `true` so long as it evaluates as `true`, regardless of the other conditions | `false`

&nbsp;
# Conditions List
Name | Description | Expected Value | Example Value
------------ | ------------- | ------------- | -------------
`MovementSpeed` | The speed which the player is moving at. Affected by terrain, buffs and horse riding.<br/><br/>Is true if the given input is greater than or equal to the player's current speed. | `long` | `5`
`MovementDuration` | Duration (milliseconds) that the player has been moving.<br/>The duration resets when the player stops moving.<br/><br/>Is true if the given input is greater than or equal to the player's current movement duration. | `long` | `1000`
`IsElapsedTimeMultipleOf ` | Duration (milliseconds) that has passed since this frame has been played.<br/><br/>The duration resets after the frame is played. | `long` | `1000`
`DidPreviousFrameDisplay` | Whether or not the frame before this one played successfully (i.e. passed its conditions) | `bool` | `true`
`RidingHorse` | If the player is currently riding a horse | `boolean` | `false` 

&nbsp;
# Random Function
Random values can be generated or selected for the `Value` property of conditions.

**Note:** Random values are recalculated after the frame that requests them is played successfully.

### RandomRange
Selects a random integer value between `Min` and `Max`.

**Note:** This **does not** accept decimal values (1.0, 1.1, etc.)

Example usage
```jsonc
"Conditions": [
  {
    "Name": "IsElapsedTimeMultipleOf",
    "Value": {
      "RandomRange": {
        "Min": 1000,
        "Max": 5000
      }
    }
  }
]
```

### RandomValue
Selects a random value from a given list.

**Note:** This **does** accept decimal values (1.0, 1.1, etc.) and other values such as strings ("test", "123", etc.)

Example usage
```jsonc
"Conditions": [
  {
    "Name": "IsElapsedTimeMultipleOf",
    "Value": {
      "RandomValue": [ 1000, 2500, 5000 ]
    }
  }
]
```

&nbsp;
## Example Condition Usage
```json
{
  "Name": "Long Hair",
  "RightHair": {
    "DisableGrayscale": true,
    "StartingPosition": {
      "X": 0,
      "Y": 0
    },
    "HeadPosition": {
      "X": 16,
      "Y": 0
    },
    "HairSize": {
      "Width": 48,
      "Length": 32
    },
    "IdleAnimation": [
      {
        "Frame": 0,
        "Duration": 100
      }
    ],
    "RequireAnimationToFinish": true,
    "MovementAnimation": [
      {
        "Frame": 0,
        "Duration": 100
      },
      {
        "Frame": 1,
        "Duration": 100
      },
      {
        "Frame": 2,
        "Duration": 100
      },
      {
        "Frame": 3,
        "Duration": 100,
        "OverrideStartingIndex": true,
        "Conditions": [
          {
            "Name": "MovementDuration",
            "Value": 500
          },
          {
            "Name": "MovementSpeed",
            "Value": 4
          }
        ]
      },
      {
        "Frame": 4,
        "Duration": 100,
        "Conditions": [
          {
            "Name": "MovementDuration",
            "Value": 500
          },
          {
            "Name": "MovementSpeed",
            "Value": 4
          }
        ]
      },
      {
        "Frame": 5,
        "Duration": 100,
        "Conditions": [
          {
            "Name": "RidingHorse",
            "Value": true
          }
        ]
      },
      {
        "Frame": 6,
        "Duration": 100,
        "Conditions": [
          {
            "Name": "RidingHorse",
            "Value": true
          }
        ]
      }
    ]
  }
}
```