Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | `true` | The logical condition to check against<br/>[See the section below for more details.](https://github.com/Floogen/FashionSense/wiki/Conditions-Properties#conditions-list) | `N/A`
`Value` | `true` | The value to check against, based on `Name` | `N/A`
`Independent` | `false` | If `false`, this condition will require all other conditions to be `true`.<br/><br/>If `true`, this condition will return `true` so long as it evaluates as `true`, regardless of the other conditions | `false`

&nbsp;
## Conditions List
Name | Description | Expected Value | Example Value
------------ | ------------- | ------------- | -------------
`MovementSpeed` | The speed which the player is moving at.<br/>Affected by terrain, buffs and horse riding. | `long` | `5`
`MovementDuration` | Duration (milliseconds) that the player has been moving.<br/>The duration resets when the player stops moving. | `long` | `1000`
`RidingHorse` | If the player is currently riding a horse | `boolean` | `false` 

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
  },
  "LeftHair": {
    "Flipped": true,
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
            "Value": 500,
            "Independent": true
          },
          {
            "Name": "MovementSpeed",
            "Value": 4,
            "Independent": true
          }
        ]
      },
      {
        "Frame": 4,
        "Duration": 100,
        "Conditions": [
          {
            "Name": "MovementDuration",
            "Value": 500,
            "Independent": true
          },
          {
            "Name": "MovementSpeed",
            "Value": 4,
            "Independent": true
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