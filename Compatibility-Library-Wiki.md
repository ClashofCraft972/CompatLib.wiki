The Compatibility Library mod is a library that aims to allow interconnectivity between mods and allow mods to have informations that were impossible to collect before. It adds a brand new tag system like Minecraft, you can suggest and check the existing tags name in this [google folder](https://drive.google.com/drive/folders/1ZujH5DYTK7tPxhyR9ZLuF5tNTtis5KX2?usp=sharing).

In this page, you'll find all the info to use the Comptability Library mod.

> [!IMPORTANT]
> In case of any problem, suggestion, message me (@ClashofCraft972) on Discord or open an [issue](https://github.com/ClashofCraft972/CompatLibs/issues).

> [!NOTE]
> All the nil uuids in this Wiki are for random uuids example (`"00000000-0000-0000-0000-000000000000"`)

# How to configure your mod to enable the Compatibility Library 

## Add the Compatibilty library to your mod dependancy

This will install automaticly the library to the player game when they use your mod.

### If you use the Mod Tool

Install [`description.json`](https://github.com/ClashofCraft972/CompatLibs/blob/main/Compatibility%20Library/description.json) and put it in a folder (the name is not important but it must be in its folder alone) in your local mod folder (in `Users\<your_username>\Appdata\Roaming\Scrap Mechanic\User\user_<your_id>\Mods`).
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

This will be the file in which you register the objects' tags

In your mods, in `Objects`, create a `tags.json`, for the syntax, it must look like this :
```jsonc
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

## Create Custom recipes 

This use the same system as the Modded Craftbot Recipes gamemode ([Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2816900681), [Github](https://github.com/QuestionableM/Modded-Craftbot-Recipes/blob/main/README.md))

# Compatibility library mod's Variables

> [!WARNING]
> The vanilla stuff is stored with a nil uuid (`"00000000-0000-0000-0000-000000000000"`)

> [!IMPORTANT]
> All the collected data from the Compatibilty Library is stored in : `CompatLibs.localData`

> [!NOTE]
> All the collected data is from the ModDatabase ([Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2504530003), [Github](https://github.com/TechnologicNick/scrap-mechanic-mod-scraper))


## `CompatLibs.localData.ModsIds` **[Table]**

An array of the loaded mods `localId` **[String]**

## `CompatLibs.localData.descriptions` **[Table]**

An array of the loaded mods `descriptions` **[Table]**

## `CompatLibs.localData.tags` **[Table]**

An array of the loaded mods `tags` **[Table]**

The Table look like this (in json format) :
```json
{
  "modLocalId1" : {                                         
    "tagName1" : [                            
      "00000000-0000-0000-0000-000000000000", 
      "00000000-0000-0000-0000-000000000000"
    ],
    "tagName2" : [
      "00000000-0000-0000-0000-000000000000",
      "00000000-0000-0000-0000-000000000000",
      "00000000-0000-0000-0000-000000000000"
    ]
  },
  "modLocalId2" : {                                         
    "tagName1" : [                            
      "00000000-0000-0000-0000-000000000000", 
      "00000000-0000-0000-0000-000000000000"
    ],
    "tagName2" : [
      "00000000-0000-0000-0000-000000000000",
      "00000000-0000-0000-0000-000000000000",
      "00000000-0000-0000-0000-000000000000"
    ]
  }
}
```

## `CompatLibs.localData.sets` **[Table]**

This database store every uuid found in the sets of local game mods.

It check for all these sets :
- `ShapeSets` in `shape`,
- `ToolSets` in `tool`,
- `HarvestableSets` in `harvestable`,
- `KinematicSets` in `kinematic`,
- `CharacterSets` in `character`,
- `ScriptableobjectSets` in `scriptableobject`.

The table looks like this in json format : 
```json
{
  "setType1" : {
    "modLocalId1" : {                                         
      "tagName1" : [                            
        "00000000-0000-0000-0000-000000000000", 
        "00000000-0000-0000-0000-000000000000"
      ],
      "tagName2" : [
        "00000000-0000-0000-0000-000000000000",
        "00000000-0000-0000-0000-000000000000",
        "00000000-0000-0000-0000-000000000000"
      ]
    },
    "modLocalId2" : {                                         
      "tagName1" : [                            
        "00000000-0000-0000-0000-000000000000", 
        "00000000-0000-0000-0000-000000000000"
      ],
      "tagName2" : [
        "00000000-0000-0000-0000-000000000000",
        "00000000-0000-0000-0000-000000000000",
        "00000000-0000-0000-0000-000000000000"
      ]
    }
  },
  "setType2" : {
    "modLocalId1" : {                                         
      "tagName1" : [                            
        "00000000-0000-0000-0000-000000000000", 
        "00000000-0000-0000-0000-000000000000"
      ],
      "tagName2" : [
        "00000000-0000-0000-0000-000000000000",
        "00000000-0000-0000-0000-000000000000",
        "00000000-0000-0000-0000-000000000000"
      ]
    },
    "modLocalId2" : {                                         
      "tagName1" : [                            
        "00000000-0000-0000-0000-000000000000", 
        "00000000-0000-0000-0000-000000000000"
      ],
      "tagName2" : [
        "00000000-0000-0000-0000-000000000000",
        "00000000-0000-0000-0000-000000000000",
        "00000000-0000-0000-0000-000000000000"
      ]
    }
  }
}
```

## `CompatLibs.localData.recipes` **[Table]**

Generated table of all the games recipes, this include the crafts of :
 - the `craftbot`,
 - the `hideout` (or trader),
 - the `refinery`.

The table looks like this in json format :
```json
{
  "crafter1" : [
    {
      "itemId": "00000000-0000-0000-0000-000000000000",
      "quantity": 1,
      "craftTime": 32,
      "ingredientList": [
	{
	  "quantity": 1,
	  "itemId": "00000000-0000-0000-0000-000000000000"
	},
	{
	  "quantity": 1,
	  "itemId": "00000000-0000-0000-0000-000000000000"
	}
      ]
    }
  ],
  "crafter2" : [
    {
      "itemId": "00000000-0000-0000-0000-000000000000",
      "quantity": 1,
      "craftTime": 32,
      "ingredientList": [
	{
	  "quantity": 1,
	  "itemId": "00000000-0000-0000-0000-000000000000"
	},
	{
	  "quantity": 1,
	  "itemId": "00000000-0000-0000-0000-000000000000"
	}
      ]
    }
  ]
}
```

# Compatibility Library's Functions

## `CompatLibs.getUuidData( uuid )`

Return all the data about an object in its set

**Parameters :**
 - `uuid` **[Uuid]** : The uuid of the object

**Returns [table] :** All the data of an objects in its set . + 3 new infos : 
 - `setPath` **[String]** : the path of the set 
 - `modLocalId` **[String]** : the local Id of the mod of the object
 - `objectType` **[String]** : The type of object (`shape`, `tool`, `harvestable`...)

## `CompatLibs.getTagContent( tag )`

Return all the Uuids in a tag

**Parameters :**
 - `tag` **[String]** : Name of the checked tag

**Returns [table] :** An array of all the uuids **[Uuid]** in a tag

## `CompatLibs.getUuidTagList( uuid )`

Return all the tags that contain a uuid

**Parameters :**
 - `uuid` **[Uuid]** : The checked uuid

**Returns [table] :** An array of all the tags **[String]** that contain the uuid

## `CompatLibs.isUuidInTag( uuid, tag )`

Return whether a uuid is in a tag or not

**Parameters :**
 - `uuid` **[Uuid]** : The checked uuid
 - `tag` **[String]** : The checked tag

**Returns [Bool] :** If the uuid is in the tag