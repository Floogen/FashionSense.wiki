A content pack for **Fashion Sense** (FS) allows mod authors to create hairstyles with the following benefits:
* Can be larger than 16x32 pixels
* Can be animated
* Can override the player's hair color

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


***
# Structure
A Fashion Sense content pack consists of the following structure:
```
[FS] Example Pack
├── manifest.json
│
└── Hairs
    ├── LongHair
    │   ├── hair.json
    │   └── hair.png
    │
    ├── ShortHairWithCurl
    │   ├── hair.json
    │   └── hair.png
    │
    └── ShortHairWithFleas
        ├── hair.json
        └── hair.png
```

If this is your first time creating a content pack, it may be useful to read the [Stardew Valley Wiki for creating a content pack](https://stardewvalleywiki.com/Modding:Content_packs).

&nbsp;
# First Steps
The first step to making your content pack is to create a top level folder with the name of your content pack. For example: `[FS] Example Pack`.

# Next Step
If you're looking for examples, see the [examples page](https://github.com/Floogen/FashionSense/wiki/Examples-&-Gallery).