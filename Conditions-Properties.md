Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Name` | `true` | The logical condition to check against<br/>[See the section below for more details.](https://github.com/Floogen/FashionSense/wiki/Conditions-Properties#conditions-list) | `N/A`
`Value` | `true` | The value to check against, based on `Name` | `N/A`
`Independent` | `false` | If `false`, this condition will require all other conditions in `Conditions` to be `true` in order to return `true`<br/>Inversely, if set to `true` then this condition will return `true` so long its own condition is `true`, regardless of the other conditions | `false`

&nbsp;
## Conditions List
Name | Description | Expected Value
------------ | ------------- | -------------
`Name` | The logical condition to check against<br/>[See this page for more details.](https://github.com/Floogen/FashionSense/wiki/Conditions#) | `null` | `N/A`
`Value` | When `true` the animation will start from this point onward.<br/> It will continue to do this until its `Conditions` are `false` or the player changes direction / movement state | `N/A`
`Independent` | Determines how long this section plays in milliseconds | `false`