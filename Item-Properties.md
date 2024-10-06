# This property is only supported for Hats, Shirts, Pants and Shoes.

Property | Required | Description | Default
------------ | ------------- | ------------- | -------------
`Id` | `false` | The internal ID of the item to be added. If not given, it will automatically be assigned one with the following format:<br/> `AppearanceContentPack.Owner/AppearanceContentPack.PackType/AppearanceContentPack.Name/Item` | `N/A`
`DisplayName` | `false` | The item's display name. If not given, it will automatically be assigned via `AppearanceContentPack.Name`. | `false`
`Description` | `false` | The item's description. | `N/A`
`Price` | `false` | The price of the item. This can be used when adding the item to a store via Content Patcher. | `0`
`InventoryScale` | `false` | How much the item scales when in the inventory. | `1.0`
`SpritePosition` | `true` | The starting position of the sprite located within the appearance's `.png` file (such as `shirt.png`). | `N/A`
`SpriteSize` | `true` | The size (in pixels) of the sprite located within the appearance's `.png` file (such as `shirt.png`). | `N/A`

&nbsp;
## Supported Appearance Types
* Hat
* Shirt
* Pants
* Shoes
