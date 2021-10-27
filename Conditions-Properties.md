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
`MovementDuration` | When `true` the animation will start from this point onward.<br/> It will continue to do this until its `Conditions` are `false` or the player changes direction / movement state | `long` | `5`
`Independent` | Determines how long this section plays in milliseconds | `boolean` | `false` 