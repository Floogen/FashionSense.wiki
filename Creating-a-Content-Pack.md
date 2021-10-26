A content pack for **Fashion Sense** (FS) allows mod authors to create hairstyles with the following benefits:
* Hairstyles can be larger than 16x32 pixels
* Hairstyles can be animated
* Hairstyles can override the player's hair color

Fashion Sense content packs are compatible with other FS packs, meaning you can have as many Fashion Sense hairstyles as you'd like!


### TL;DR Edition
1. Create a parent folder with the content pack's name.
2. Create and fill in `manifest.json` as a [content pack](https://stardewcommunitywiki.com/Modding:Modder_Guide/APIs/Manifest).
3. Create a `Hairs` folder, add it under the content pack's main folder.
4. Create a sub-folder under `Textures` with the name of the hair style

    a. The name of the folder(s) under `Hairs` do not matter.
5. Create a `hair.json` under the created sub-folder, using the required fields [found here](https://github.com/Floogen/FashionSense/wiki/Creating-a-Content-Pack#adding-texture-variation).
6. Create a `hair.png` under the same sub-folder. 

    a. The image size doesn't matter, so long as it is under 16384x16384 pixels (though smaller files are preferred to reduce memory usage).


# Next Step
If you're looking for examples, see the [examples page](https://github.com/Floogen/FashionSense/wiki/Examples-&-Gallery).