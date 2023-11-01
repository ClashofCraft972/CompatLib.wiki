The Compatibility Library mod is a library that aims to allow interconnectivity between mods and allow mods to have informations that were impossible to collect before. It adds a brand new tag system like Minecraft, you can add and check the existing tags name here : **(met le lien après)**

In this page, you'll find all the info to use the Comptability Library mod

# How to configure your mod to enable the Compatibility Library 

## Add the Compatibilty library to your mod dependancy

This will install automaticly the library to the player game when they use your mod.

### If you use the Mod Tool

Install [`description.json`](https://github.com/ClashofCraft972/CompatLibs/blob/main/Compatibility%20Library/description.json) and put it in a folder (the name is not important but it must be in its folder alone) in your local mod folder (in `Appdata\Roaming\Scrap Mechanic\User\user_<your_id>\Mods`).
When uploading your mod, in dependency, check the box near Compatibilty Library :

![image](https://github.com/ClashofCraft972/CompatLibs/assets/56555151/b7caa257-08b5-4c03-ae26-bf576ecc7ec8)

### If you don't use the Mod Tool

Write this in your dependencies in `description.json` : 
```lua
{
"fileId" : 3055543525,
"localId" : "8ec0b0e1-b0ab-4f34-ae1c-59ad47c6e5ec",
"name" : "Compatibility Library"
}
```

## Enable the library in your lua file

To enable the library's functions and variables in your lua file, just write this at the start of your lua file (it could make a little lag spike) :
```lua
dofile( "$CONTENT_8ec0b0e1-b0ab-4f34-ae1c-59ad47c6e5ec/Scripts/Compatibility.lua" )
```

## Create your tag file

In your mods, in `Objects`, create a `tags.json`, for the syntax, it must look like this :
```json
{                                           //don't forget to open here
  "tagName1" : [                            //write the tag name here
    "00000000-0000-0000-0000-000000000000", //write the uuid of the object in the tag
    "00000000-0000-0000-0000-000000000000"
  ],
  "tagName2" : [
    "00000000-0000-0000-0000-000000000000",
    "00000000-0000-0000-0000-000000000000",
    "00000000-0000-0000-0000-000000000000"
  ]
}
```