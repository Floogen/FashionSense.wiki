# What does Fashion Sense's API do?
The API allows mod authors to set (override) the player's current appearance with any Fashion Sense appearances. You can also utilize the API to clear (remove) the player's current Fashion Sense appearance.

**Note:** The player will be alerted via SMAPI's console when a mod overrides their appearance, in order to avoid any confusion.

## Connecting to the API
To utilize Fashion Sense's API, you will need to create a SMAPI mod. From there, you will need to copy [Fashion Sense API's interface](https://github.com/Floogen/FashionSense/blob/development/FashionSense/Framework/Interfaces/API/Api.cs) to your project.

You can find more detailed instructions on [Stardew Valley's wiki](https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Integrations#Using_an_API).

## Using the API
Once you've connected to the API, you can simply call any of the methods found in the interface.

For example, setting the player's hat to the Animated Pumpkin Head hat found in example pack can be done like so:
```csharp
var api = Helper.ModRegistry.GetApi<IApi>(this.ModManifest.UniqueID);
var response = api.SetHatAppearance("ExampleAuthor.ExampleFashionSensePack", "Animated Pumpkin Head", this.ModManifest);
if (response.Key is true)
{
    // Setting was successful!
}
```

## Usage notes
The setters in the API all return a `KeyValuePair<bool, string>`, the key being the status of the call (e.g. if it was successful) and the value representing any error or result messages.

If setting a Fashion Sense appearance that belongs to a missing pack (e.g. not installed), you will get a response from the API that the call failed due to an invalid appearance id.