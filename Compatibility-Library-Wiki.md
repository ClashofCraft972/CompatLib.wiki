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
> All the collected data from the Compatibilty Library is stored in : `sm.localData`

> [!NOTE]
> All the collected data is from the ModDatabase ([Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=2504530003), [Github](https://github.com/TechnologicNick/scrap-mechanic-mod-scraper))


## `sm.localData.ModsIds` **[Table]**

An array of the loaded mods `localId` **[String]**

## `sm.localData.descriptions` **[Table]**

An array of the loaded mods `descriptions` **[Table]**

## `sm.localData.tags` **[Table]**

An array of the loaded mods `tags` **[Table]**

The Table look like this (in json format) :
```json
{
    "Crafter" :{
        "2af00456-b22e-4743-b338-a91934aba7c5": {"recipe" : "cookbot"},
        "b63c6440-dfc2-4da7-acdb-3c385080b2e4": {"recipe" : "craftbot"},
        "b7571f6f-9d53-44ba-99d2-3b4f05e6fd0f": {"recipe" : "craftbot"},
        "1c83675f-7c77-4cbb-875b-79d4bd46100d": {"recipe" : "craftbot"},
        "c69a7855-d915-4784-af81-d0a8849e458f": {"recipe" : "craftbot"},
        "4fcb4cb8-7623-11ea-bc55-0242ac130003": {"recipe" : "craftbot"},
        "5cb15c93-4fa9-48da-9974-2e95ca6c9e1c": {"recipe" : "refinery"},
        "767a3121-2c31-473c-a5ab-27e188fdd55a": {"recipe" : "dressbot"}
    },
    "AggroUnit" : {
        "04761b4a-a83e-4736-b565-120bc776edb2": {},
        "c3d31c47-0c9b-4b07-9bd4-8f022dc4333e": {},
        "9dbbd2fb-7726-4e8f-8eb4-0dab228a561d": {},
        "fcb2e8ce-ca94-45e4-a54b-b5acc156170b": {},
        "68d3b2f3-ed4b-4967-9d22-8ee6f555df63": {},
        "8984bdbf-521e-4eed-b3c4-2b5e287eb879": {},
        "c8bfb8f3-7efc-49ac-875a-eb85ac0614db": {},
        "9f4fde94-312f-4417-b13b-84029c5d6b52": {}
    },
}
```

## `sm.localData.sets` **[Table]**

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

## `sm.localData.recipes` **[Table]**

Generated table of all the games recipes, this include the crafts of all the crafters stored in the `Crafter` tag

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